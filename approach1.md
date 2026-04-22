Approach Document

1. Initial Understanding

Before using any AI tools or doing research, what was your initial read of this problem? What did you think the hard parts were?

At first glance, this seemed like a standard worker-queue architectural setup, but looking closer at the constraints revealed a few heavily conflicting requirements that make this a complex distributed systems problem.

The hardest parts identified were:

The Budget vs. Compute Trap: Surviving a peak of ~2000 PDFs/minute (requiring ~40GB of RAM to process concurrently) while keeping the monthly budget under $150. A traditional always-on EC2 architecture cannot satisfy both.

Temporal Data Inconsistency: The "87th PDF" problem (Constraint 4) is a classic queueing anti-pattern. If we queue the state (the data payload) instead of the command, the payload becomes a time-capsule and goes stale during long-running bulk jobs.

Puppeteer Volatility: Puppeteer is notorious for memory leaks and OOM crashes, especially with massive 500+ row dynamic tables. We cannot let one bad document crash the worker processing other customers' documents.

2. Assumptions & Clarifying Questions

List any assumptions you made. In a real scenario, what questions would you ask the product team or engineering lead before starting?

Assumptions:

The existing Redis instance and RDS db.r6i.large have enough headroom to handle additional queue management and Just-In-Time (JIT) read queries without starving the primary Django monolith.

Client browsers are modern enough to support HTTP Range Requests for resumable downloads.

"Tamper-evident" compliance can be satisfied via standard cryptographic hashing/digital signatures injected into PDF metadata, rather than requiring a third-party PKI authority (like DocuSign).

Clarifying Questions for the Team:

What is the data retention policy for compliance? Do we need to keep these PDFs in S3 forever, or can we transition them to Glacier after 90 days to save costs?

What happens if a PDF generation repeatedly fails (e.g., Puppeteer crashes 3 times on the same malformed HTML)? Do we notify the user via UI, email, or webhook?

How sensitive is the data? Does the S3 bucket require KMS encryption, and do the pre-signed URLs need strict IP restrictions?

3. Capacity Planning & Math

Show your calculations. How did you arrive at your resource requirements? Consider: memory, CPU, storage, network bandwidth, queue depth.

Peak Compute & Memory Requirements:

Peak Volume: 1000 single req/min + 10 bulk req/min (up to 100 PDFs each) = ~2000 PDFs/minute max.

Throughput: 2000 PDFs / 60 seconds = ~33 PDFs per second.

Concurrency: Each PDF takes ~3 seconds. 33 PDFs/sec * 3 seconds = ~100 concurrent workers needed at peak.

Memory: 100 workers * 400MB = ~40,000 MB (40GB RAM) required during peak minute.

Storage & Network (Monthly):

Volume: 30,000 PDFs/month.

Storage: 30,000 * 0.5MB (avg size) = 15 GB / month.

Bandwidth: Assuming every PDF is downloaded exactly once: 15 GB outbound egress / month.

Queue Depth:

During a peak minute, the queue depth could rapidly spike to ~2000 messages. Redis can handle millions of operations per second, so the queue depth is easily supported by the existing infrastructure.

4. Design Decisions (minimum 3)

Decision 1: Just-In-Time (JIT) Data Fetching for Bulk Processing

Alternatives considered: Pushing the complete, frozen JSON data payload into the Redis job queue alongside the Job ID so the worker has everything it needs instantly.
Chosen approach: The Django monolith queues only the Job ID and an array of Document IDs. The Node.js worker then makes a Just-In-Time (JIT) HTTP GET request back to the monolith to fetch the absolute latest JSON data immediately before rendering each specific PDF.
Why: This directly solves the data consistency constraint (Constraint 4). In a distributed system, queueing "state" (the data) acts as a time capsule. By queueing "commands" (Document IDs) and pulling state JIT, we guarantee the 87th PDF has the exact same temporal consistency as the 1st PDF.
Tradeoff accepted: Increased internal network traffic and API load on the Django monolith. Instead of a completely decoupled "fire-and-forget" payload, the monolith must handle internal API reads during peak generation times.

Decision 2: Serverless Compute (AWS Lambda) for Puppeteer Workers

Alternatives considered: Provisioning an Amazon EC2 Auto-Scaling Group or an ECS Fargate cluster dedicated to the Node.js PDF generation microservice.
Chosen approach: Deploying the Node.js Puppeteer worker as a serverless function (e.g., AWS Lambda).
Why: This decision is strictly driven by the extreme variance between peak load and total volume, and the strict $150 budget (Constraint 6). Surviving a 40GB RAM peak requires expensive infrastructure if running 24/7. However, generating 30,000 PDFs per month means the system is idle >99% of the time. Serverless scales to exactly 100 concurrent executions during the peak, and scales to zero the rest of the month, costing roughly ~$1.50/month for compute.
Tradeoff accepted: "Cold start" latency. When a serverless function spins up from zero, the first execution might take slightly longer. However, given the 5-second SLA for single downloads, a ~1-second cold start overhead is acceptable to ensure budget compliance.

Decision 3: Direct S3 Pre-signed URLs for Delivery

Alternatives considered: Piping the generated PDF or ZIP file from S3, back through the Django monolith, and streaming it to the user.
Chosen approach: The worker saves the PDF/ZIP to S3. When the client polls Django and the job is complete, Django generates an AWS S3 Pre-signed URL and hands it to the client. The client downloads the file directly from S3.
Why: This solves Constraint 3 (Unreliable Client Connectivity). S3 natively supports Accept-Ranges: bytes. If a client's internet cuts out halfway through a massive 50MB ZIP download, their browser can resume the download exactly where it left off, rather than starting over. It also frees up the Django monolith's bandwidth and memory.
Tradeoff accepted: Security scope. The pre-signed URL is a direct link to the object. If the user shares this link, anyone can download it until the URL expires. We must enforce strict expiration times (e.g., 15 minutes) on the generated URLs.

5. AI Usage Log

Public links of conversations you had with AI.

https://chatgpt.com/share/69e781ff-4c4c-8320-aba0-fddb1b338846 
https://gemini.google.com/share/08d9a0c41fb0
https://claude.ai/share/3aa58dd7-594f-40b5-b4d8-fa540ca32e7f


6. Weaknesses & Future Improvements

What is the weakest part of your design? If you had 2 more days, what would you improve? What would you change if this needed to support 10x the load?

Weakest Part: The JIT Data Fetching places synchronous read pressure back on the legacy Django monolith and its RDS database during heavy bursts.
If I had 2 more days: I would implement a Dead Letter Queue (DLQ) for failed Puppeteer renders, complete with automated retry logic with exponential backoff, and alerting (via Slack/PagerDuty) if OOM errors exceed a certain threshold.
If this needed to support 10x the load: At 300,000 PDFs/month with 10x peak spikes, the JIT fetching would likely starve the primary PostgreSQL database and bring down the main ERP application. I would introduce an RDS Read Replica specifically dedicated to serving the JIT data requests for the PDF workers, completely isolating the analytical/generation workload from the transactional ERP workload.

7. One Thing the Problem Statement Didn't Mention

What's something important for a production deployment that wasn't called out in the requirements? Why does it matter?

Observability and Zombie Process Management. The prompt mentions Puppeteer crashing with OOM errors, but it doesn't mention what happens when Puppeteer simply hangs. In a production environment, headless browsers frequently get stuck in infinite loops due to malformed CSS/JS in the HTML template, creating "zombie" processes that consume memory indefinitely but never return an error. Without strict timeout limits wrapped around the rendering execution and deep tracing (like Datadog or AWS X-Ray), these hung jobs will silently build up, eventually exhausting the queue connection pool or racking up massive Serverless billing costs.

8. Cost Estimation

Provide a line-by-line monthly cost breakdown for your proposed infrastructure. Show your math.

Assuming the use of AWS Lambda (Serverless Compute) and S3 to meet the $150 budget limit:

1. Compute (AWS Lambda)

Volume: 30,000 PDFs/month.

Duration: 3 seconds per PDF = 90,000 seconds of total compute.

Memory Allocated: 1024 MB (1 GB) per execution.

Cost: 90,000 GB-seconds falls well within the AWS Free Tier. If outside the free tier, it calculates to roughly $1.50 USD / month.

2. Storage (AWS S3 Standard)

Volume: 30,000 PDFs × 0.5MB (average size) = 15,000 MB (15 GB/month).

Cost: $0.023 per GB. 15 GB × $0.023 = $0.35 USD / month.

3. Queue & State Management (Redis / PostgreSQL)

Cost: $0.00. Leveraging the existing monolithic infrastructure as requested means zero additional cost for queueing.

4. Network / Data Egress (S3 to Client)

Volume: 15 GB of downloads.

Cost: AWS data egress out to the internet is ~$0.09 per GB. 15 GB × $0.09 = $1.35 USD / month.

Total Estimated Monthly Cost: ~$3.20 USD / month
(This leaves $146.80 of the budget available for CloudWatch metrics, logging, API Gateway, or WAF costs).