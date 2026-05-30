# Configuration parameter extraction

Configuration values must be pulled from the origin, no guesswork. (Example of wrong guess: 60x difference in color, completely different pattern)

## Source (by priority)

### 1. Expose REST API

```bash
# Search the JS bundle for API endpoints
grep -oE 'api/(presets|shaders|collections)[^"]*' /tmp/*.js
# Call directly
curl -s -L --compressed 'https://example.com/api/collections/slug/uuid'
```

API returns may be encoded → see `encoded-definitions.md`

### 2. Nuxt.js Payload

```bash
grep -oE '_payload\.json[^"]*' /tmp/page.html # payload URL
grep -oE 'public:\{[^}]*\}' /tmp/page.html # runtime config (may contain key)
```

### 3. Next.js

```bash
# App Router (RSC)
grep -oE '"(scene|glass|postProcessing)":\{' /tmp/page.html
# Pages Router
grep -o '<script id="__NEXT_DATA__"[^>]*>[^<]*' /tmp/page.html | sed 's/.*>//'
```

### 4. Inline JSON / window global variables

```bash
grep -oE 'window\.__CONFIG__\s*=\s*\{[^;]+' /tmp/page.html
```

### 5. JS Bundle Default Value (Last Resort)

```bash
grep -oE '(config|options|settings)\s*=\s*\{' /tmp/entry-chunk.js
```

## Verify

- Color range: 0-1 or 0-255?
- resolution: pixel value or scale factor?
- boolean: `false` Skip entire rendering pass?