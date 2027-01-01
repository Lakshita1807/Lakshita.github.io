# Security policy

## Scope

This repository is a static frontend learning/portfolio project. It does not provide production authentication, persistent storage or server-side form processing.

## Reporting an issue

If GitHub private vulnerability reporting is enabled, use the repository's **Security** tab and choose **Report a vulnerability**. Otherwise, contact the repository owner privately before publishing exploit or credential details. Avoid submitting credentials and personal information through a public issue.

## Safe deployment

- Serve over HTTPS.
- Do not embed API secrets, private keys, passwords, or real authentication data in public static assets or commit them to Git.
- Retain the page's restrictive Content Security Policy. Keep script sources local and avoid inline JavaScript. Inline styles, where required by the existing design, are not permission to run inline scripts.
- If changing the site to accept real form submissions, implement a trusted backend with server-side validation, appropriate rate limits, privacy notice and HTTPS before removing the intentional submission block.
- Review third-party assets periodically. Prefer pinned, locally hosted resources where practical.

Browser policies are defense-in-depth, not a substitute for server HTTP headers and backend security. Configure security headers at the hosting layer when supported.
