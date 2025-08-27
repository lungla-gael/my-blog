---
title: "Using Tailwind with CSP in Next.js Without Breaking Styles"
date: "2025-08-27"
---

Content Security Policy (CSP) is essential for preventing XSS—but it can clash with Tailwind's inline styles and dynamic class generation. Here's how to make them play nice:

- Use Tailwind's JIT mode with static class extraction
- Avoid `unsafe-inline` by precompiling styles
- Configure CSP headers to allow hashed styles
- Use `next-safe` or Helmet for CSP management

This post includes a working example and a CSP policy template tailored for Tailwind + Next.js.