# Security Policy

## Supported Versions

The latest version of Papermark is currently being supported with security updates.

## Reporting a Vulnerability

To report a vulnerability, send an email to security@papermark.com.

We will respond within 48 hours acknowledging your report with details about next steps and potential rewards/compensation for responsible disclosure.

## Subprocessors & Third-Party Services

For **Papermark Cloud**, the authoritative list of authorized subprocessors is published at https://www.papermark.com/subprocessors.

For **self-hosted deployments**, optional third-party services process data when configured via `.env` (see `.env.example` and runtime AI/storage providers):

| Provider | Purpose | Environment Variable Reference |
| --- | --- | --- |
| Vercel | Hosting & Blob storage | `PROJECT_ID_VERCEL`, `NEXT_PUBLIC_UPLOAD_TRANSPORT` |
| Amazon Web Services (S3 / CloudFront) or custom S3-compatible provider | File storage & CDN (if a non-AWS endpoint is set via `NEXT_PRIVATE_UPLOAD_ENDPOINT`, that provider receives uploaded documents) | `NEXT_PRIVATE_UPLOAD_DISTRIBUTION_HOST`, `NEXT_PRIVATE_UPLOAD_ENDPOINT` |
| Resend | Transactional email | `RESEND_API_KEY` |
| Tinybird | Document analytics | `TINYBIRD_TOKEN` |
| Trigger.dev | Background jobs | `TRIGGER_API_URL` |
| Upstash (Redis & QStash) | Redis locking/caching and QStash queues/background jobs (e.g. processing user IDs in `welcome-user`) | `UPSTASH_REDIS_REST_LOCKER_URL`, `QSTASH_TOKEN` |
| Hanko | Passkey authentication | `HANKO_API_KEY` |
| Google (OAuth & Vertex AI) | OAuth sign-in; optional AI processing (sends document page images to Google Vertex AI when AI features are enabled) | `GOOGLE_CLIENT_ID`, `GOOGLE_VERTEX_API_KEY` |
| OpenAI | Optional AI processing (sends generated document Markdown to OpenAI when AI features are enabled) | `OPENAI_API_KEY` |

> **Client-side note for self-hosted deployments:** Visitor views load country flag SVG icons from `https://flag.vercel.app/m/<country>.svg` (`visitor-useragent-base.tsx`), which exposes the viewer's browser IP address to Vercel even when Vercel hosting/Blob storage is not configured.
