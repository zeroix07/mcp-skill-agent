# Encoding configuration decoding

## Identify signals

1. API returns with `_encoded: true` flag
2. The `definition` field is a Base64 string instead of JSON
3. There are `atob()`/`btoa()` + `TextEncoder`/`TextDecoder` + XOR in JS
4. There is `obfuscationKey` in Runtime config

```bash
grep -oE '(atob|btoa|obfuscation|_encoded)' /tmp/*.js | sort | uniq -c
grep -oE 'obfuscationKey:"[^"]*"' /tmp/page.html
```

## Common solutions

### Base64 + XOR

```python
import base64,json

def decode(encoded, key):
    raw = base64.b64decode(encoded)
    key_bytes = key.encode('utf-8')
    decrypted = bytes([raw[i] ^ key_bytes[i % len(key_bytes)] for i in range(len(raw))])
    return json.loads(decrypted.decode('utf-8'))
```

### Shortcode mapping (component/property name abbreviation)

`C74`/`p29` replaces `StudioBackground`/`color` in the configuration.

```bash
grep -oE '(codeToComponent|codeToProp)' /tmp/bundle.js
```

The mapping table is usually generated dynamically - all names are assigned `C{nn}`/`p{nn}` numbers in alphabetical order.

## Key source

| Frame | Position |
|------|------|
| Nuxt.js | `public:{obfuscationKey:"..."}` in HTML |
| Next.js | runtimeConfig of `__NEXT_DATA__` |
| SPA | bundle constant or `window.__CONFIG__` |

## Find the decoding function

```bash
grep -l '_encoded' /tmp/*.js
grep -A3 '_encoded' /tmp/bundle.js
# Pattern: if (t._encoded) { return decode(t.definition, key) }
```