---
title: "Injecting Security Headers in Next.js SSR Responses"
date: "2025-08-27"
---

Security headers are a simple yet powerful defense against attacks like XSS, clickjacking, and MIME sniffing. In this post, we show how to inject headers in SSR responses using Next.js middleware and custom server setups:

- `Content-Security-Policy`
- `Strict-Transport-Security`
- `X-Frame-Options`
- `Referrer-Policy`

We'll also cover how to test your headers using [securityheaders.com](https://securityheaders.com) and automate enforcement with Helmet or custom middleware.