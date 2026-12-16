# Security Policy

## Supported Versions

The latest version of Papermark is currently being supported with security updates.

## Reporting a Vulnerability

To report a vulnerability, send an email to security@papermark.com.

We will respond within 48 hours acknowledging your report with details about next steps and potential rewards/compensation for responsible disclosure.

## Subprocessors & Third-Party Services

For **Papermark Cloud**, the authoritative list of authorized subprocessors is published at https://www.papermark.com/subprocessors.

For **self-hosted deployments**, only the optional third-party services you configure in `.env` (see `.env.example`) process data:

| Provider | Purpose | `.env.example` Reference |
| --- | --- | --- |
| Vercel | Hosting & Blob storage | `PROJECT_ID_VERCEL`, `NEXT_PUBLIC_UPLOAD_TRANSPORT` |
| Amazon Web Services (S3 / CloudFront) | File storage & CDN | `NEXT_PRIVATE_UPLOAD_DISTRIBUTION_HOST` |
| Resend | Transactional email | `RESEND_API_KEY` |
| Tinybird | Document analytics | `TINYBIRD_TOKEN` |
| Trigger.dev | Background jobs | `TRIGGER_API_URL` |
| Upstash | Redis locking / caching | `UPSTASH_REDIS_REST_LOCKER_URL` |
| Hanko | Passkey authentication | `HANKO_API_KEY` |
| Google | OAuth sign-in | `GOOGLE_CLIENT_ID` |
