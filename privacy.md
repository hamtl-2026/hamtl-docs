# Privacy Policy — Hamtl Connector

**Last updated: 2026-08-23**

Hamtl Connector is a companion browser extension for Hamtl, a local document
editor. This policy explains what the extension does and does not do with your
data.

## Summary

Hamtl Connector does not collect, store, transmit, or sell any personal
information. It has no analytics, no tracking, and no remote server of its own.

## What the extension does

When you click a button in the Hamtl editor on your own computer, the extension:

1. Receives that request from Hamtl over a local connection
   (`127.0.0.1`, never leaving your machine).
2. Types your prompt into an AI website tab that you have already opened and
   logged into (Gemini, Claude, ChatGPT, or Perplexity).
3. Reads the resulting answer from that page and returns it to Hamtl.

Every action is initiated by you. The extension does not act on its own, does
not repeat requests automatically, and does not run in the background when you
are not using Hamtl.

## Data handling

| Data type | Collected? | Notes |
|---|---|---|
| Personally identifiable information | No | |
| Health information | No | |
| Financial or payment information | No | |
| Authentication information | No | The extension never reads, stores, or transmits your passwords, cookies, or login tokens. |
| Personal communications | No | |
| Location | No | |
| Web history | No | |
| User activity (clicks, mouse position, etc.) | No | |
| Website content | Processed, not collected | Prompt text and answer text pass through the extension in memory and are delivered to Hamtl on the same computer. Nothing is stored by the extension or sent anywhere else. |

The only data the extension keeps is your own configuration (such as which AI
tab you last selected), stored locally in your browser.

## Permissions and why they are needed

- **tabs** — to list your open AI website tabs so you can choose which one to
  send a prompt to, and to bring the chosen tab to the front.
- **scripting** — to insert your prompt into the page and read the answer back.
- **clipboardWrite** — to transfer an answer, including images, back to Hamtl.
- **Host access to gemini.google.com, claude.ai, chatgpt.com,
  chat.openai.com, www.perplexity.ai** — these are the AI services the
  extension can relay prompts to. It operates only on these sites.

## Third parties

No data is shared with, sold to, or transferred to any third party. The
extension communicates only with the Hamtl application running on the same
computer.

## Changes

Any future changes to this policy will be posted on this page with an updated
date.

## Contact

Questions about this policy: **hamtl.contact@gmail.com**
