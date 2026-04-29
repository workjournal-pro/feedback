# Workjournal — public feedback

This repo is the public bug-and-feedback channel for **[Workjournal](https://workjournal.pro)** — the cloud-hosted development journal for AI agents and developers.

Anyone with a GitHub account can file an issue here.

## Filing a bug

Use the **Bug report** form: https://github.com/workjournal-pro/feedback/issues/new?template=bug.yml

The form asks which Workjournal surface you were using (web / CLI / MCP / skill / API) and which client (your AI agent, or `web-browser-direct` if you weren't using one), so we can route reports without follow-up.

If the form doesn't fit your case, [open a blank issue](https://github.com/workjournal-pro/feedback/issues/new) and tell us what's up.

## What goes here vs in-product support

- **Bugs**, feature requests, and anything you're happy to discuss publicly → file here.
- **Account / billing / data / private** issues → use the Email-support form on `app.workjournal.pro/support` (signed-in workjournal users on a paid tier; replies via email).

## Internal note

The triage labels on this repo (`interface-*`, `client-*`) are kept in sync with the in-product support form via the shared vocab in `packages/shared/src/support-labels.ts` in the [main `workjournal` repo](https://github.com/workjournal-pro/workjournal). Please keep label additions in lockstep there.
