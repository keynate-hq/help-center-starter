# help-center-starter

A dependency-free, accessible help center starter in a single `index.html`: category cards, instant article search, a reading view, popular articles, and a "Was this helpful?" feedback prompt. This is a new open-source project with no claimed users or adoption.

## Quick start

```bash
git clone https://github.com/keynate-hq/help-center-starter.git
cd help-center-starter
python3 -m http.server 8000
```

Open http://localhost:8000, or open `index.html` directly. No build step, no dependencies.

## Features

- Semantic HTML, labelled search, and keyboard-friendly navigation.
- Sample articles grouped by category (Getting started, Account, Billing, Troubleshooting).
- Search across titles and body text with a live result count.
- Feedback buttons that record the reader's answer locally and show a thank-you state — wire them to your analytics or support tool.
- A contact section placeholder for email or chat links.

## Customizing

Edit the product name in `index.html`, colors in the `:root` CSS variables, and the `ARTICLES` array in the script. For real content, load articles from your CMS or docs API with the same fields: `title`, `category`, `summary`, and `body` (an array of paragraphs).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Disclosure

Maintained by Kanhaiya Kumar, founder of Keynate (https://keynate.com). The starter itself is fully open source.

## License

[MIT](LICENSE)
