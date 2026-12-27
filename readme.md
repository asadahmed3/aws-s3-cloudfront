# AWS S3 & CloudFront - Secure Static Website with CI/CD

![Amazon S3](https://img.shields.io/badge/Amazon%20S3-3F8624?style=flat-square&logo=amazons3&logoColor=white)
![Amazon CloudFront](https://img.shields.io/badge/Amazon%20CloudFront-7551A8?style=flat-square)
![Route 53](https://img.shields.io/badge/Route%2053-7551A8?style=flat-square)
![AWS IAM](https://img.shields.io/badge/AWS%20IAM-B74646?style=flat-square)
![AWS Certificate Manager](https://img.shields.io/badge/AWS%20Certificate%20Manager-B74646?style=flat-square)
![AWS Lambda](https://img.shields.io/badge/Lambda%40Edge-E87928?style=flat-square&logo=awslambda&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Overview

I deployed a static website using a private Amazon S3 bucket in **AWS Canada (Central)** and Amazon CloudFront for global content delivery over HTTPS.

- Automated website deployments and cache invalidation using GitHub Actions.
- Configured OIDC federation to authenticate to AWS without long-lived access keys.
- Restricted direct access to S3 using Origin Access Control (OAC).
- Implemented security headers and URL rewriting at the CDN edge.

> [!NOTE]
> **Verified result** — [as2-a.ca](https://as2-a.ca/) returned HTTP 200 over HTTPS, CloudFront served cached content, direct anonymous S3 access was denied, and both `/` and `/home` returned version 8.0 after deployment.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tools Used](#tools-used)
- [Infrastructure](#infrastructure)
- [CI/CD Pipeline](#cicd-pipeline)
- [Watch the Automated Deployment Demo](#watch-the-automated-deployment-demo)
- [Security](#security)
- [Verification](#verification)
- [What I Learned](#what-i-learned)
- [Challenges Solved](#challenges-solved)
- [Scope](#scope)

## Architecture

![Website delivery through Route 53, ACM and CloudFront to private S3, with GitHub Actions using OIDC to deploy content and invalidate caches](architecture-cdn.png)

The architecture separates website delivery from deployment. Visitors retrieve content through CloudFront, while GitHub Actions assumes an IAM role to update S3 objects and invalidate the CDN cache.

## Tools Used

| Technology | Purpose |
| --- | --- |
| Amazon S3 | Storage for static HTML files |
| Amazon CloudFront | CDN, caching and HTTPS delivery |
| Amazon Route 53 | DNS and alias routing |
| AWS Certificate Manager (ACM) | TLS certificate |
| AWS IAM / STS | Role-based access and temporary AWS credentials |
| GitHub Actions / AWS CLI | Automated deployment and cache invalidation |
| CloudFront Functions | Security response headers |
| Lambda@Edge | URL rewriting |
| cURL | HTTP, cache and deployment verification |

## Infrastructure

| Component | Configuration |
| --- | --- |
| S3 region | `ca-central-1` (Canada Central) |
| Origin | Private S3 REST endpoint |
| Origin protection | Origin Access Control (OAC) |
| Cache policy | Managed-CachingOptimized |
| Custom domain | `as2-a.ca` |
| DNS | Route 53 A Alias to CloudFront |
| TLS certificate | ACM in `us-east-1` |
| Default root object | `index.html` |
| Edge processing | Lambda@Edge (origin request), CloudFront Function (viewer response) |

> [!IMPORTANT]
> **Origin security** — I initially used public S3 static website hosting, then migrated to a private S3 REST origin with OAC. CloudFront signs its requests to S3, allowing the website to remain public without exposing the bucket objects to anonymous direct access.

## CI/CD Pipeline

The [deployment workflow](.github/workflows/deploy.yml) runs on pushes to the `main` branch.

1. Check out the repository.
2. Request a GitHub OIDC token and assume an AWS IAM role using STS.
3. Upload `index.html` and `error.html` to S3.
4. Submit a CloudFront invalidation for `/`, `/index.html`, `/error.html` and `/home`.

Deployment configuration is supplied through GitHub Actions repository variables:

| Variable | Purpose |
| --- | --- |
| `AWS_ROLE_ARN` | IAM role assumed by the workflow |
| `S3_BUCKET_NAME` | Destination bucket |
| `CLOUDFRONT_DISTRIBUTION_ID` | Distribution to invalidate |

> [!NOTE]
> **OIDC authentication** — The workflow requests `id-token: write` and `contents: read`. GitHub Actions assumes an IAM role through OIDC and receives temporary STS credentials, so the workflow does not require long-lived AWS access keys.

<br>

## Watch the Automated Deployment Demo

https://github.com/user-attachments/assets/bc48cb12-0d26-4804-8e95-5bc5c25f78f2

> **Verified deployment:** The job completed successfully in approximately **10 seconds**, including AWS authentication, S3 uploads and submission of the invalidation request. Cache propagation occurs separately.

<br>

## Security

- **Private origin** — S3 public access is blocked, and OAC allows the CloudFront distribution to retrieve objects.
- **HTTPS** — ACM provides the TLS certificate for the custom domain.
- **Federated access** — GitHub Actions assumes an IAM role using temporary AWS credentials through OIDC.
- **Encryption at rest** — S3 responses showed server-side AES-256 encryption.
- **Edge security headers** — A CloudFront Function adds Content-Security-Policy (CSP), Strict-Transport-Security (HSTS), X-Content-Type-Options, X-Frame-Options and Referrer-Policy to successful website responses.

## Verification

| Check | What I observed |
| --- | --- |
| HTTPS and DNS | A request to the custom domain returned HTTP/2 200. |
| CDN caching | Repeated requests showed both `Miss from cloudfront` and `Hit from cloudfront`. |
| Automated deployment | GitHub Actions uploaded both HTML files and submitted a cache invalidation. |
| Origin protection | Direct anonymous access to the S3 object returned AccessDenied. |
| Security headers | The live HTTPS response contained all five configured security headers. |
| URL rewriting | Both `/` and `/home` returned version 8.0 after deployment. |

<br>

### CDN caching and security headers

![Live curl response showing HTTP 200, CloudFront cache hit, cached object age and security headers](screenshots/cloudfront-verification.png)

> **Verified:** HTTPS returned **HTTP/2 200**, CloudFront reported `Hit from cloudfront` with a cache age of 342 seconds, and all five configured security headers were present.

<br>

### Private S3 origin

![Direct anonymous S3 object access returning AccessDenied](screenshots/s3-private-origin.png)

> **Verified:** Direct anonymous S3 object access returned **AccessDenied**, while the website remained accessible through CloudFront over HTTPS.

<br>

### Lambda@Edge URL rewriting

![Curl requests to the root and home paths both returning version 8.0](screenshots/lambda-edge-verification.png)

> **Verified:** The origin-request function rewrites `/home` to `/index.html`. Both `/` and `/home` returned **version 8.0** after deployment and cache invalidation.

<br>

## What I Learned

- **CDN caching** — CloudFront caches responses at its edge infrastructure, independently of my laptop. Updating an S3 object does not immediately replace a cached response.
- **OIDC federation** — GitHub Actions exchanges an identity token for temporary AWS credentials. The IAM role trust policy controls who can assume the role, while its permissions policy controls what the deployment can do.
- **Origin Access Control** — A public website can be served through CloudFront without making the S3 origin public.
- **Edge computing** — Lambda@Edge can change the origin request path, while CloudFront Functions can modify response headers.

## Challenges Solved

### CloudFront served an outdated website

After uploading version 4.0 to S3, the custom domain continued returning version 2.0. Direct S3 requests returned the updated object, which helped isolate the issue to CloudFront caching rather than the upload.

> [!TIP]
> **Cache invalidation** — Updating an S3 object does not automatically invalidate CloudFront’s cached response. After testing cache misses and hits, I automated invalidation of the affected paths, including the rewritten URL. Updated content can be retrieved after invalidation completes.

### GitHub Actions could not assume the IAM role

The initial deployment failed with:

```text
Trusted identity propagation failed: the identity token is missing claim "git"
Not authorized to perform sts:AssumeRoleWithWebIdentity
```

The first error pointed to an incorrect identity propagation subject claim. After addressing that configuration, I resolved the remaining role authentication issue. Subsequent workflow runs successfully authenticated through OIDC, uploaded both HTML files and submitted invalidations.

### The rewritten URL returned AccessDenied

Before implementing URL rewriting, requesting `/home` returned an S3 AccessDenied response. I created a Lambda function in `us-east-1`, tested its rewrite logic, published a numbered version and associated it with CloudFront.

Once the configuration deployed, `/home` returned HTTP 200. I later verified that both the root and rewritten URL served version 8.0.

## Scope

This is a hands-on AWS infrastructure project. I verified HTTPS delivery, cache behaviour, private origin access, automated deployment and the configured edge functions. The AWS infrastructure was configured manually; infrastructure-as-code, load testing and disaster recovery remain outside the scope of this project.
