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

After screening, export the DOI list from the relevant-articles toolbar and use **ArticleFetcher v0.5.2** to download open-access PDFs. The window title should read `Article Fetcher v0.5.2`. v0.5.1 and earlier can save a different paper under the Step 4 filename. Delete those files and download again with v0.5.2.

**Download ArticleFetcher v0.5.2:**

- Windows: [China](https://app.reguverse.com/downloads/ArticleFetcher-Windows.zip) · [International](https://app.team-ra.org/downloads/ArticleFetcher-Windows.zip)
- macOS: [China](https://app.reguverse.com/downloads/ArticleFetcher-macOS-GUI.zip) · [International](https://app.team-ra.org/downloads/ArticleFetcher-macOS-GUI.zip)

You can also use the **Windows** / **macOS** links next to “Batch PDF download tool” on Step 4 in the assistant.

1. Click **Export DOIs** and save the CSV (number, title, DOI, suggested filename).
2. Download ArticleFetcher from the links above (or from the Step 4 toolbar).
3. Open the **Fetch** tab:
   - **DOI CSV**: the file you just exported
   - **Output dir**: the folder where PDFs should be saved
   - **Email (API ID)**: an email for Unpaywall
   - Check **Bypass system proxy** if a VPN or proxy blocks downloads
4. Click **Start Download**. When it finishes, the same folder contains `download_report.csv`. The tool reads the DOI on the first pages of each PDF. If that DOI is a different article, the file is not saved and the row is failed. Do not rename another PDF to the suggested filename and upload it.
5. Back in Step 4, click **Import Batch Results** and select `download_report.csv` to mark which articles have full text.

![ArticleFetcher Fetch: choose the DOI CSV and output folder, then start the download](/guide/af/fetch.png)

Paywalled or failed items can still be marked by hand in the table. To split PDFs into included/excluded folders after appraisal, use [Step 7 Organize](./eu-step7.html#af-organize).

## Next Step

→ [Safety Data (Step 5)](./eu-step5)
