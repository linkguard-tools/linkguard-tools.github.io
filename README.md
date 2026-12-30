# PocketKit

Local-first tools for the browser, the desktop, Notion and WordPress. Everything runs on your own machine: no uploads, no AI, no account.

- **Website:** https://linkguard-tools.github.io/
- **37 free browser tools:** https://linkguard-tools.github.io/tools/
- **Contact:** pocketkit.support@gmail.com

## 37 free browser tools (nothing uploaded)

Each tool is one HTML file. Open it in a browser and the file you drop in is read and written inside the page — there is no upload, no account, no AI, and no network request.

| Tool | What it does |
|---|---|
| [Arc sidebar viewer](https://linkguard-tools.github.io/tools/arc-sidebar-viewer/) | Preview Arc's `StorableSidebar.json` (or Chrome bookmark JSON / any bookmark HTML) and export Markdown, bookmark HTML or JSON |
| [Screenshot redactor](https://linkguard-tools.github.io/tools/image-redactor/) | Hide names, avatars and amounts, then save PNG/JPEG |
| [EXIF & GPS remover](https://linkguard-tools.github.io/tools/exif-remover/) | Show the location and camera data, save a copy without it |
| [PII & secret scanner](https://linkguard-tools.github.io/tools/pii-scanner/) | Spot emails, cards, My Numbers and API keys in JSON or CSV |
| [Password maker](https://linkguard-tools.github.io/tools/password-maker/) | Browser cryptography; passphrases and API key formats too |
| [CSV inspector](https://linkguard-tools.github.io/tools/csv-inspector/) | Encoding, delimiter, column types, ragged rows, duplicates |
| [QR code maker](https://linkguard-tools.github.io/tools/qr-maker/) | Offline, no watermark, PNG/SVG, Wi-Fi logins |
| [Timestamp converter](https://linkguard-tools.github.io/tools/timestamp-converter/) | Unix, ISO 8601, UTC and JST side by side |
| [SRT subtitle checker](https://linkguard-tools.github.io/tools/srt-checker/) | Characters per second, overlaps, line breaks |
| [Audio silence checker](https://linkguard-tools.github.io/tools/audio-silence-checker/) | Where the silence is in audio or video, the totals, and the length after cutting |
| [Loudness & true peak checker](https://linkguard-tools.github.io/tools/loudness-checker/) | Integrated LUFS, sample and true peak, crest factor and clipping, with the gap to YouTube, Spotify, Apple Podcasts and broadcast targets in dB |
| [Markdown preview](https://linkguard-tools.github.io/tools/notion-markdown/) | Render Markdown and estimate Notion blocks |
| [Text cleaner](https://linkguard-tools.github.io/tools/text-cleaner/) | Line breaks, duplicate lines, counts |
| [Link cleaner](https://linkguard-tools.github.io/tools/link-cleaner/) | Strip UTM and tracking parameters |
| [Tax & withholding calculator](https://linkguard-tools.github.io/tools/tax-calculator/) | 10% / 8%, rounding, withholding |
| [Notion export inspector](https://linkguard-tools.github.io/tools/notion-export-inspector/) | Find broken links and relations before migrating |
| [Notion CSV viewer](https://linkguard-tools.github.io/tools/notion-csv-viewer/) | Read and search an exported CSV as a table |
| [X bookmark previewer](https://linkguard-tools.github.io/tools/x-bookmark-viewer/) | Open the official X archive's `bookmarks.js` (or like.js / tweets.js) in the browser: a timeline, keyword search, and the first 10 results as Markdown |
| [Prompt variable tester](https://linkguard-tools.github.io/tools/prompt-tester/) | Paste a prompt with `{{variable}}` or `{{variable:default}}`: it builds the form, substitutes as you type, and counts characters, lines and approximate tokens |
| [Invoice & receipt helper](https://linkguard-tools.github.io/tools/receipt-helper/) | Check a Japanese invoice T number (T + 13 digits) and its check digit, work the tax out of an amount either way, and build `date_client_amount.pdf` names in bulk |
| [ZIP inspector](https://linkguard-tools.github.io/tools/zip-inspector/) | Open a distribution ZIP and see its contents, compression, names without the UTF-8 flag (the cause of mojibake on Windows), `__MACOSX`/`.DS_Store` junk, `.env`/`*.pem` keys, nested archives, duplicate names and CRC damage — nothing uploaded |
| [Duplicate & capacity checker](https://linkguard-tools.github.io/tools/duplicate-checker/) | Pick a folder and list duplicate candidates, same-name files with different contents, the biggest files, folder sizes and zero-byte leftovers — nothing uploaded |
| [Chat export → Markdown](https://linkguard-tools.github.io/tools/chat-exporter/) | Open a ChatGPT or Claude export (`conversations.json` or a single conversation), preview the threads and convert one at a time to Markdown with YAML front matter for Obsidian — code fences and TeX kept as written, nothing uploaded |
| [Invoice T-number checker & multi-rate tax](https://linkguard-tools.github.io/tools/invoice-number-checker/) | Paste invoice registration numbers (T + 13 digits) for a batch shape and check-digit (modulus 9) verdict, normalising full-width digits and hyphens; total 10% / 8% / exempt amounts and compare floor, round and ceiling, then download CSV — nothing uploaded |
| [CSV encoding & statement fixer](https://linkguard-tools.github.io/tools/csv-encoding-fixer/) | Open a bank or card statement CSV (or paste it): detect Shift_JIS / EUC-JP / UTF-8 / UTF-16, convert to UTF-8, skip preamble rows, find the header, normalise dates to YYYY-MM-DD, strip commas / ¥ / 円 from amounts, drop duplicate rows and download a UTF-8 CSV with BOM — nothing uploaded |
| [Notion export link & image checker](https://linkguard-tools.github.io/tools/notion-md-checker/) | Open a Notion "Markdown & CSV" export (several .md files, a folder or pasted Markdown): check relative links, percent-encoding problems, 32-hex-ID path candidates, missing images and attachments, orphan pages and heading structure; save a CSV or text report — nothing uploaded |
| [ChatGPT & Claude chat preview & search](https://linkguard-tools.github.io/tools/ai-chat-preview/) | Open a ChatGPT "conversations.json" or Claude export (or a single JSON, or paste JSON/Markdown): list conversations with title, date, model, message and character counts, preview one as Markdown-style text, copy it as Markdown and search by keyword — nothing uploaded |
| [SRT / VTT subtitle timing shifter & diagnostics](https://linkguard-tools.github.io/tools/srt-subtitle-fixer/) | Open an SRT or WebVTT file (or paste subtitle text): shift every timestamp by seconds or milliseconds, correct framerate drift such as 23.976→25 fps, flag long lines, CPS, overlaps, sequence gaps and start ≥ end, renumber cues, convert between SRT and WebVTT, download or copy — nothing uploaded |
| [Audio file spec inspector](https://linkguard-tools.github.io/tools/audio-format-inspector/) | Open a WAV / MP3 / M4A / FLAC / OGG file and read its header: container and codec, sample rate, channels, bit depth or bitrate, length, tags and the WAV chunk layout, with a 16 kHz mono 16-bit PCM WAV transcription check, RIFF size mismatch, trailing bytes and lossy-re-encode notes — text or JSON report, nothing uploaded |
| [YouTube chapter checker & formatter](https://linkguard-tools.github.io/tools/youtube-chapter-checker/) | Paste YouTube description chapters (00:00 Intro …): check the official rules (start at 00:00, at least 3 chapters, ascending order, 10 s minimum each, no duplicates, consistent timestamp format), highlight problem lines, shift every timestamp by ± seconds, normalise full-width digits / padding / spacing to MM:SS or HH:MM:SS, check the last chapter against the video length, and copy or download the formatted description, chapters only or an SRT subtitle file — nothing uploaded |
| [Video file spec inspector](https://linkguard-tools.github.io/tools/mp4-metadata-inspector/) | Open an MP4 / MOV / M4V / WebM file and read its header: container, video codec and profile (H.264 / HEVC / VP9 / AV1), resolution, frame rate, rotation, audio tracks (codec, sample rate, channels, bitrate), duration, overall bitrate and moov position (fast start), with a simple YouTube / X / TikTok / Reels compatibility check and a text or JSON report — nothing uploaded |
| [Markdown table fixer & CSV/TSV converter](https://linkguard-tools.github.io/tools/markdown-table-fixer/) | Paste a broken Markdown table, CSV, TSV or an Excel copy (tab-separated): pad ragged columns, set alignment (:--- / :---: / ---:), escape pipes and line breaks inside cells as \| and <br>, and pad column widths counting full-width characters as two; copy or download clean Markdown, CSV (UTF-8 with BOM), TSV or an HTML table — nothing uploaded |
| [Prompt variable extractor & batch expander](https://linkguard-tools.github.io/tools/prompt-variable-tester/) | Paste a prompt with {{name}}, {{name:default}}, {topic} or [target]: it builds a form, previews live with character and rough token counts, and expands a CSV (columns matched by variable name) or line list in bulk to Markdown, JSONL or plain text — nothing uploaded |
| [JSON ⇔ CSV converter (auto-flatten)](https://linkguard-tools.github.io/tools/json-to-csv-converter/) | Paste JSON and flatten nested objects with dot paths into UTF-8 BOM CSV, TSV or JSONL; pick the array separator or expand object arrays, convert CSV/TSV back into a JSON array, and see the line and column of any syntax error — nothing uploaded |
| [Regex tester — highlight, capture groups, replace preview](https://linkguard-tools.github.io/tools/regex-tester/) | Paste a pattern and a test string to highlight matches live, with line and column, numbered and named capture groups, a replace preview ($1, $&, $<name>), a token breakdown and common patterns (g/i/m/s/u/y) — nothing uploaded |
| [JWT decoder — header, payload, expiry countdown](https://linkguard-tools.github.io/tools/jwt-decoder/) | Paste a JWT to decode its header and payload locally: claim meanings, a live countdown to exp, nbf and iat, alg warnings (none, missing signature) and the signature length. No signature verification — nothing uploaded |
| [Text diff checker — line and word highlights](https://linkguard-tools.github.io/tools/text-diff-checker/) | Paste two texts to compare them line by line: added, removed and changed lines with line numbers, word-level highlights, ignore case/whitespace/blank lines, unified diff copy and .diff download. Nothing uploaded |

## 26 paid tools (bought once)

Desktop apps, Notion templates, a WordPress plugin, Chrome extensions and an Excel pack. One-time purchase on BOOTH; on Gumroad the extensions also have optional Pro plans.

**Desktop apps (Windows / macOS / Linux, Python 3.10+)**

- [ClipDeck](https://linkguard-tools.github.io/#clipdeck) — YouTube and X video saving, clip ranges, SRT subtitles
- [KoeNote](https://linkguard-tools.github.io/#koenote) — Japanese transcription, SRT and meeting notes
- [Notion Export Rescue](https://linkguard-tools.github.io/#notion-export-rescue) — turn a Notion export into clean Markdown and Obsidian files
- [SubStyle](https://linkguard-tools.github.io/#substyle) — batch-format SRT subtitles, hand off ASS
- [KotobaProof](https://linkguard-tools.github.io/#kotobaproof) — pre-delivery QA for translations and subtitles
- [JournalSift](https://linkguard-tools.github.io/#journalsift) — 28 journal-entry tests and audit working papers
- [Notion Relink Pro](https://linkguard-tools.github.io/#notion-relink-pro) — stable IDs and rebuilt relations for a Notion export
- [QuietCut](https://linkguard-tools.github.io/#quietcut) — cut silence from audio/video and re-time SRT/VTT subtitles
- [ArcVault](https://linkguard-tools.github.io/#arcvault) — export Arc's sidebar (spaces, folders, pinned tabs) as bookmark HTML, Markdown, JSON and CSV
- [ClientPane](https://linkguard-tools.github.io/#clientpane) — turn a Notion export into one client portal HTML file (no guest seat)
- [LoudNorm Studio](https://linkguard-tools.github.io/#loudnorm-studio) — two-pass EBU R128 loudness normalisation with a measured true peak (YouTube −14, podcast −16, broadcast −23 LUFS)
- [XBookmark Vault](https://linkguard-tools.github.io/#xbookmark-vault) — X bookmarks, likes and posts into a searchable SQLite vault, with tags, notes and a self-contained HTML archive
- [PromptShelf](https://linkguard-tools.github.io/#prompt-shelf) — a local prompt library: full-text search, `{{variables}}` with defaults and live preview, line-diff version history, JSON/Markdown export
- [ReceiptSnap](https://linkguard-tools.github.io/#receipt-snap) — read Japanese and English receipt/invoice PDFs, name and file them by month, export CSV/TSV/JSON for the books (no OCR, no AI)
- [PackSeal](https://linkguard-tools.github.io/#pack-seal) — inspect a folder before you ship it: leave out build junk, block `.env` and key files, repair names that break on other machines, and write a ZIP with a manifest, checksums and an HTML report (and inspect a ZIP someone sent you)
- [ChatVault](https://linkguard-tools.github.io/#chatvault) — read a ChatGPT or Claude export and write it out as Markdown by project and month (YAML front matter for Obsidian), a self-contained searchable HTML archive, and JSON/CSV indexes; 100% local, trial writes 50 conversations per export
- [TwinLens](https://linkguard-tools.github.io/#twin-lens) — find byte-identical files, quarantine the spare copies instead of deleting them (`_TwinLens_Quarantine/` + `manifest.json`), undo any move, see folder sizes and an HTML report (no deletes, ever)
- [Keshikomi](https://linkguard-tools.github.io/#keshikomi) — match bank statement CSV/TSV lines to your invoice list (CSV/TSV): reconciled, needs review, unpaid and unmatched deposits, with the reason for every match, including deducted transfer fees, consolidated and split payments; exports an HTML report, CSVs and JSON; 100% local, Gumroad trial reconciles 25 invoices per run

**Notion**

- [LIFE IS RPG](https://linkguard-tools.github.io/#life-is-rpg) — gamified Notion life OS v2.1: one-tap checkboxes, Lv.1 start, 11 databases with the backstage ones kept on a settings page, bosses and titles, 8 themes (EN + JA), no AI

**Excel pack (no install)**

- [2027 Japan Tax Filing Spreadsheet Pack](https://linkguard-tools.github.io/#tax-prep-2027) — zero-install Excel / Google Sheets workbook ×2 (9 sheets, 2,562 formulas + deduction reconciliation & CSV duplicate checks, 0 errors; plus platform fee & net payout, ¥200k line check, BOOTH CSV paste and filing transfer sheet), a Notion import pack and a 43-item checklist for the Reiwa 8 tax year (filed 16 Feb – 15 Mar 2027); ¥980 on BOOTH / $9 on Gumroad ($6.75 with POCKET25); sold on its own (not in the All-Access Bundle). v1.1.1 (30 Dec 2026) adds locale-independent BOOTH CSV year detection, a 300-row paste-limit warning (D26), a count of orders dropped by duplicates (D27) and clearer fee wording — background: [BOOTH sales CSV notes (note article, Japanese)](https://note.com/aiiomo/n/n03b802d7bdf7); free web demo: https://pocketkit-tools.github.io/tools/tax-prep-2027-demo/

**WordPress**

- [InvoiceKit](https://linkguard-tools.github.io/#invoicekit) — qualified invoices, delivery notes and receipts for WooCommerce

**Chrome extensions**

- [Link Guard](https://linkguard-tools.github.io/#link-guard) — monitor and bulk-fix broken links in YouTube descriptions
- [Notion Clip Pro](https://linkguard-tools.github.io/#notion-clip-pro) — keep the whole page body when clipping to Notion
- [CommentScope for YouTube](https://linkguard-tools.github.io/#commentscope) — search every comment, export CSV
- [TweetClean Pro](https://linkguard-tools.github.io/#tweetclean) — bulk-delete and clean up past X posts
- [XVideo One](https://linkguard-tools.github.io/#xvideo-one) — one-click saving of X videos and GIFs

## This repository

The site behind https://linkguard-tools.github.io/, published with GitHub Pages from `main`:

- `index.html` — the store page (26 paid tools and 37 free tools, both languages)
- `tools/` — the 37 free browser tools and their index
- `privacy.html`, `terms.html`, `uninstall.html` — legal pages
- `sitemap.xml`, `robots.txt`

No build step: what is in `main` is what is served.

---

PocketKit — 日本語の紹介は https://linkguard-tools.github.io/ にあります。
Notion is a trademark of Notion Labs, Inc. Not affiliated with Notion.
