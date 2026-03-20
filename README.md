# The Data Schmata

**Turn your real data into fake "schmata" data for safe use with LLMs.**

A browser-based synthetic data generator with built-in k-anonymity privacy analysis. Upload a CSV, configure column types, and download a statistically equivalent dataset where every name, email, salary, and ID is synthetic — but the distributions and structure are preserved.

**[Try it live](https://promptletariat.com/apps/21-data-schmata.html)**

## Why This Exists

You want to use an LLM to analyze workforce data — run attrition models, spot engagement patterns, draft summaries. But you can't paste employee records into ChatGPT. Names, salaries, performance ratings — that's a compliance nightmare.

The Data Schmata generates a statistically equivalent fake version of your data. Same distributions, same correlations — but fully synthetic. Upload real data. Download schmata data. Feed the schmata to your LLM without losing sleep.

## Features

- **Column-type detection** — Automatically identifies names, emails, dates, salaries, categories, Likert scales, and more
- **Statistical sampling** — Preserves frequency distributions for categorical data and uses Box-Muller transforms for continuous variables
- **k-Anonymity analysis** — Flags combinations of quasi-identifiers (department + location + job level) where fewer than *k* people share the same profile, based on Sweeney (2002)
- **Side-by-side privacy comparison** — See whether synthetic data resolved the privacy risks present in the original
- **Row exclusion** — Optionally exclude high-risk rows before generating synthetic data
- **Distribution charts** — Visual comparison of original vs. synthetic distributions for every column
- **100% client-side** — No server, no login, no data transmission. Everything runs in your browser.

## How It Works

1. **Upload** a CSV (or try the built-in sample dataset)
2. **Configure** column types (auto-detected, manually adjustable)
3. **Generate** synthetic data with adjustable noise levels and row counts
4. **Compare** distributions and k-anonymity side by side
5. **Download** the synthetic CSV

## The Research Behind It

**k-Anonymity** (Sweeney, 2002) is a privacy metric from the data anonymization literature. A dataset satisfies k-anonymity when every combination of quasi-identifiers maps to at least *k* people. If k=1, a unique combination exists and an attacker with outside knowledge could match someone to a specific row — even without names or emails.

This tool checks singles, pairs, and triples of quasi-identifier columns and flags any combination where the group size falls below your chosen *k* threshold.

> Sweeney, L. (2002). k-Anonymity: A model for protecting privacy. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems*, 10(5), 557–570.

## Tech Stack

- React 18 (via CDN — no build step)
- Babel standalone (in-browser JSX compilation)
- PapaParse (CSV parsing)
- Lodash (statistical utilities)
- Tailwind CSS
- Zero dependencies to install. Single HTML file. Open it in a browser and it works.

## Running Locally

```bash
# Clone the repo
git clone https://github.com/marykatestimmler-dev/data-schmata.git

# Open in browser — that's it
open index.html
```

No `npm install`. No build step. No server.

## Contributing

Contributions welcome! Some ideas:

- **Differential privacy** — Add Laplacian noise mechanisms as an alternative to frequency-based sampling
- **Correlation preservation** — Copula-based methods to better preserve multivariate structure
- **More column types** — Address, zip code, geographic coordinates
- **Export formats** — JSON, Parquet, Excel
- **Accessibility** — Screen reader improvements, keyboard navigation
- **Localization** — Support for non-English name generation

Please open an issue before starting major work so we can discuss the approach.

## License

MIT — see [LICENSE](LICENSE) for details.

## About

Built by [Mary Kate Stimmler](https://www.linkedin.com/in/marykatestimmler/) as part of the [Promptletariat](https://promptletariat.com) collection — free, browser-based HR tools grounded in I/O psychology and behavioral science.

100% vibe-coded. Use at your own risk.
