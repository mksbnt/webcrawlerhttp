# webcrawlerhttp

Recursive Node.js CLI web crawler with JSDOM link extraction, proxy support, and Jest unit tests.

## Overview

`webcrawlerhttp` is a command-line tool designed to systematically traverse websites starting from a target base URL. It crawls same-origin pages recursively, extracts internal links via `jsdom`, tracks crawl frequencies across all discovered paths, and prints a formatted frequency report to stdout.

### Key Capabilities

- **Recursive Same-Origin Traversal:** Follows internal links while avoiding crawling external hostnames or escaping the target origin.
- **URL Normalization:** Strips trailing slashes and normalizes protocols/hostnames to prevent duplicate crawl requests.
- **HTML Link Extraction:** Leverages `jsdom` to parse raw HTML documents and extract relative and absolute `<a href="...">` targets.
- **HTTP/HTTPS Proxy Support:** Configured with `isomorphic-fetch` and `https-proxy-agent` for reliable HTTP traffic routing.
- **Structured Frequency Reporting:** Aggregates discovered routes and outputs a clean report sorted by incoming link frequency.

## Tech Stack

- **Runtime:** Node.js
- **HTTP Client:** `isomorphic-fetch`
- **DOM Parser:** `jsdom`
- **Proxy Agent:** `https-proxy-agent`
- **Test Framework:** `jest`

## Project Structure

```text
webcrawlerhttp/
├── src/
│   ├── core/
│   │   ├── main.core.js        # Core crawling logic & HTML fetcher
│   │   └── main.core.test.js   # Jest unit test suite
│   ├── helpers/
│   │   └── report.helper.js    # Link frequency aggregator & printer
│   └── constants/
│       └── env.constants.js    # Proxy & environment configuration
├── index.js                    # CLI entry point
├── package.json
└── README.md
```

## Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/mksbnt/webcrawlerhttp.git
cd webcrawlerhttp

# Install dependencies
npm install
```

### Usage

```bash
# Start crawler by specifying target URL
npm start https://example.com
```

### Testing

```bash
# Run unit tests with Jest
npm test
```
