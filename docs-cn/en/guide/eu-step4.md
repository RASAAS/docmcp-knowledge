# Literature Screening (Step 4)

::: info
The current Step-by-step operating guide is maintained in Chinese. Read [Step 4](/zh/guide/eu-step4) after the [overview](/zh/guide/eu-ce-overview). English translation will follow after that text is confirmed.
:::

## Overview

Step 4 performs automated screening (Title/Abstract Screening) on literature search results, determining relevance of each article based on the inclusion/exclusion criteria defined in Step 3.

## Upload Search Results

Before executing Step 4, upload exported literature files:

1. Click "Upload" in the Step 4 panel
2. Select the database source
3. Upload files:
   - **PubMed**: Upload `.nbib` format files
   - **Embase / Cochrane / ScienceDirect**: Upload `.ris` format files
4. System automatically parses, counts articles, and deduplicates

## Workflow

1. **Auto batch processing**: AI screens literature in batches
2. **Progress monitoring**: Real-time progress display
3. **Review results**: View screening decisions and reasoning for each article
4. **Approve**: Confirm screening results

## Ethical Contraindications (Optional)

If the target indication has ethical constraints preventing randomized controlled trials (RCTs), enable the "Ethical Contraindications" option and describe the specific indications. When enabled, AI will not exclude articles solely for lacking RCT evidence, prioritizing observational studies and clinical experience with similar devices.

## Batch Processing

Due to potentially large numbers of articles (dozens to thousands), Step 4 uses batch processing:

- Each batch processes a group of articles
- Auto-continue mode runs batches sequentially
- Pause to switch to manual batch-by-batch confirmation
- Results are merged automatically after all batches complete

### Auto-continue Mode

- Enabled by default
- Progress bar shows real-time status
- Click "Pause" to switch to manual mode
- Auto-pauses on error for review

## Screening Output

Each article receives:
- **Relevant**: Included for full-text appraisal
- **Irrelevant**: Excluded with documented reasoning

Consolidated statistics:
- Total retrieved
- After deduplication
- Included count
- Excluded count (by exclusion reason)

## Batch download full text with ArticleFetcher {#af-fetch}

After screening, use the local companion tool **ArticleFetcher v0.6.6** (or later) directly from Step 4 to auto-download open-access (OA) PDFs and sync full-text marks in real time. Check that the window title reads `Article Fetcher v0.6.6` or newer (v0.5.1 and earlier lack verification and can save the wrong paper under the Step 4 filename).

**Download ArticleFetcher (also available under the "Appraisal Method" button in the top-right header of Step 4):**

- Windows: [China](https://app.reguverse.com/downloads/ArticleFetcher-Windows.zip) · [International](https://app.team-ra.org/downloads/ArticleFetcher-Windows.zip)
- macOS: [China](https://app.reguverse.com/downloads/ArticleFetcher-macOS-GUI.zip) · [International](https://app.team-ra.org/downloads/ArticleFetcher-macOS-GUI.zip)

### Option 1: One-Click Auto Download + Single-Tab Browser Relay (Recommended)

All PDF traffic stays on your machine (the local companion listens on `127.0.0.1:18321`), with no manual CSV export or import required:

1. **Launch ArticleFetcher and keep it running in the background**
   Unzip and open ArticleFetcher. If a VPN or system proxy interferes with scholarly APIs, check **Bypass system proxy** inside the tool.
2. **Switch to the Relevant tab in Step 4 and click "One-Click Auto Download (N)"**
   - Only unmarked articles are queued; articles you already marked as **No**, **Non-EN**, **Non-PR**, or **Custom Excluded** are never overwritten.
   - While scanning, the progress bar tracks **Downloaded**, **Manual Open (Free OA)**, and **Paywalled** counts. Action buttons and row links stay locked until scanning completes so you never trigger duplicate downloads; they unlock automatically once all articles are checked.
   - Directly downloadable OA PDFs (PMC OA, EuropePMC, Unpaywall, etc.) undergo **two-layer verification** (first-pages DOI match, or title core-term + first-author surname verification when DOI is absent), are renamed and archived into `article-pdfs/step4_YYYYMMDD_HHMMSS/`, and are automatically marked **Yes (green check)** in Step 4.
3. **Click "Download free articles (N)" for sequential single-tab browser relay**
   - Some publishers (such as Wiley) require a normal browser session for OA PDFs; these are listed with a **Free article** link.
   - After scanning completes, click **Download free articles (N)** (or click an individual row's **Free article** link):
     - The browser opens **one single temporary tab** and steps through each free PDF link using your active browser session (preventing popup blocks and leftover tab clutter).
     - ArticleFetcher automatically **watches your `Downloads` folder**: as soon as each PDF finishes saving, it verifies, renames, moves it into the batch folder, refreshes `download_report.csv`, marks the article **Yes** in Step 4, and navigates that **same tab** to the next article.
     - Once the last free article is archived, the temporary tab **closes automatically**. You can click **Skip current** or **Stop & close tab** at any time if a publisher is slow.
4. **Paywalled articles & manual overrides**
   - For **Paywalled** rows, open **Direct link / DOI / PubMed** via institutional access. While **Watch Downloads** is active, PDFs you save manually to `Downloads` are also auto-verified, renamed, archived, and marked.
   - You can manually toggle **Yes / No** or exclusion flags at any time before approval (or after reopening Step 4). Clicking an active **Yes** again clears it back to unmarked, and your latest manual choice is immediately persisted across refreshes.

### Option 2: Legacy CSV Export / Import (Offline Fallback)

If you need to download PDFs on another computer, open the **More** menu on the Relevant articles toolbar:

1. Click **Export DOIs** to save the CSV (number, title, DOI, suggested filename).
2. Open ArticleFetcher's **Fetch** tab, select the CSV and output folder, enter an email for Unpaywall, and click **Start Download**. The tool writes `download_report.csv` and verifies each PDF before saving. Do not manually rename an unrelated PDF to the suggested filename.
3. Back in Step 4, open **More -> Import Batch Results** and upload `download_report.csv` to bulk-mark available full texts.

![ArticleFetcher Fetch: choose the DOI CSV and output folder, then start the download](/guide/af/fetch.png)

To organize downloaded PDFs into Included / Excluded folders after full-text appraisal, see [Step 7 Organize](./eu-step7.html#af-organize).

## Next Step

→ [Safety Data (Step 5)](./eu-step5)
