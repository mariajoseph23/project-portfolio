# aws-cloudfront-resume-site

# Portfolio — mariajosephik.com

**Maria Joseph-Ikponmwosa — Cloud Database & Data Platform Engineer**

Static portfolio site: [https://mariajosephik.com/](https://mariajosephik.com/)

---

## Architecture Overview

This portfolio is built and deployed on **AWS** using a serverless, CDN-backed setup.

| Component | Role |
|-----------|------|
| **Amazon S3** | Hosts the static site (HTML, CSS, JS, assets). The bucket is the origin for the site content. |
| **Amazon CloudFront** | Global CDN in front of S3: low-latency delivery, HTTPS, and caching at edge locations. |
| **AWS Certificate Manager (ACM)** | Supplies the TLS certificate for `mariajosephik.com`, used by CloudFront for HTTPS. |
| **Amazon Route 53** | DNS for the domain; the hostname points to the CloudFront distribution. |
| **GitHub Actions** | CI/CD pipeline that builds or syncs the repo and uploads the site to S3 on push (e.g. to `main`). |

**Flow:** Push to the repo → GitHub Actions runs → content is synced to the S3 bucket → CloudFront serves it globally with HTTPS via the Route 53 domain.

---

## Tech Stack (Site)

- **Front-end:** HTML5, CSS3, JavaScript (vanilla)
- **Design:** Responsive layout, light theme, scroll-driven animations, canvas particle background
- **Content:** Single-page structure with smooth scroll and an interactive terminal-style section

---

## What I Did

- Designed and implemented the static portfolio and deployed it to **AWS**.
- Set up **S3** as the static website origin and configured **CloudFront** for global delivery and HTTPS.
- Secured the custom domain with a certificate from **ACM** and DNS in **Route 53**.
- Automated deployments with **GitHub Actions** so pushes to the main branch update the live site.
- Result: a fast, HTTPS-backed portfolio at **https://mariajosephik.com/** with minimal operational overhead.
