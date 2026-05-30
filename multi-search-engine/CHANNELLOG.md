#Multi Search Engine

## Basic information

- **Name**: multi-search-engine
- **Version**: v2.0.1
- **Description**: Integrate 17 search engines (8 domestic + 9 international), support advanced search syntax
- **Release time**: 2026-02-06

## Search engine

**Domestic (8)**: Baidu, Bing, 360, Sogou, WeChat, Toutiao, Jisilu
**International (9)**: Google, DuckDuckGo, Yahoo, Brave, Startpage, Ecosia, Qwant, WolframAlpha

## Core functions

- Advanced search operators (site:, filetype:, intitle:, etc.)
- DuckDuckGo Bangs shortcut commands
- Time filter (hour/day/week/month/year)
- Privacy-protected search
- WolframAlpha knowledge calculation

## Update record

### v2.0.1 (2026-02-06)
- Streamline documents and optimize publishing

### v2.0.0 (2026-02-06)
- Added 9 new international search engines
- Enhanced deep search capabilities

### v1.0.0 (2026-02-04)
- Initial version: 8 domestic search engines

## Usage example

```javascript
// Google search
web_fetch({"url": "https://www.google.com/search?q=python"})

//private search
web_fetch({"url": "https://duckduckgo.com/html/?q=privacy"})

//Search within the site
web_fetch({"url": "https://www.google.com/search?q=site:github.com+python"})
```

MIT License