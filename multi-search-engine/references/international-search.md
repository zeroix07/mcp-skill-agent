#International search engine in-depth search guide

## 🔍 Google deep search

### 1.1 Basic advanced search operators

| Operator | Function | Example | URL |
|--------|------|------|-----|
| `""` | Exact match | `"machine learning"` | `https://www.google.com/search?q=%22machine+learning%22` |
| `-` | Exclude keywords | `python -snake` | `https://www.google.com/search?q=python+-snake` |
| `OR` | OR operation | `machine learning OR deep learning` | `https://www.google.com/search?q=machine+learning+OR+deep+learning` |
| `*` | Wildcard | `machine * algorithms` | `https://www.google.com/search?q=machine+*+algorithms` |
| `()` | Group | `(apple OR microsoft) phones` | `https://www.google.com/search?q=(apple+OR+microsoft)+phones` |
| `..` | Number range | `laptop $500..$1000` | `https://www.google.com/search?q=laptop+%24500..%241000` |

### 1.2 Site and file search

| Operator | Function | Example |
|--------|------|------|
| `site:` | Site search | `site:github.com python projects` |
| `filetype:` | File type | `filetype:pdf annual report` |
| `inurl:` | URL contains | `inurl:login admin` |
| `intitle:` | The title contains | `intitle:"index of" mp3` |
| `intext:` | The text contains | `intext:password filetype:txt` |
| `cache:` | View cache | `cache:example.com` |
| `related:` | Related websites | `related:github.com` |
| `info:` | Website information | `info:example.com` |

### 1.3 Time filtering parameters

| Parameters | Meaning | URL examples |
|------|------|---------|
| `tbs=qdr:h` | Past 1 hour | `https://www.google.com/search?q=news&tbs=qdr:h` |
| `tbs=qdr:d` | Past 24 hours | `https://www.google.com/search?q=news&tbs=qdr:d` |
| `tbs=qdr:w` | Past 1 week | `https://www.google.com/search?q=news&tbs=qdr:w` |
| `tbs=qdr:m` | Past 1 month | `https://www.google.com/search?q=news&tbs=qdr:m` |
| `tbs=qdr:y` | Past 1 year | `https://www.google.com/search?q=news&tbs=qdr:y` |
| `tbs=cdr:1,cd_min:1/1/2024,cd_max:12/31/2024` | Custom date range | All year 2024 |

### 1.4 Language and region filtering

| Parameters | Function | Example |
|------|------|------|
| `hl=en` | Interface language | `https://www.google.com/search?q=test&hl=en` |
| `lr=lang_zh-CN` | Search result language | `https://www.google.com/search?q=test&lr=lang_zh-CN` |
| `cr=countryCN` | Country/Region | `https://www.google.com/search?q=test&cr=countryCN` |
| `gl=us` | Location | `https://www.google.com/search?q=test&gl=us` |

### 1.5 Special search types

| Type | URL | Description |
|------|-----|------|
| Image search | `https://www.google.com/search?q={keyword}&tbm=isch` | `tbm=isch` means image |
| News search | `https://www.google.com/search?q={keyword}&tbm=nws` | `tbm=nws` means news |
| Video search | `https://www.google.com/search?q={keyword}&tbm=vid` | `tbm=vid` means video |
| Map search | `https://www.google.com/search?q={keyword}&tbm=map` | `tbm=map` means map |
| Shopping search | `https://www.google.com/search?q={keyword}&tbm=shop` | `tbm=shop` means shopping |
| Book Search | `https://www.google.com/search?q={keyword}&tbm=bks` | `tbm=bks` means books |
| Academic Search | `https://scholar.google.com/scholar?q={keyword}` | Google Scholar |

### 1.6 Google Deep Search Example

```javascript
// 1. Search for Python machine learning projects on GitHub
web_fetch({"url": "https://www.google.com/search?q=site:github.com+python+machine+learning"})

// 2. Search for machine learning tutorials in PDF format in 2024
web_fetch({"url": "https://www.google.com/search?q=machine+learning+tutorial+filetype:pdf&tbs=cdr:1,cd_min:1/1/2024"})

// 3. Search for Python related pages whose title contains "tutorial"
web_fetch({"url": "https://www.google.com/search?q=intitle:tutorial+python"})

// 4. Search for news from the past week
web_fetch({"url": "https://www.google.com/search?q=AI+breakthrough&tbs=qdr:w&tbm=nws"})

// 5. Search Chinese content (interface in English, results in Chinese)
web_fetch({"url": "https://www.google.com/search?q=artificial intelligence&lr=lang_zh-CN&hl=en"})

// 6. Search for laptops in a specific price range
web_fetch({"url": "https://www.google.com/search?q=laptop+%241000..%242000+best+rating"})

// 7. Search results that exclude Wikipedia
web_fetch({"url": "https://www.google.com/search?q=python+programming+-wikipedia"})

// 8. Search academic literature
web_fetch({"url": "https://scholar.google.com/scholar?q=deep+learning+optimization"})

// 9. Search cached pages (view deleted content)
web_fetch({"url": "https://webcache.googleusercontent.com/search?q=cache:example.com"})

// 10. Search related websites
web_fetch({"url": "https://www.google.com/search?q=related:stackoverflow.com"})
```

---

## 🦆 DuckDuckGo Deep Search

### 2.1 DuckDuckGo Features

| Features | Syntax | Examples |
|------|------|------|
| **Bangs shortcut** | `!abbreviation` | `!g python` → Google search |
| **Password generation** | `password` | `https://duckduckgo.com/?q=password+20` |
| **Color Conversion** | `color` | `https://duckduckgo.com/?q=+%23FF5733` |
| **Short link** | `shorten` | `https://duckduckgo.com/?q=shorten+example.com` |
| **QR code generation** | `qr` | `https://duckduckgo.com/?q=qr+hello+world` |
| **Generate UUID** | `uuid` | `https://duckduckgo.com/?q=uuid` |
| **Base64 codec** | `base64` | `https://duckduckgo.com/?q=base64+hello` |

### 2.2 DuckDuckGo Bangs Complete List

#### Search engine

| Bang | Jump target | Example |
|------|---------|------|
| `!g` | Google | `!g python tutorial` |
| `!b` | Bing | `!b weather` |
| `!y` | Yahoo | `!y finance` |
| `!sp` | Startpage | `!sp privacy` |
| `!brave` | Brave Search | `!brave tech` |

#### Programming development

| Bang | Jump target | Example |
|------|---------|------|
| `!gh` | GitHub | `!gh tensorflow` |
| `!so` | Stack Overflow | `!so javascript error` |
| `!npm` | npmjs.com | `!npm express` |
| `!pypi` | PyPI | `!pypi requests` |
| `!mdn` | MDN Web Docs | `!mdn fetch api` |
| `!docs` | DevDocs | `!docs python` |
| `!docker` | Docker Hub | `!docker nginx` |

#### Knowledge Encyclopedia

| Bang | Jump target | Example |
|------|---------|------|
| `!w` | Wikipedia | `!w machine learning` |
| `!wen` | Wikipedia English | `!wen artificial intelligence` |
| `!wt` | Wiktionary | `!wt serendipity` |
| `!imdb` | IMDb | `!imdb inception` |

#### Shopping price

| Bang | Jump target | Example |
|------|---------|------|
| `!a` | Amazon | `!a wireless headphones` |
| `!e` | eBay | `!e vintage watch` |
| `!ali` | AliExpress | `!ali phone case` |

#### Map location

| Bang | Jump target | Example |
|------|---------|------|
| `!m` | Google Maps | `!m Beijing` |
| `!maps` | OpenStreetMap | `!maps Paris` |

### 2.3 DuckDuckGo search parameters

| Parameters | Function | Example |
|------|------|------|
| `kp=1` | Strictly safe search | `https://duckduckgo.com/html/?q=test&kp=1` |
| `kp=-1` | Turn off SafeSearch | `https://duckduckgo.com/html/?q=test&kp=-1` |
| `kl=cn` | China region | `https://duckduckgo.com/html/?q=news&kl=cn` |
| `kl=us-en` | US English | `https://duckduckgo.com/html/?q=news&kl=us-en` |
| `ia=web` | Web results | `https://duckduckgo.com/?q=test&ia=web` |
| `ia=images` | Image results | `https://duckduckgo.com/?q=test&ia=images` |
| `ia=news` | News results | `https://duckduckgo.com/?q=test&ia=news` |
| `ia=videos` | Video results | `https://duckduckgo.com/?q=test&ia=videos` |

### 2.4 DuckDuckGo Deep Search Example

```javascript
// 1. Use Bang to jump to Google search
web_fetch({"url": "https://duckduckgo.com/html/?q=!g+machine+learning"})

// 2. Directly search projects on GitHub
web_fetch({"url": "https://duckduckgo.com/html/?q=!gh+react"})

// 3. Find answers on Stack Overflow
web_fetch({"url": "https://duckduckgo.com/html/?q=!so+python+list+comprehension"})

// 4. Generate password
web_fetch({"url": "https://duckduckgo.com/?q=password+16"})

// 5. Base64 encoding
web_fetch({"url": "https://duckduckgo.com/?q=base64+hello+world"})

// 6. Color code conversion
web_fetch({"url": "https://duckduckgo.com/?q=%23FF5733"})

// 7. Search YouTube videos
web_fetch({"url": "https://duckduckgo.com/html/?q=!yt+python+tutorial"})

// 8. View Wikipedia
web_fetch({"url": "https://duckduckgo.com/html/?q=!w+artificial+intelligence"})

// 9. Amazon product search
web_fetch({"url": "https://duckduckgo.com/html/?q=!a+laptop"})

// 10. Generate QR code
web_fetch({"url": "https://duckduckgo.com/?q=qr+https://github.com"})
```

---

## 🔎 Brave Search in-depth search

### 3.1 Brave Search Features

| Function | Parameters | Example |
|------|------|------|
| **Independent index** | No dependence on Google/Bing | Own crawler index |
| **Goggles** | Custom search rules | Create personalized filters |
| **Discussions** | Forum discussion search | Aggregate Reddit and other forums |
| **News** | News Aggregation | Independent News Index |

### 3.2 Brave Search Parameters

| Parameters | Function | Example |
|------|------|------|
| `tf=pw` | This week | `https://search.brave.com/search?q=news&tf=pw` |
| `tf=pm` | This month | `https://search.brave.com/search?q=tech&tf=pm` |
| `tf=py` | This year | `https://search.brave.com/search?q=AI&tf=py` |
| `safesearch=strict` | Strict security | `https://search.brave.com/search?q=test&safesearch=strict` |
| `source=web` | Web search | Default |
| `source=news` | News search | `https://search.brave.com/search?q=tech&source=news` |
| `source=images` | Image search | `https://search.brave.com/search?q=cat&source=images` |
| `source=videos` | Video search | `https://search.brave.com/search?q=music&source=videos` |
### 3.3 Brave Search Goggles (custom filters)

Goggles allows creating custom search rules:

```
$discard // Discard all
$boost,site=stackoverflow.com // Boost Stack Overflow
$boost,site=github.com // Boost GitHub
$boost,site=docs.python.org // Boost Python documentation
```

### 3.4 Brave Search Deep Search Example

```javascript
// 1. Technology news this week
web_fetch({"url": "https://search.brave.com/search?q=technology&tf=pw&source=news"})

// 2. AI development this month
web_fetch({"url": "https://search.brave.com/search?q=artificial+intelligence&tf=pm"})

// 3. Image search
web_fetch({"url": "https://search.brave.com/search?q=machine+learning&source=images"})

// 4. Video tutorial
web_fetch({"url": "https://search.brave.com/search?q=python+tutorial&source=videos"})

// 5. Use independent index search
web_fetch({"url": "https://search.brave.com/search?q=privacy+tools"})
```

---

## 📊 WolframAlpha Knowledge Computing Search

### 4.1 WolframAlpha data type

| Type | Query Example | URL |
|------|---------|-----|
| **Math Calculation** | `integrate x^2 dx` | `https://www.wolframalpha.com/input?i=integrate+x%5E2+dx` |
| **Unit conversion** | `100 miles to km` | `https://www.wolframalpha.com/input?i=100+miles+to+km` |
| **Currency Conversion** | `100 USD to CNY` | `https://www.wolframalpha.com/input?i=100+USD+to+CNY` |
| **Stock Data** | `AAPL stock` | `https://www.wolframalpha.com/input?i=AAPL+stock` |
| **Weather Query** | `weather in Beijing` | `https://www.wolframalpha.com/input?i=weather+in+Beijing` |
| **Population data** | `population of China` | `https://www.wolframalpha.com/input?i=population+of+China` |
| **Chemical Elements** | `properties of gold` | `https://www.wolframalpha.com/input?i=properties+of+gold` |
| **Nutrition Facts** | `nutrition of apple` | `https://www.wolframalpha.com/input?i=nutrition+of+apple` |
| **Date calculation** | `days between Jan 1 2020 and Dec 31 2024` | Date interval calculation |
| **Time Zone Conversion** | `10am Beijing to New York` | Time Zone Conversion |
| **IP address** | `8.8.8.8` | IP information query |
| **Barcode** | `scan barcode 123456789` | Barcode information |
| **Airplane flight** | `flight AA123` | Flight information |

### 4.2 WolframAlpha deep search example

```javascript
// 1. Calculate points
web_fetch({"url": "https://www.wolframalpha.com/input?i=integrate+sin%28x%29+from+0+to+pi"})

// 2. Solve the equation
web_fetch({"url": "https://www.wolframalpha.com/input?i=solve+x%5E2-5x%2B6%3D0"})

// 3. Currency real-time exchange rate
web_fetch({"url": "https://www.wolframalpha.com/input?i=100+USD+to+CNY"})

// 4. Stock real-time data
web_fetch({"url": "https://www.wolframalpha.com/input?i=Apple+stock+price"})

// 5. City weather
web_fetch({"url": "https://www.wolframalpha.com/input?i=weather+in+Shanghai+tomorrow"})

// 6. National statistical information
web_fetch({"url": "https://www.wolframalpha.com/input?i=GDP+of+China+vs+USA"})

// 7. Chemical calculations
web_fetch({"url": "https://www.wolframalpha.com/input?i=molar+mass+of+H2SO4"})

// 8. Physical constants
web_fetch({"url": "https://www.wolframalpha.com/input?i=speed+of+light"})

// 9. Nutritional information
web_fetch({"url": "https://www.wolframalpha.com/input?i=calories+in+banana"})

// 10. Historical date
web_fetch({"url": "https://www.wolframalpha.com/input?i=events+on+July+20+1969"})
```

---

## 🔧 Startpage Private Search

### 5.1 Startpage features

| Function | Description | URL |
|------|------|-----|
| **Proxy Browsing** | Access search results anonymously | Click "View Anonymously" |
| **No Tracking** | Does not record search history | Enabled by default |
| **EU Servers** | Protected by EU privacy laws | Data in Europe |
| **Proxy Image** | Image proxy loading | Hide IP |

### 5.2 Startpage parameters

| Parameters | Function | Example |
|------|------|------|
| `cat=web` | Web search | Default |
| `cat=images` | Image search | `...&cat=images` |
| `cat=video` | Video search | `...&cat=video` |
| `cat=news` | News search | `...&cat=news` |
| `language=english` | English results | `...&language=english` |
| `time=day` | Past 24 hours | `...&time=day` |
| `time=week` | Past week | `...&time=week` |
| `time=month` | Past month | `...&time=month` |
| `time=year` | Past year | `...&time=year` |
| `nj=0` | Close family filter | `...&nj=0` |

### 5.3 Startpage deep search example

```javascript
// 1. Private search
web_fetch({"url": "https://www.startpage.com/sp/search?query=privacy+tools"})

// 2. Image privacy search
web_fetch({"url": "https://www.startpage.com/sp/search?query=nature&cat=images"})

// 3. News of the week (privacy mode)
web_fetch({"url": "https://www.startpage.com/sp/search?query=tech+news&time=week&cat=news"})

// 4. English result search
web_fetch({"url": "https://www.startpage.com/sp/search?query=machine+learning&language=english"})
```

---

## 🌍 Comprehensive search strategy

### 6.1 Select engine by search target
| Search target | Preferred engine | Alternative engine | Reason |
|---------|---------|---------|------|
| **Academic Research** | Google Scholar | Google, Brave | Scholarly Resource Index |
| **Programming Development** | Google | GitHub(DuckDuckGo bang) | Comprehensive technical documentation |
| **Privacy Sensitive** | DuckDuckGo | Startpage, Brave | Do Not Track Users |
| **Live News** | Brave News | Google News | Independent News Index |
| **Knowledge Computing** | WolframAlpha | Google | Structured Data |
| **Chinese content** | Google HK | Bing | Good Chinese optimization |
| **European Perspective** | Qwant | Startpage | EU Compliance |
| **Environmental Support** | Ecosia | DuckDuckGo | Search for tree planting |
| **NO FILTER** | Brave | Startpage | Unbiased Results |

### 6.2 Multi-engine cross-validation

```javascript
//Strategy: Multi-engine search for the same keyword, compare results
const keyword = "climate change 2024";

// Get different perspectives
const searches = [
  { engine: "Google", url: `https://www.google.com/search?q=${keyword}&tbs=qdr:m` },
  { engine: "Brave", url: `https://search.brave.com/search?q=${keyword}&tf=pm` },
  { engine: "DuckDuckGo", url: `https://duckduckgo.com/html/?q=${keyword}` },
  { engine: "Ecosia", url: `https://www.ecosia.org/search?q=${keyword}` }
];

//Analyze the difference in results of different engines
```

### 6.3 Time-sensitive search strategy

| Timeliness requirements | Engine selection | Parameter settings |
|-----------|----------|----------|
| **Real-time (hourly)** | Google News, Brave News | `tbs=qdr:h`, `tf=pw` |
| **Recent (day level)** | Google, Brave | `tbs=qdr:d`, `time=day` |
| **This week** | All engines | `tbs=qdr:w`, `tf=pw` |
| **This month** | All engines | `tbs=qdr:m`, `tf=pm` |
| **History** | Google Scholar | Academic Archives |

### 6.4 In-depth search in professional fields

#### Technology Development

```javascript
// GitHub project search
web_fetch({"url": "https://duckduckgo.com/html/?q=!gh+tensorflow+stars:%3E1000"})

// Stack Overflow questions
web_fetch({"url": "https://duckduckgo.com/html/?q=!so+python+memory+leak"})

//MDN documentation
web_fetch({"url": "https://duckduckgo.com/html/?q=!mdn+javascript+async+await"})

// PyPI package
web_fetch({"url": "https://duckduckgo.com/html/?q=!pypi+requests"})

// npm package
web_fetch({"url": "https://duckduckgo.com/html/?q=!npm+express"})
```

#### Academic Research

```javascript
// Google Scholar Paper
web_fetch({"url": "https://scholar.google.com/scholar?q=deep+learning+2024"})

// Search PDF papers
web_fetch({"url": "https://www.google.com/search?q=machine+learning+filetype:pdf+2024"})

// arXiv paper
web_fetch({"url": "https://duckduckgo.com/html/?q=site:arxiv.org+quantum+computing"})
```

#### Financial Investment

```javascript
// Stock real-time data
web_fetch({"url": "https://www.wolframalpha.com/input?i=AAPL+stock"})

// exchange rate conversion
web_fetch({"url": "https://www.wolframalpha.com/input?i=EUR+to+USD"})

// Search financial report PDF
web_fetch({"url": "https://www.google.com/search?q=Apple+Q4+2024+earnings+filetype:pdf"})
```

#### News and Current Affairs

```javascript
// Google News
web_fetch({"url": "https://www.google.com/search?q=breaking+news&tbm=nws&tbs=qdr:h"})

// Brave News
web_fetch({"url": "https://search.brave.com/search?q=world+news&source=news"})

//DuckDuckGo News
web_fetch({"url": "https://duckduckgo.com/html/?q=tech+news&ia=news"})
```

---

## 🛠️ Summary of advanced search techniques

### URL encoding tool function

```javascript
//URL encoding keywords
function encodeKeyword(keyword) {
  return encodeURIComponent(keyword);
}

// Example
const keyword = "machine learning";
const encoded = encodeKeyword(keyword); // "machine%20learning"
```

### Batch search template

```javascript
//Multi-engine batch search function
function generateSearchUrls(keyword) {
  const encoded = encodeURIComponent(keyword);
  return {
    google: `https://www.google.com/search?q=${encoded}`,
    google_hk: `https://www.google.com.hk/search?q=${encoded}`,
    duckduckgo: `https://duckduckgo.com/html/?q=${encoded}`,
    brave: `https://search.brave.com/search?q=${encoded}`,
    startpage: `https://www.startpage.com/sp/search?query=${encoded}`,
    bing_intl: `https://cn.bing.com/search?q=${encoded}&ensearch=1`,
    yahoo: `https://search.yahoo.com/search?p=${encoded}`,
    ecosia: `https://www.ecosia.org/search?q=${encoded}`,
    qwant: `https://www.qwant.com/?q=${encoded}`
  };
}

// Usage example
const urls = generateSearchUrls("artificial intelligence");
```

### Time filter shortcut function

```javascript
// Google time filter URL generation
function googleTimeSearch(keyword, period) {
  const periods = {
    hour: 'qdr:h',
    day: 'qdr:d',
    week: 'qdr:w',
    month: 'qdr:m',
    year: 'qdr:y'
  };
return `https://www.google.com/search?q=${encodeURIComponent(keyword)}&tbs=${periods[period]}`;
}

// Usage example
const recentNews = googleTimeSearch("AI breakthrough", "week");
```

---

## 📝 Complete search example set

```javascript
// ==================== Technology Development ====================

// 1. Search for high-star Python projects on GitHub
web_fetch({"url": "https://www.google.com/search?q=site:github.com+python+stars:%3E1000"})

// 2. Stack Overflow best answer
web_fetch({"url": "https://duckduckgo.com/html/?q=!so+best+way+to+learn+python"})

// 3. MDN document query
web_fetch({"url": "https://duckduckgo.com/html/?q=!mdn+promises"})

// 4. Search npm package
web_fetch({"url": "https://duckduckgo.com/html/?q=!npm+axios"})

// ==================== Academic Research ====================

// 5. Google Scholar paper
web_fetch({"url": "https://scholar.google.com/scholar?q=transformer+architecture"})

// 6. Search PDF papers
web_fetch({"url": "https://www.google.com/search?q=attention+is+all+you+need+filetype:pdf"})

// 7. Latest papers on arXiv
web_fetch({"url": "https://duckduckgo.com/html/?q=site:arxiv.org+abs+quantum"})

// ==================== News and Current Affairs ====================

// 8. Google latest news (last 1 hour)
web_fetch({"url": "https://www.google.com/search?q=breaking+news&tbs=qdr:h&tbm=nws"})

// 9. Brave’s tech news this week
web_fetch({"url": "https://search.brave.com/search?q=technology&tf=pw&source=news"})

// 10. DuckDuckGo News
web_fetch({"url": "https://duckduckgo.com/html/?q=world+news&ia=news"})

// ==================== Financial Investment ====================

// 11. Stock real-time data
web_fetch({"url": "https://www.wolframalpha.com/input?i=Tesla+stock"})

// 12. Currency exchange rate
web_fetch({"url": "https://www.wolframalpha.com/input?i=1+BTC+to+USD"})

// 13. Company financial report PDF
web_fetch({"url": "https://www.google.com/search?q=Microsoft+annual+report+2024+filetype:pdf"})

// ==================== Knowledge calculation ====================

// 14. Mathematical calculations
web_fetch({"url": "https://www.wolframalpha.com/input?i=derivative+of+x%5E3+sin%28x%29"})

// 15. Unit conversion
web_fetch({"url": "https://www.wolframalpha.com/input?i=convert+100+miles+to+kilometers"})

// 16. Nutritional information
web_fetch({"url": "https://www.wolframalpha.com/input?i=protein+in+chicken+breast"})

// ==================== Privacy-protected search ====================

// 17. DuckDuckGo Private Search
web_fetch({"url": "https://duckduckgo.com/html/?q=privacy+tools"})

// 18. Startpage anonymous search
web_fetch({"url": "https://www.startpage.com/sp/search?query=secure+messaging"})

// 19. Brave tracking-free search
web_fetch({"url": "https://search.brave.com/search?q=encryption+software"})

// ==================== Advanced combination search ====================

// 20. Google multi-condition precise search
web_fetch({"url": "https://www.google.com/search?q=%22machine+learning%22+site:github.com+filetype:pdf+2024"})

// 21. Exclude searches from specific sites
web_fetch({"url": "https://www.google.com/search?q=python+tutorial+-wikipedia+-w3schools"})

// 22. Price range search
web_fetch({"url": "https://www.google.com/search?q=laptop+%24800..%241200+best+review"})

// 23. Use Bangs to jump quickly
web_fetch({"url": "https://duckduckgo.com/html/?q=!g+site:medium.com+python"})

// 24. Image search (Google)
web_fetch({"url": "https://www.google.com/search?q=beautiful+landscape&tbm=isch"})

// 25. Academic citation search
web_fetch({"url": "https://scholar.google.com/scholar?q=author:%22Geoffrey+Hinton%22"})
```

---

## 🔐 Privacy Protection Best Practices

### Search engine privacy level

| Engine | Trace Level | Data Retention | Encryption | Recommended Scenarios |
|------|---------|---------|------|---------|
| **DuckDuckGo** | No Tracking | No Retention | Yes | Daily Privacy Search |
| **Startpage** | No tracking | No retention | Yes | Requires Google results but protects privacy |
| **Brave** | No tracking | No reservations | Yes | Independently indexed, unbiased |
| **Qwant** | No Tracking | No Reserve | Yes | EU Compliance Requirements |
| **Google** | Highly Tracked | Long-Term Retention | Yes | Personalized Results Required |
| **Bing** | Moderate Tracking | Long Term Retention | Yes | Microsoft Services Integration |

### Private Search Suggestions

1. **Daily Use**: DuckDuckGo or Brave
2. **Need Google results but protect privacy**: Startpage
3. **Academic Research**: Google Scholar (less tracking for academic use)
4. **Sensitive Query**: Use Tor Browser + DuckDuckGo onion service
5. **Cross-device synchronization**: Avoid logging into search engine accounts

---

## 📚 References

- [Full list of Google search operators](https://support.google.com/websearch/answer/...)
- [Full list of DuckDuckGo Bangs](https://duckduckgo.com/bang)
- [Brave Search Documentation](https://search.brave.com/help/...)
- [WolframAlpha examples](https://www.wolframalpha.com/examples/)