# Changelog

All notable changes to this plugin will be documented here.

## 1.1.0

- Added the `tenured` skill, copied unchanged from `claude/skills/tenured/` in [adamsebti/tenured-plugin](https://github.com/adamsebti/tenured-plugin) at `5bbf227` (MIT). It tells agents which tasks Tenured covers and how to find and open a lesson.

## 1.0.0 (initial release)

- Added the `tenured` MCP server pointing at Tenured's hosted endpoint (`https://asktenured.com/mcp`).
- Auth uses OAuth with Tenured sign-in and dynamic client registration. No API key or client ID to configure.
- Logo: the Tenured logo from the vendor's plugin submission.
