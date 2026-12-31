---
name: "marketing-ai-digest"
description: Marketing & AI Digest. Weekly digest of essential AI and marketing news, NZ startup news, newsletters and podcasts for a working marketer (NZ-based). Each week is written as a new tab in one Google Doc ("Marketing & AI Digest") and summarised by email. Use when the user asks for the weekly marketing/AI digest, runs /marketing-ai-digest, asks "what happened in marketing/AI this week", or asks a follow-up question about a past week, episode or news item.
---

# Marketing & AI Digest

One weekly briefing for a marketer: **the essential AI and marketing news** (launches, Google updates, platform changes, NZ industry moves, NZ startups, useful how-tos) plus **detailed notes from the tracked podcasts**. Everything lives in ONE Google Doc, with one tab per week.

## Modes

- **WEEKLY** (default; used by the Sunday scheduled task): build the new week's tab, then email the summary.
- **ASK**: the user asks about a past week, story or episode. Read the doc (all tabs) and answer from it, with links. Never invent anything that isn't in the doc or a source.
- **SETUP**: the user wants to add or remove a source, change caps or change the recipient. Edit the "Sources & settings" tab (tab `t.0`) instead of this file.

## The master Doc

- Title: **Marketing & AI Digest**
- Doc ID: `{{DOC_ID}}`
- URL: https://docs.google.com/document/d/{{DOC_ID}}/edit
- Owner: {{YOUR_EMAIL}}
- Tabs:
  - `t.0` "Sources & settings": news sources, podcasts, caps, recipient. **Read this first every run.**
  - Weekly tabs, newest first, e.g. "Week of 28 Nov–4 Dec 2026"

**Access: use Composio (Vomposio MCP) with Google Docs account alias `{{GOOGLE_ACCOUNT_ALIAS}}`** for every read and write. Start with `COMPOSIO_SEARCH_TOOLS` (session `{generate_id: true}`) and pass `account: "{{GOOGLE_ACCOUNT_ALIAS}}"` on every `COMPOSIO_MULTI_EXECUTE_TOOL` item.

Tools you need:
- `GOOGLEDOCS_GET_DOCUMENT_BY_ID` with `{id, includeTabsContent: true}`. This is large, so set `sync_response_to_workbench: true` and parse it in `COMPOSIO_REMOTE_WORKBENCH`.
- `GOOGLEDOCS_UPDATE_EXISTING_DOCUMENT` with `{document_id, edit_docs: [{addDocumentTab: {tabProperties: {title, index: 1}}}]}`. The new tab ID is in `replies[].addDocumentTab.tabProperties.tabId`.
- `GOOGLEDOCS_UPDATE_DOCUMENT_SECTION_MARKDOWN` with `{document_id, tab_id, markdown_text}` and no `start_index`, which appends to that tab.

**First run:** create an empty Google Doc called "Marketing & AI Digest", put its ID above, and fill the first tab ("Sources & settings") with these lists: news sources, podcasts with filters and caps, what counts as essential news, and the recipient email.

## WEEKLY mode

### 1. Set up
- Get today's date in Pacific/Auckland. The week covered is the 7 days ending today (e.g. "30 Nov–6 Dec 2026").
- Read the doc with all tabs. From `t.0`, take the news sources, the "essential news" rules, the podcast list with filters and caps, and the recipient.
- Check the most recent weekly tab. Don't repeat a news story or episode already covered there.
- If a tab named "Week of <this range>" already exists, it's a re-run: append only what's missing, or stop. Never make a second tab for the same week.

### 2. News: collect, then cut hard
For each news source, find items published in the window:
- `firecrawl_search` with `tbs: "qdr:w"` and `includeDomains: [<domain>]`, using queries tailored to the source, e.g. "AI launch", "Google update", "core update", "AI Mode", "ChatGPT", "Meta ads", "LinkedIn", "agency", "campaign".
- Or `firecrawl_scrape` the source's section page (markdown, `onlyMainContent`) for the latest headlines and dates.
- For **Caffeine** (caffeinedaily.co, NZ startups), scrape the homepage with `formats: ["query"]` (directQuote: "list every headline with date and summary"). Its article links load via JavaScript, so confirm each story you keep with a second source (`firecrawl_search` the headline: NZ Herald, RNZ, B2B News, Scoop) and link both. Keep notable funding rounds (Series A+ or AI-driven), launches, exits, founder lessons relevant to growth/marketing, and ecosystem news; skip small pre-seed rounds and event promos. Founder profiles about older news go under "Also on Caffeine this week", not as news.
- For **The Rundown AI**, scrape the newsletter archive (therundown.ai) and read the week's issues. Pull out launches and "how-to / tutorial" items.
- Open the article (scrape) for every item you keep, so the summary comes from the article, not the headline.

**Keep only the essentials, 6–12 items a week.** Rank by impact on a marketer's work:
1. **Must include**: major model or product launches (OpenAI, Google/Gemini, Anthropic, Meta, Microsoft, xAI, Perplexity, Canva, Adobe), Google Search/Ads/AI Overviews/AI Mode changes, core/spam updates, AI search/AEO changes, big platform changes (Meta/IG, LinkedIn, TikTok, YouTube) affecting reach, ads or measurement, privacy/regulation that changes practice.
2. **Include if strong**: NZ startup news (Caffeine), NZ industry moves (big agency wins, rebrands, notable campaigns, research, ASA rulings), practical how-tos with a clear workflow.
3. **Skip**: funding rounds with no product impact, opinion pieces, rumours, listicles, minor feature tweaks, duplicates of the same story (keep the best source and note the others).

If the same story appears in several sources, merge it into one item and list all the links.

### 3. Podcasts
For each show in `t.0`, apply its filter and cap:
- **Find**: `alexandria_library_read` / `firecrawl_scrape` alexandria `{provider: "youtube-com", capability: "videos/channel_videos", options: {channel: "<@handle or UC id>"}}`. Known channels: @AlexHormozi, UCTJmkA2-u7Kyblm5_P6tKdA (Marketing School), @TheMarketingMillennials, @LennysPodcast, @MyFirstMillionPod, @TheDiaryOfACEO, @Zaniaguy. For audio-only shows use Apple Podcasts pages: The Game id1254720112, Marketing Over Coffee id251299460, Everyone Hates Marketers id1221256195, TMC id1852679203. Use `formats: ["query"]` with a directQuote prompt to list the latest episodes compactly.
  - **Don't use JSON extraction on YouTube channel pages.** It invents results.
- **Check dates and re-runs** with `videos/video_details` (`publish_date`, and the description often says "originally aired…"). Skip re-runs, shorts, clips, trailers, and audio re-releases of videos already covered.
- **Transcript**: `videos/video_transcript` with `language: "en"`. **Always pass `language: "en"`**, because the default track is sometimes an auto-dub (Bengali, Arabic, …). Large results come back "retained": read them with the `firecrawl` `bash` capability (`jq -r '.data.alexandria[N].data.full_text' response.json`), one transcript at a time. If there's no transcript, use detailed show notes and mark the episode "notes only", or skip it and give the reason. The Particle podcast index needs terms accepted in the Firecrawl dashboard, so skip it if it errors.
- Weekly "full episode" compilations (e.g. Marketing School's 1h+ episode) usually overlap the daily episodes. Prefer the dailies and list the compilation as "also released".

### 4. Write the week's tab

**Reader**: a busy, visual marketer who skims. Every item must be readable in about 10 seconds. Short lines, bold labels, emoji markers, a chart or diagram wherever there's a real number or a framework. Cut anything that doesn't change what the reader does. Aim for a 2-minute skim (60 seconds + Top 5) and an 8-minute full read.

**Writing rules**
- One idea per line. Sentences under about 20 words. No paragraphs longer than 2 lines.
- Each news item is 3–4 short lines (What / So what / ▶ Do this / 🔗). Minor stories go in a "⚡ Quick hits" one-line list at the end of their section, not as full items.
- Legend at the top: 🔥 Must know · 👀 Worth a look · ▶ Do this · 🔗 Sources. Prefix every `###` news headline with 🔥 or 👀.
- Section headings carry an emoji (⚡ ✅ 🚀 🔎 📱 🇳🇿 🦄 🛠️ 🎧 🗂️).

**Steps**
1. Create the tab: `addDocumentTab` with title `Week of <range>` and `index: 1`.
2. Append the markdown in **chunks split at each `## ` heading** (split Podcasts per episode too), one `GOOGLEDOCS_UPDATE_DOCUMENT_SECTION_MARKDOWN` call per chunk, in order. Avoid raw angle brackets, lines that are only `---`, `#anchor` links, and more than one table per chunk.
3. **Visuals.** Where you want an image, put a line that is only `IMG:<key>` in the markdown. After all chunks are in, read the tab, and for each placeholder paragraph (process in reverse index order, one batch): `deleteParagraphBullets` if it's bulleted (and set indentStart/indentFirstLine to 0), `deleteContentRange` the placeholder text (not its newline), and `insertInlineImage` at that index with **both** `objectSize.width` and `objectSize.height` (height = width × pixel height ÷ pixel width; download the image in the workbench and read its size with PIL). Widths: charts 380–420pt, diagrams 460pt, thumbnails 220pt. Never exceed 460pt including indent, or Docs crops the image. Markdown `![]()` images come out only 200pt wide, so don't use them.
   - **Charts** (only with real numbers from the sources): build in `COMPOSIO_REMOTE_WORKBENCH` by POSTing a Chart.js v2 config to `https://quickchart.io/chart/create` (`width` 600, `height` 300 or 200, `devicePixelRatio` 2, `backgroundColor` white) and use the returned URL. Bars, no legend for single series, datalabels on, title says the unit. Palette: indigo #4F46E5, teal #14B8A6, amber #F59E0B, grey #CBD5E1 for "before".
   - **Diagrams** for podcast frameworks with steps or stages: draw them with PIL in the workbench (don't use Graphviz: its PNG DPI metadata makes Docs crop the image). A left-to-right row of 3–5 rounded boxes in the palette with white text (bold step title ~50px, one short sub-line ~36px, wrapped to the box), grey arrow triangles between boxes, canvas about 1800×360px, DejaVuSans fonts from /usr/share/fonts/truetype/dejavu/. Keep each sub-line to about 5 words. Save as PNG, upload with `upload_local_file`, and insert using the returned `s3_url`.
   - **Episode thumbnails**: `https://img.youtube.com/vi/<videoId>/mqdefault.jpg` under each episode heading.
   - **Tables** for comparisons (✅ won / ❌ lost, rule-of-thumb tables, Top 5 actions).
   - Aim for 4–6 charts/diagrams a week plus thumbnails. Never chart estimates you made up.
4. **Table of contents.** The Docs API can't insert Google's native TOC, so the first chunk includes a plain "🧭 Table of contents" list: one bullet per H2 section and one indented bullet per podcast episode (H3), with text exactly matching the heading text, no H4s. After everything is appended, read the tab, map each heading's text to its `headingId`, and turn each TOC bullet into a link with `updateTextStyle` `{link: {heading: {id: <headingId>, tabId: <tabId>}}}, fields: "link"`. Link the "(… episode)" references in the Top 5 table the same way.

Structure (markdown you append):

```
# Marketing & AI Digest — Week of <range>
⏱ 2-min skim (60 seconds + Top 5) · 8-min full read · 📰 <n> stories · 🎧 <n> episodes
🔥 Must know · 👀 Worth a look · ▶ Do this · 🔗 Sources

## ⚡ This week in 60 seconds
- 📊 **Bold takeaway.** One short line of why.   (3–5 bullets, each starts with an emoji)

🧭 Table of contents
- ✅ Top 5 actions this week
- 🚀 AI launches & product updates
- … every H2, with podcast episode titles as indented bullets under 🎧 Podcasts

## ✅ Top 5 actions this week
| # | ▶ Do this | ⏱ About | Why |
(each "Do this" links to its source or episode)

## 🚀 AI launches & product updates
### 🔥 Headline in plain words
**What:** one sentence (who, what, date).
**So what:** one sentence for a marketer.
**▶ Do this:** one concrete action (if there is one).
🔗 [Source](url) · [Source](url)

**⚡ Quick hits**
- **Bold name** (date): one line. [Source](url)

## 🔎 Google, search & AI search      (same format; add IMG:<chart> under a headline when there's a number)
## 📱 Social & ad platforms
## 🇳🇿 NZ marketing
## 🦄 NZ startups                      (then "☕ Also on Caffeine" one-liners)
## 🛠️ How-tos worth copying
### Task
1. 3–4 short numbered steps
🔗 [Source](url)

## 🎧 Podcasts
### Show — Episode title
IMG:t_<videoId>
Speaker, role · date · ▶ [Watch](url) · ✅ Full transcript / 📝 Notes only · (sponsor, if any)

#### Big idea
One or two sentences.

#### Frameworks & models
- **Name (~timestamp):** one line.   (add IMG:<diagram> or a table for the main framework)

#### Advice & principles
- 2–3 bullets

#### Tactics & examples
- 1–2 bullets

#### Notable lines
- "Verbatim quote under 15 words." — Speaker   (max 2)

#### Contrarian / nuance
- 1 bullet

#### Actions
- ▶ 1–3 actions

## 🗂️ Also released, not covered
- One line each, with link and reason.
```

Podcast sub-sections are **Heading 4** (`####`), each on its own line with the content below it. Leave out any section that's empty that week rather than padding it.

**Accuracy rules**: summarise only what the source says. Dates come from the article or episode metadata. Mark sponsored episodes and sponsor claims as such. YouTube auto-captions mis-hear names, so leave out doubtful proper nouns. Quotes must be verbatim and under 15 words. Never invent stats, quotes or features. Charts use only numbers stated in the source.

### 5. Verify
Re-read the doc (`includeTabsContent`, parsed in the workbench) and confirm: the new tab sits at index 1; it has the H2 sections and H4 podcast sub-headings; no `IMG:` placeholders remain and the expected number of inline objects exist; the table of contents links resolve to heading IDs. If content landed in the wrong tab, remove it and redo the tab-scoped append. If an image fails to insert, leave the text and drop the placeholder.
**Fallback**: if tab creation fails twice, create a standalone doc with `GOOGLEDOCS_CREATE_DOCUMENT_MARKDOWN` (title "Marketing & AI Digest — Week of <range>"), and say so in the email.

### 6. Email
With the Gmail connector `send_message`, send to the recipient in `t.0` (default {{YOUR_EMAIL}}).
- Subject: `Marketing & AI Digest — <range> (<n> news · <n> episodes)`
- `htmlBody`: short, skimmable HTML (emoji section labels, bold takeaways, short lists, links; the week's charts may be included as `<img>` using the same quickchart URLs) containing "This week in 60 seconds", "Top 5 actions", a one-line list of every news headline with its link, a one-line list of episodes, and a prominent link to the week's tab: `https://docs.google.com/document/d/{{DOC_ID}}/edit?tab=<tabId>`.
- `body`: the same as plain text.
- Address the reader as "user", never by name.
- If nothing new was found, still send a short email listing the sources checked.

### 7. Finish
End with a short summary: tab link, counts, items skipped and why, unreachable sources, and whether the email was sent.

## ASK mode
Read the doc with all tabs (workbench), find the relevant week, item or episode, and answer with links to the tab and the original source.
