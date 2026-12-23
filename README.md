<div align="center">

<img src="assets/hero.svg" alt="Sift AI, a personal daily news brief that filters the news and delivers one carefully selected article" width="100%" />

<h1>Personal AI news brief, delivered by email</h1>

Sift AI gathers reporting and editorials across your topics, scores each article against criteria you control, and sends one strong read with key takeaways and a vocabulary note. It runs open models on a Kaggle GPU that shuts down after the job.

[How it works](#how-sift-ai-works) · [Email preview](#your-daily-brief) · [Configure it](#personalize-your-news-brief) · [Setup](#setup) · [FAQ](#faq)

[![Daily workflow](https://img.shields.io/github/actions/workflow/status/bytebymanas/Sift-AI/daily_colab_trigger.yml?style=flat-square&logo=githubactions&label=daily%20workflow)](https://github.com/bytebymanas/Sift-AI/actions/workflows/daily_colab_trigger.yml)
[![Latest commit](https://img.shields.io/github/last-commit/bytebymanas/Sift-AI?style=flat-square&logo=git)](https://github.com/bytebymanas/Sift-AI/commits/main)
[![GitHub stars](https://img.shields.io/github/stars/bytebymanas/Sift-AI?style=flat-square&logo=github)](https://github.com/bytebymanas/Sift-AI/stargazers)

</div>

## Your daily brief

Sift AI is a configurable AI news aggregator and daily news digest pipeline powered by open models. Rather than asking a model to rewrite an article, it discovers stories, extracts and cleans the source text with Python, then uses models to evaluate the reporting and explain why a story is worth your time.

<p align="center"><img src="assets/email-preview.svg" alt="Graphite and lime visual concept for a Sift AI daily email, with a selected story, takeaways, and a vocabulary card" width="620" /></p>

The email can include the reason a story was selected, factual takeaways, a vocabulary lesson, estimated reading time, a link to the original, and an attached print-ready PDF. Multiple recipients are placed in BCC, and delivery includes a plain-text version. The image is a visual concept; the current email generator lives in the notebook.

> **The source article is not rewritten.** Python extracts and cleans the text. Models score it and identify optional supporting material; Python applies the changes.

## How Sift AI works

<p align="center"><img src="assets/signal-flow.gif" alt="Animated overview of Sift AI: discover news and editorials, score stories against your preferences, then deliver one article with takeaways" width="100%" /></p>

The visual system pairs deep graphite surfaces with a bright lime signal color. Labels and numbers carry meaning alongside color, while the diagrams keep motion slow and purposeful.

The pipeline narrows a broad set of news and editorial sources into one daily recommendation:

<p align="center"><img src="assets/pipeline.svg" alt="Seven-stage pipeline: collect news, filter metadata, extract and clean articles, score candidates, compare finalists, remove promotional paragraphs, and email the selected story" width="100%" /></p>

1. **Discover:** collect NewsData results for configured topics and editorial RSS feeds.
2. **Filter:** remove stale items, videos, galleries, and duplicate stories before downloading pages.
3. **Extract:** clean article text with `trafilatura` and BeautifulSoup fallbacks; detect truncated pages.
4. **Score:** rate candidates individually to reduce position bias.
5. **Compare:** review the strongest finalists and apply your weighted criteria in Python.
6. **Clean:** a model can identify promotional paragraphs; Python removes them with guardrails.
7. **Deliver:** create the email and optional PDF, then send the brief.

## Personalize your news brief

Edit `USER_CONFIG` near the top of [`sift-ai.ipynb`](sift-ai.ipynb). Choose topics, source regions, editorial feeds, article length, ranking weights, vocabulary level, recipients, and whether to attach the full article as a PDF.

```python
USER_CONFIG = {
    "preferred_topics": ["artificial intelligence", "technology", "business", "world news"],
    "include_indian_sources": True,
    "include_global_sources": True,
    "include_editorials": True,
    "preferred_word_range": {"min": 500, "ideal": 750, "max": 1100},
    "ranking_weights": {
        "writing_quality": 25,
        "depth_and_context": 20,
        "topic_relevance": 15,
        "credibility": 15,
        "english_learning_value": 15,
        "freshness": 5,
        "length_fit": 5,
    },
    "minimum_article_score": 7.2,
    "vocabulary_profile": "Expressive English",
    "takeaway_count": 4,
    "recipients": ["you@example.com"],
    "send_full_article_in_pdf": True,
    "dry_run": True,
}
```

Length and topic preferences guide ranking; they are not hard gates. A strong story outside the preferred list can still be selected. Set `dry_run` to `True` to render the email and PDF without sending them.

### Model fallback chains

Each task has an ordered model chain. A backup is tried after a real error, timeout, or invalid output. Missing models are skipped. Scoring, selection, ad spotting, takeaways, and vocabulary are handled as separate jobs, so one optional writing step can fail without discarding the brief.

<p align="center"><img src="assets/models.svg" alt="Sift AI model chains for scoring, selecting finalists, and writing takeaways, with ordered backups" width="100%" /></p>

<p align="center"><img src="assets/model-fallback.gif" alt="A model fallback animation showing the primary model timing out and the ordered backup taking over" width="100%" /></p>

<p align="center"><img src="assets/scoring.svg" alt="Seven weighted news ranking criteria: five model-scored editorial qualities and two Python-calculated factors" width="100%" /></p>

<p align="center"><img src="assets/scoring-motion.gif" alt="A calm animated preview of article score weights, with writing quality, depth, and relevance" width="100%" /></p>

## Setup

### Requirements

- A Kaggle account with GPU notebook access
- A NewsData API key
- A Gmail account with an app password
- A GitHub repository and Kaggle API credentials for the automated workflow

### 1. Configure the Kaggle notebook

Clone the repository and set your Kaggle username in the root [`kernel-metadata.json`](kernel-metadata.json):

```json
"id": "YOUR_KAGGLE_USERNAME/sift-ai-daily-runner"
```

The notebook is `sift-ai.ipynb`. Install the Kaggle CLI and push the root directory once:

```bash
python -m pip install kaggle
export KAGGLE_USERNAME="your_username"
export KAGGLE_KEY="your_kaggle_api_key"
kaggle kernels push -p .
```

Open the notebook on Kaggle and add these secrets under **Add-ons → Secrets**:

| Secret | Purpose |
| --- | --- |
| `NEWSDATA_API_KEY` | NewsData API access |
| `GMAIL_ADDRESS` | Sender address and destination for failure alerts |
| `GMAIL_APP_PASSWORD` | Gmail app password for SMTP |
| `RECIPIENT_EMAIL` | Fallback recipient list; separate addresses with commas |

Recipients listed in `USER_CONFIG["recipients"]` take precedence over `RECIPIENT_EMAIL`.

### 2. Configure GitHub Actions

In **Settings → Secrets and variables → Actions**, add `KAGGLE_USERNAME` and `KAGGLE_KEY`. The workflow at [`.github/workflows/daily_colab_trigger.yml`](.github/workflows/daily_colab_trigger.yml) supports manual runs and `repository_dispatch` events named `trigger_colab_run`.

For a daily schedule, configure an external scheduler to send a POST request to:

```text
https://api.github.com/repos/bytebymanas/Sift-AI/dispatches
```

Use the headers `Authorization: Bearer YOUR_TOKEN`, `Accept: application/vnd.github+json`, and `Content-Type: application/json`, with this JSON body:

```json
{"event_type":"trigger_colab_run"}
```

The workflow accepts scheduled dispatches from 06:00 to 08:00 India Standard Time. It also supports a manual run from the GitHub Actions tab.

## Design and reliability

- **Article integrity:** source article prose is not model-generated or rewritten.
- **Weighted selection:** Python combines model scores with configurable freshness and length scores.
- **Graceful optional steps:** ad cleanup, takeaways, and vocabulary can fail without losing the selected article.
- **Visible failures:** a failed run logs an error and attempts to send an alert to the sender address.
- **Private delivery:** all reader addresses are sent in BCC.
- **No always-on server:** inference runs in a Kaggle notebook and the GPU is released when the run ends.

## Technology

| Area | Tools |
| --- | --- |
| News sources | NewsData API, RSS via `feedparser` |
| Article extraction | `trafilatura`, BeautifulSoup |
| Model runtime | Ollama and configurable open-weight models |
| Agent orchestration | CrewAI, Pydantic |
| Email and PDF | Gmail SMTP, HTML email, WeasyPrint |
| Automation | Kaggle notebooks, GitHub Actions, external scheduler |

## FAQ

<details>
<summary><b>Do I need to run a server?</b></summary>

No. The workflow launches a Kaggle notebook for each run. The GPU is not kept online between runs.
</details>

<details>
<summary><b>Can I send the brief to more than one person?</b></summary>

Yes. Add addresses to `USER_CONFIG["recipients"]` or use the `RECIPIENT_EMAIL` secret. Reader addresses are sent in BCC.
</details>

<details>
<summary><b>Can I use different Ollama models?</b></summary>

Yes. Update the model settings and ordered `model_chains` in `USER_CONFIG`. Keep model size and download time within the Kaggle run’s available resources.
</details>

<details>
<summary><b>Why did a scheduled run stop?</b></summary>

Check the GitHub Actions run log and the external scheduler first. A fine-grained GitHub token used by the scheduler can expire; renew it and confirm the dispatch request returns HTTP 204.
</details>

## License

This project is proprietary. See [`LICENSE`](LICENSE) for the terms.

<div align="center">

**Sift through the noise. Keep the signal.**

</div>
