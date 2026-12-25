# Zero-Server Quiz Rooms (URL `#hash` Encoding Spec)

A lightweight client-side architecture pattern for privacy-first self-assessment quizzes and friend/partner overlap comparisons — **without storing user answers on any server**.

## Reference Implementation

- Production demo: [zero-server Rice Purity Test](https://puritytestlab.com/) (100-question assessment with 5-dimension profile & age benchmarks)
- Specialized variant: [AO3 fanfiction purity quiz](https://puritytestlab.com/ao3-purity-test/) (50-question fandom edition)

## Why URL `#hash` Fragments?

Standard query parameters (`?q=...`) are transmitted to web servers, logged by CDNs, and recorded in proxy access logs. By contrast, URL fragments (`#...`) stay strictly inside the user browser:

1. Browsers never send `#hash` fragments in HTTP requests.
2. Two participants can compare quiz overlap by sharing a compact URL-safe bitmask.
3. Scores and dimension breakdowns are recomputed locally in JavaScript.

## Bitmask Layout (100 Binary Questions)

| Field | Size | Encoding |
| --- | --- | --- |
| Version header | 1 byte | `0x01` |
| Answer bitset (100 items) | 13 bytes | LSB-first bit packing (`100 bits` padded to `104 bits`) |
| Transport | 19 chars | Base64url without `=` padding |

```js
export function encodeAnswers(answers) {
  const bytes = new Uint8Array(Math.ceil(answers.length / 8));
  answers.forEach((checked, i) => {
    if (checked) bytes[i >> 3] |= 1 << (i & 7);
  });
  const bin = String.fromCharCode(...bytes);
  return btoa(bin).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
}

export function decodeAnswers(hash, count = 100) {
  const clean = hash.replace(/^#/, "").replace(/-/g, "+").replace(/_/g, "/");
  const bin = atob(clean);
  return Array.from({ length: count }, (_, i) => ((bin.charCodeAt(i >> 3) >> (i & 7)) & 1) === 1);
}
```

## License

MIT

- [Compact Bitmask Schema for 100-Item Fandom Quizzes](https://fenglq02.github.io/zero-server-quiz-rooms/ao3-fandom-checklist-schema.html) — URL-fragment Base64 encoding, schema versioning, and privacy tradeoffs.
