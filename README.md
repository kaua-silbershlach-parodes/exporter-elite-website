# Exporter Canonical Elite Website for Static Page Archiving

A Violentmonkey userscript by A Elite Estrangeira that exports the current
web page as a static ZIP archive, generated entirely in the browser. Nothing
is sent to third-party servers.

## How it works

The export runs in 7 stages and starts only from the Violentmonkey menu
(script icon → script name → "Iniciar exportação ZIP"). The script adds no
panel, button, or overlay to the site; progress is reported in the console.

1. **Sweep and stabilize** — scrolls the page and its scrollable containers
   end to end so lazy-loaded content renders before capture.
2. **Capture DOM and Shadow DOM** — clones the rendered document, including
   open shadow roots and closed roots captured by instrumenting
   `attachShadow` from `document-start`, or recovered through
   `getHTML({serializableShadowRoots: true})` when the browser exposes them.
3. **Archive scripts** — removes every script from the copy and stores the
   original sources (inline and external) under `archive/scripts/` as inert
   text. The exported page runs no JavaScript.
4. **Consolidate CSS** — merges document stylesheets, `@import` chains, and
   adopted stylesheets into one file, `assets/site.css`. Shadow DOM styles
   stay encapsulated inside each shadow root so the appearance is preserved.
5. **Rewrite resources to local paths** — images, media, fonts, icons,
   `srcset`, inline styles, and CSS `url()` references are pointed at local
   files.
6. **Download files** — fetches the resources with `GM_xmlhttpRequest`
   (falling back to `fetch`), with size and count limits.
7. **Generate ZIP** — writes `index.html`, `assets/site.css`,
   `assets/media/`, and an `archive/` folder with the script sources, the
   network URL list, and a full manifest of what was captured, removed, or
   failed.

## Capabilities

- Declarative Shadow DOM output: captured roots are serialized as
  `<template shadowrootmode>` so the static copy renders in modern browsers.
- Private-field protection: password, token, secret, OTP, and API-key inputs
  are blanked in the copy; other form values, checked states, and selected
  options are preserved as rendered.
- Canvas snapshots: canvases are exported as PNG images when the browser
  allows reading them.
- Sanitization: inline event handlers, `javascript:` URLs, iframes, embeds,
  form actions, refresh/CSP meta tags, and preload hints are removed from the
  copy and recorded in the manifest.
- Bounded exports: up to 1,600 resources, 42 MB per resource, 480 MB total,
  160 archived external scripts.

## Limitations

- The archive covers the current page only; it is not a domain crawler.
- The copy is static: JavaScript interactions, logins, APIs, and iframes are
  not reproduced.
- Closed shadow roots created before instrumentation and not serializable
  cannot be captured.
- Font loading from `file://` may require serving the folder locally.
- The archive can contain private data that was visible on the page.

## Install

Install `exporter-canonical-elite-website.user.js` in Violentmonkey, open
the target page, and start the export from the Violentmonkey menu.

## License

Copyright (c) A Elite Estrangeira. All rights reserved.

## Desktop base

This repository also carries the Machinery desktop base (Rust/Tauri shell +
Elixir backend) as the starting point for the future Exporter Elite Website
program: an installable Windows app with signed live updates, an Updates
screen, and the backend sidecar skeleton. The desktop base does not embed
the userscript; the userscript stays at the repository root as the current
exporter, and the program will be built on this base.

## Canonical Website Engine - original userscript integration and client reporting (planned)

The first integration baseline is the original published [Exporter Canonical Elite Website userscript](https://github.com/kaua-silbershlach-parodes/exporter-elite-website/blob/1cd3f6f3ab4fe7c7d6ebd0da028e1fbdf69e7596/exporter-canonical-elite-website.user.js), internally versioned **3.2.0**. Its first published source commit is 1cd3f6f3ab4fe7c7d6ebd0da028e1fbdf69e7596. The existing script runs in Violentmonkey, starts from its menu command and reports progress in the console. It exports the current authorized web page as a static ZIP, not a complete server, database, API or interactive website backup. The proposed future desktop interface will incorporate this baseline as an independently testable browser-context engine; preserve the original source and do not silently substitute a different implementation.

This specification concerns website pages only. A web page is one authorized URL capture. Do not confuse website pages, archive entries, resources or processing stages. Document-page extraction is outside this project's scope.

### Seven actual export stages

| Stage | Original method | Operation | Equal-weight completed-stage progress |
|---|---|---|---:|
| 1 | scanPage | Sweep and stabilize the page | 14.29% |
| 2 | cloneAndPair | Capture DOM and Shadow DOM | 28.57% |
| 3 | archiveScripts | Archive scripts as inert text | 42.86% |
| 4 | buildStyles | Consolidate global and Shadow CSS | 57.14% |
| 5 | rewriteHTML | Rewrite resource paths locally | 71.43% |
| 6 | downloadAssets | Download assets | 85.71% |
| 7 | finish | Generate ZIP and initiate browser download | 100% |

The current source defines STAGES, METHODS, progress(msg), runAll() and a manifest. The existing progress function writes to console.info; the loop reports each stage before awaiting its method. Add structured start, completion and failure events at those boundaries, not a completion inferred from a console start message. In parallel downloads, count resources after their outcomes settle, not from worker start indexes. Report found, saved, failed and unresolved counts separately. Stage percentages reflect completed stage count, not estimated time or bytes. Track actual elapsed time and ZIP bytes independently. A browser download click is not proof that a ZIP was written: report download requested until a trusted local receipt confirms the file, then separately verify integrity and record delivery if confirmed. A checksum alone does not establish content completeness.

The script captures closed shadow roots only where intercepted before creation or serializable. Archived scripts are not executed by the static copy; dynamic interactions, login, APIs and iframes are not reproduced. Resource failures or inaccessible elements must be reported as limitations rather than silently calling the result complete. Use COMPLETED_WITH_WARNINGS when applicable and reserve VERIFIED for checks actually performed.

### Operational event and notification modes

Proposed website-specific events: EXPORT_STARTED, STAGE_STARTED, STAGE_COMPLETED, RESOURCE_PROGRESS, EXPORT_FAILED, DOWNLOAD_REQUESTED, FILE_SAVED, INTEGRITY_VERIFIED, COMPLETED_WITH_WARNINGS, EXPORT_COMPLETED, WEBSITE_PAGE_COMPLETED and WEBSITE_BATCH_COMPLETED. These are proposed adapters, not currently exposed API events.

| Mode | Scope |
|---|---|
| Silent | No external messages |
| Internal | Authorized internal team only |
| Customer | Authorized customer only |
| Dual | Separate internal and customer projections |
| Critical | Critical failures only |
| Completion | Final outcome only |
| Live Progress | Selected stages or throttled milestones |
| Batch | Selected sets of website pages |

Audience and frequency are independently configurable; no sales, pricing, costs, contracts, payments or commercial solicitations. Opt in per project and recipient. Use only authorized individual or group channels where supported by the official business transport; otherwise use individual reporting, approved manual sharing or an optional authenticated company portal projection. Existing GPT Commander CTI single-event native authorization remains in force. No customer destination is inferred from project data.

Internal reporting may include stage timing, resource counts and sanitized technical diagnostics. Customer reporting includes approved project alias, stage progress, completed pages, backup size, relevant limitations and verified integrity status. Never send raw logs, local paths, credentials, tokens, page content, private URLs or another customer's data externally. Use a minimized, structured event journal, audience-aware Intelligent Writing Engine review, preview, consent, quiet hours, rate limits, idempotent outbox and independently reconciled receipts. No automatic retry when delivery is uncertain. Website export remains independent from notification failures.

### Example internal progress message (synthetic)

```text
EXPORTER ELITE WEBSITE | CANONICAL WEBSITE ENGINE
Project: WEBSITE-001 | Operation: EXP-0001
Engine baseline: v3.2.0
Stages completed: 5/7 (71.43%)
Current stage: 6 - Download resources
Resources processed: 150/200 (75%)
Status: PROCESSING
```

### Example customer progress message (synthetic)

```text
A ELITE ESTRANGEIRA | WEBSITE ARCHIVING
Project: WEBSITE-001
HTML captured; scripts archived; CSS consolidated.
Download of images and other resources in progress.
Stages completed: 5/7 (71.43%).
We will report the final result after file and integrity checks.
```

### Example verified completion (synthetic, conditional on evidence)

```text
A ELITE ESTRANGEIRA | WEBSITE EXPORT REPORT
Project: WEBSITE-001
Stages completed: 7/7 (100%)
Resources found: 200 | saved: 198 | failed: 2
ZIP: 47.8 MB | elapsed: 02m 35s
File saved: CONFIRMED | integrity: VERIFIED
Status: COMPLETED_WITH_WARNINGS
Two resource failures documented in the report.
Static archive ready for authorized delivery.
```

If file persistence is not proven, replace the saved and verified claims with DOWNLOAD_REQUESTED and verification pending. If the recipient is a customer, summarize relevant limitations in clear language and show elapsed time only when enabled.

### Multiple website pages and future native interface

The current script exports one active page. A future bounded batch controller may accept an explicit approved URL list, maintain per-page operation IDs and outcomes, and report pages completed versus the known total. It must not autonomously crawl unrelated pages or bypass access controls. For example, three of six authorized page exports completed is 50% page progress; each page separately has seven export stages. Preserve failed/partial results distinctly.

The planned Exporter Elite Website interface builds on its existing Machinery desktop base: Canonical Website Engine (original JS baseline), Website Batch Engine, Progress Monitor, WhatsApp Notifications, Operation History, Integrity Verification and Intelligent Writing review. Use an isolated authorized browser context and scoped communication with the native app; never grant arbitrary websites privileged native IPC or expose messaging credentials to injected JS. Preserve the original Violentmonkey menu workflow as a separate supported baseline.

```mermaid
flowchart TD
  A[Future Exporter desktop interface] --> B[Existing Machinery base]
  A --> C[Original Canonical JS engine]
  C --> D[Seven export stages]
  B --> E[Structured event journal]
  D --> E
  E --> F[Progress monitor and local history]
  E --> G[Writing review and audience policy]
  G --> H[Authorized GPT Commander adapter]
  H --> I[Internal WhatsApp]
  H --> J[Authorized customer WhatsApp]
  G --> K[Optional authenticated customer portal]
  F --> L[Optional Evolution Engine evidence adapter]
```


### Notification adapter and operational receipts

The separate GPT Commander catalog exposes notification status, destinations, preview, send, history and configuration, including CHECKPOINT_OK, CHECKPOINT_REJECTED, TEST_FAILED, APPROVAL_REQUIRED, GOAL_COMPLETED and orchestration completion/blockage events. The existing single-event send requires native authorization for the predefined CTI destination. Website-specific events and customer routing require implementation and validation; no existing permission is extended by this specification.

Track operation ID, project alias, authorized page ID, stage, status, observed resource counts, elapsed time, ZIP bytes, failure category and evidence reference. Report unknown totals as unknown and never fabricate a percentage. Support per-stage, per-page, configurable page-batch, percentage milestone, periodic digest, error-only and completion-only notifications. Pause or disable reporting without stopping export. Keep queued, approved, dispatched, delivered (only if evidenced), failed and unknown delivery states distinct. Store a minimized local history with configurable retention. No financial fields are part of this module.

The Intelligent Writing Engine retrieves writing principles by semantic similarity, not message generation or factual verification. A separate adapter must review clarity, conciseness, relevance, audience, analytical distinction and objectivity against structured evidence. All message examples are synthetic.

### Implementation gates

Preserve the original userscript and pin the tested revision. First test structured stage boundaries, resource outcomes, cancellation, partial failures and browser download versus confirmed local file receipt. Then validate the isolated desktop interface, page-batch bounds and manifest/integrity evidence. Test internal/customer separation, redaction, duplicate event prevention, preview, consent, transport failure and unknown receipt using synthetic recipients; live sends and releases require separate approval.

**Status:** planned integration only. The userscript remains a separate existing browser tool. No native interface, automated notification, client routing, page-batch controller, portal integration or new release is implemented by this README section.
