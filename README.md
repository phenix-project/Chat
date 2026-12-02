# Phenix Chat sources

This repository contains the source material and build tools for the [Phenix help notebook](https://notebook.google.com/notebook/8d07beb9-a0c1-4488-8406-16af381d94cc). The developer notebooks have their own instructions in [cctbx_dev_docs](cctbx_dev_docs/README) and [phenix_dev_docs](phenix_dev_docs/README).

## Source files

| Path | Use |
| --- | --- |
| `documentation/` | Categorized documentation PDFs for the user notebook |
| `phenix_docs/papers/` | Phenix papers in PDF format |
| `phenix_docs/newsletters/` | Archived newsletters |
| `phenix_docs/phil_etc/` | PHIL and atom selection reference |
| `phenix_docs/info.txt` | Notebook introduction and guidance for a fresh setup |
| `phenix_docs/videos.list` | YouTube links. Use individual video URLs as notebook sources. |
| `phenix_docs/video_transcripts/` | Local transcript archive |
| `phenix_docs/info_for_audio.txt` | Prompt for a Studio Audio Overview |
| `phenix_docs/documentation/combine_phenix_*.pdf` | Archive from the older six-PDF pipeline |

## Refresh the existing notebook

Start by recording the live source names and total, the previous refresh date, and the release used by the existing documentation. Use the live source list to decide what to replace, add, or remove. The checkout also contains historical copies that may never have been uploaded.

### 1. Rebuild the documentation

1. Find the current **official release** on the [Phenix releases and builds page](https://www.phenix-online.org/download/nightly_builds.cgi). Open its **docs** and **changelog** links and record the build ID and versioned documentation URL. The unversioned documentation landing page and an installed checkout can lag the release.
2. Use the matching release's HTML/TXT documentation tree. A local release installation or an official copy of its `doc/` tree works as input. When fetching the website, stay within the versioned documentation path, keep the directory structure, and follow the page links from the landing page. Check the top-level, reference, tutorial, overview, and FAQ indexes. Probe paths from the previous inventory as well, since some pages may have no incoming link. Record failed URLs and distinguish a confirmed missing page from a failed fetch.
3. Run the builder from the Chat checkout into a fresh staging directory. It requires Beautiful Soup (`beautifulsoup4`) and ReportLab.

```bash
docs=/path/to/the/matching/release/doc
stage=$(mktemp -d "${TMPDIR:-/tmp}/phenix-chat.XXXXXX")
mkdir -p "$stage/documentation"
python3 code/build_chat_docs.py --docs-dir "$docs" \
  --output-dir "$stage/documentation" > "$stage/build.log" 2>&1
cat "$stage/build.log"
```

You can use `phenix.python` in place of `python3` if that environment has the dependencies. The builder groups pages by topic, splits groups above `--max-pages` (default 20), and combines groups below `--min-pages` (default 3). These thresholds count input documents. The rendered PDF page count can be higher. A fresh output directory makes it easy to spot old files whose names no longer appear in the build.

4. Check the log for skipped inputs and failed outputs. Compare the fetched page paths and the actual PDF contents with the previous **categorized PDFs**. Match by relative documentation path where possible, since several directories contain files such as `index.html`. Use the same extraction method on both sides when counting text changes. Record added, changed, and absent pages, including their old and new PDF filenames and page numbers. A document moving between topical PDFs counts as a move.
5. Verify both AI tools explicitly. The conversational `phenix.agent` guide is normally `reference/agent.html`. The automated `phenix.ai_agent` guide is `reference/ai_agent.html`. Check the AI overview, AI analysis, and chatbot pages as well. Keep the conversational guide easy to identify as `phenix_agent.pdf`. If the builder groups it under another topic or misses table content, print the versioned guide from the browser as a standalone PDF and verify that its tables and command-line examples fit. Check the release notes for flags and behavior missing from the manual. Include a short dated supplement with the official source link when needed.
6. Open the rebuilt outputs and check text extraction, code wrapping, and table coverage. The stock builder can omit table cells and truncate long blocks. When using a corrected copy of the builder, archive that exact copy or patch with the refresh. Keep the input URLs, fetched-page inventory, build log, and checksums with the output.

The 2.3-6249 refresh used the [versioned documentation](https://www.phenix-online.org/version_docs/2.3-6249/) and its [release announcement](https://phenix-online.org/archives/list/phenixbb%40phenix-online.org/thread/ILMERNWWLESX5WCRLABGNYGGEINWXSKQ/). The announcement supplied the agent's `--effort` option, which the versioned guide omitted.

### 2. Check for new papers

Follow **Publications** on the [Phenix home page](https://www.phenix-online.org/) to the Phenix Project's bibliography. Sort it by publication date and check the [documentation bibliography](https://www.phenix-online.org/documentation/reference/citations.html) too. Record the date range used. Use the first journal publication date and compare titles and DOIs with the PDFs in `phenix_docs/papers/` and the notebook.

For each addition, save the publisher PDF or a public repository copy. Open the PDF and verify the title, DOI, version, and any relevant correction. Record the publication date, DOI, download URL, and upload filename. Keep the existing reference papers unless a specific duplicate or superseded edition is verified.

### 3. Check for new help videos

Check [Phenix Tutorials on YouTube](https://www.youtube.com/c/phenixtutorials/videos), including its live recordings, and the video links on the [Phenix workshops page](https://www.phenix-online.org/workshops_tutorials) and in the versioned docs. Use the video's upload date. Some workshop listings have slides only.

Compare YouTube video IDs with `phenix_docs/videos.list` and the live notebook. Short URLs and `watch?v=` URLs can refer to the same video. Add one individual watch URL per new source and verify that NotebookLM can process it. Record the coverage and date of the check even when there are zero additions. If you need to archive a transcript locally, see [Transcript archive](#transcript-archive).

### 4. Prepare and verify the NotebookLM update

- Make a list with the action, live source name, local replacement or addition, and reason. A matching filename is a replacement candidate. A new filename may be a new guide or a recategorized one. For an older filename that disappears, first confirm where its content went. Earlier versions of Chat included both the full Cryo-EM, Overview, and Tutorials bundles and their numbered parts.
- Stage a small upload folder with only the files to add or replace. Keep a separate full archive if needed. For an existing notebook, retain the historical papers, newsletters, PHIL/selection reference, help text, and videos that still belong there.
- Upload the staged PDFs, verify that the new sources finish processing, and check the new agent guide and any added papers by opening their source previews. Identify older copies before removing them, especially when both copies have the same filename. Verify the final source count against the starting count and the action list. A same-name replacement changes the total by zero.
- Save the upload checklist, page comparison, paper and video findings, and final verification with the release artifacts. Record any source you could not verify or add.

## Create a new notebook

1. Create a NotebookLM notebook with room for the full source set. Upload the categorized PDFs from the latest verified build, the paper and newsletter PDFs, the PHIL/selection reference, and `phenix_docs/info.txt`.
2. Add each individual YouTube watch link from `phenix_docs/videos.list` using the YouTube source option.
3. To generate a Studio Audio Overview, use `phenix_docs/info_for_audio.txt` as the customization prompt.

## Transcript archive

[`code/get_youtube_title.py`](code/get_youtube_title.py) can fetch a video title. [`code/get_youtube_transcript.py`](code/get_youtube_transcript.py) accepts one YouTube URL and uses Supadata to fetch its transcript. Configure your key in a temporary local copy of the script and keep that copy outside the checkout. Inspect the resulting text for errors before saving it under `phenix_docs/video_transcripts/`. NotebookLM takes the video URL directly.

## Historical build tools

The older pipeline used `crawler.py`, `sort_urls.py`, and `combine.py` with `run_combine.csh`, followed by printing combined HTML in a browser. Its output is archived under `phenix_docs/documentation/`. The current pipeline uses [`code/build_chat_docs.py`](code/build_chat_docs.py) with a local tree for the selected release.
