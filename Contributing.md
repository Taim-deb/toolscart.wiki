# Contributing to ToolScart

Thanks for your interest in contributing! ToolScart is a collection of small, privacy-first developer tools that run entirely in the browser — no servers, no data collection. Contributions of all kinds are welcome, whether that's a bug fix, a new tool, or a docs improvement.

## Ways to Contribute

- **Report a bug** — open an issue with steps to reproduce
- **Suggest a tool or feature** — open an issue describing the idea and use case
- **Fix a bug or improve an existing tool** — open a pull request
- **Add a new tool** — see guidelines below before starting
- **Improve docs** — wiki edits, README fixes, clearer examples

## Ground Rules

- **Privacy first**: tools must run entirely client-side. No sending user input to a server, no analytics that capture tool input/output.
- **No dependencies bloat**: keep tools lightweight — avoid adding heavy libraries for something a few lines of vanilla JS can do.
- **Consistent UX**: new tools should follow the look, layout, and interaction patterns of existing tools on the site.
- **Accessibility**: use semantic HTML, label inputs, and ensure keyboard navigation works.

## Adding a New Tool

1. Check existing issues and the site to make sure it doesn't already exist or isn't already planned.
2. Open an issue first to discuss the idea before writing code — this avoids duplicate work.
3. Follow the existing folder/file structure used by other tools in `tools/`.
4. Test your tool manually across common inputs, including edge cases (empty input, invalid input, large input).
5. Update the wiki [Home](Home) page to list your new tool under the right category.

## Submitting a Pull Request

1. Fork the repo and create a branch from `main`:
2. Make your changes and commit with a clear message.
3. Push your branch and open a pull request against `main`.
4. Describe **what** the change does and **why** in the PR description.
5. Be responsive to review feedback — small back-and-forth is normal.

## Code Style

- Keep formatting consistent with the surrounding code.
- Prefer readable, simple code over clever one-liners.
- Comment non-obvious logic, especially for parsing/formatting tools.

## Reporting Security Issues

If you find a security issue (e.g. a tool leaking data externally, XSS risk), please do not open a public issue. Instead, email **support@toolscart.org** directly.

## Questions?

Reach out at **support@toolscart.org**.

---
Thanks again for helping make ToolScart better!