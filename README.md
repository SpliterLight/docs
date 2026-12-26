# SpliterLight Tools field guide

[English tools](https://tools.splinterlight.win/) · [中文版](https://tools.splinterlight.win/zh/)

Pick a tool, replace the example and press Run or Ctrl/⌘ + Enter. Copy the output or download the rendered image. A link such as [JSON](https://tools.splinterlight.win/#json) selects a tool without embedding your input.

| Task | How to use it | Limits |
| --- | --- | --- |
| JSON formatting and minification | Paste valid JSON, with double quotes. | Quote long IDs to avoid numeric rounding. |
| CSV and YAML | CSV uses headers. JSON to CSV accepts a list of flat objects. YAML uses the core schema. | Formula-like CSV fields are escaped. Comments and formatting do not round-trip. |
| Base64, hex, URL, HTML | The string Hello becomes SGVsbG8= in Base64. URL mode encodes one component. | UTF-8 text, not binary files. HTML handles five special characters. |
| UUID, time, regex | Enter a count from 1–1000, ISO 8601 with timezone, or a JS pattern without delimiters. | Unix input up to 10 digits is seconds, longer is milliseconds. Regex stops at 1 s or 1,000 matches. |
| SHA-256, base conversion, query | Hash UTF-8 text, enter 0xff or paste ?x=1&x=2. | BigInt for integers. Duplicate query keys are preserved. |
| Lines, statistics, slugs | Remove exact duplicate lines, sort naturally, count code points and whitespace-separated words, or make a lowercase slug. | Sorting follows browser locale. |
| Colors and QR | Try #f63 or 255,102,51. QR encodes a short string as a 768 px PNG. | Check the destination before sharing. |
| Compress or convert | Pick PNG, JPEG or WebP, choose a maximum width and download. | 20 MB, 32 MP, one frame. JPEG uses white behind transparent pixels. Quality affects JPEG/WebP. Some outputs may be larger. |

Text is limited to one million JS string units. Avoid pasting secrets on shared devices. Clear input and clipboard when finished. Report issues with made-up data at [Tools](https://github.com/SpliterLight/tools/issues).
