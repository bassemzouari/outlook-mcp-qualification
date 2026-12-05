# Outlook MCP qualification

Reproducible, manually triggered, credential-free regression checks for public upstream [mpalermiti/outlook-mcp](https://github.com/mpalermiti/outlook-mcp), pinned at v1.35.1 (29d5d5da0d21c60f6f9867c1173ae76037b722e2).

The workflow uses standard hosted Windows and Ubuntu runners, upstream pinned actions and dependency lock, and explicitly excludes credentialed and live test tiers. It does not configure an Outlook account, send mail, upload artifacts, use custom runners, or deploy a service. Test results establish synthetic compatibility, not live authorization or production readiness. Upstream code is MIT-licensed and is retrieved at runtime; it is not redistributed here.
