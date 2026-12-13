<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-hero-en-dark.webp">
  <img src="docs/assets/dsh-rep-mcp-hero-en-light.webp" width="100%" alt="dsh-rep-mcp: stdio MCP पर जाँचा गया एक सीलबंद REP v1 रिकॉर्ड — manifest सील दोबारा गणना करने पर ok, फ़ाइल हैश 6163d00e…, objectsDir के बिना 424-बाइट का स्नैपशॉट not_checked बताया गया, और दाईं ओर तीन claim निर्णय verified / insufficient / disproven सूचीबद्ध हैं">
</picture>

# dsh-rep-mcp

**किसी भी MCP क्लाइंट से सीलबंद REP रिकॉर्ड सत्यापित करें — harness के बिना।**

*`rep_verify` manifest सील और फ़ाइल का हैश दोबारा निकालता है, `rep_inspect` हर claim का निर्णय सूचीबद्ध करता है, और `rep_list` एक डायरेक्टरी स्कैन करता है: stdio पर newline-delimited JSON-RPC के ज़रिए तीन read-only टूल। कोई नेटवर्क नहीं, कोई write path नहीं, DSH runtime की ज़रूरत नहीं।*

अंतिम सत्यापन: DeepSeek Harness `dsh-v0.3.0-rc.1` (2026-12-12).

[English](README.md) · [简体中文](README-zh.md) · [Español](README-es.md) · [Português](README-pt.md) · [हिन्दी](README-hi.md)

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)]()

</div>

---

## टूल

| टूल | इनपुट | आउटपुट |
|---|---|---|
| `rep_verify` | `path`, वैकल्पिक `objectsDir` | manifest सील, फ़ाइल हैश, स्नैपशॉट जाँच, anchor quote जाँच, समस्याएँ |
| `rep_inspect` | `path` | रिकॉर्ड id, गणनाएँ, manifest सारांश, हर claim का निर्णय |
| `rep_list` | `dir` (डिफ़ॉल्ट `.`) | `*.rep.json` फ़ाइलें (सीमा 200) id/गणनाओं के साथ |

तीनों read-only हैं। कोई नेटवर्क पहुँच नहीं और कोई write path नहीं।

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-flow-v5-dark.svg">
  <img src="docs/assets/dsh-rep-mcp-flow-v5-light.svg" width="100%" alt="dsh-rep-mcp संरचना: newline-delimited JSON-RPC अनुरोध stdio से आता है, tools/call उसे उसी verifyRecordFile तक भेजता है जो dsh-rep-verify CLI इस्तेमाल करती है, जो manifest सील, फ़ाइल और object हैश तथा anchor उद्धरण दोबारा गणना करके ok और issues[] लौटाता है; rep_inspect और rep_list भी read-only हैं">
</picture>

*संरचना: ट्रांसपोर्ट → सत्यापन → रिपोर्ट; `ok` और `issues[]` परिणाम हैं, और जब तक `objectsDir` न दिया जाए स्नैपशॉट बाइट्स `not_checked` रहते हैं। आरेख में केवल असली टूल और फ़ील्ड नाम हैं, इसलिए एक ही चित्र पाँचों भाषाओं के लिए काम करता है।*

## इसे चलाएँ

```sh
# किसी checkout से
node lib/bin.js

# या npm से (प्रकाशन के बाद)
npx -y dsh-rep-mcp
```

ट्रांसपोर्ट stdio पर MCP है: हर पंक्ति में एक JSON-RPC संदेश।

## DSH से उपयोग करें

DSH का MCP पैनल किसी भी stdio सर्वर को स्वीकार करता है। जोड़ें:

```json
{
  "mcpServers": {
    "rep": {
      "command": "npx",
      "args": ["-y", "dsh-rep-mcp"]
    }
  }
}
```

फिर एजेंट से कहें कि वह अभी बनाई गई रिपोर्ट पर `rep_verify` चलाए। वही सर्वर किसी भी अन्य MCP क्लाइंट (एडिटर, डेस्कटॉप ऐप, CI wrapper) में काम करता है।

## उदाहरण

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"rep_verify","arguments":{"path":"report.rep.json","objectsDir":".research-rep/objects"}}}
```

`objectsDir` के बिना भी `rep_verify` manifest सील और anchor उद्धरण जाँचता है; स्नैपशॉट बाइट्स "जाँचे नहीं गए" के रूप में बताए जाते हैं।

## यह क्या नहीं करता

- **कोई लेखन, सीलिंग या मरम्मत नहीं।** यह सत्यापित करता है और रिपोर्ट करता है।
- **कोई नेटवर्क नहीं।** न Crossref, न Zotero, न टेलीमेट्री।
- **कोई semantic जाँच नहीं।** claim का समर्थन `dsh-claim-check` का काम है; यह सर्वर बताता है कि रिकॉर्ड में क्या लिखा है।
- **कोई DSH plugin पंक्ति नहीं।** यह मानक MCP सर्वर है; DSH इसे MCP पैनल से उपभोग करता है।

## विकास

![dsh-rep-mcp स्व-जाँच: साफ़ build के बाद vitest द्वारा रिपॉज़िटरी में मौजूद सीलबंद fixture की सील और stdio loop का सत्यापन, फिर पैकेज जाँच द्वारा तीन read-only टूल की पुष्टि](docs/assets/dsh-rep-mcp-demo.gif)

*इलस्ट्रेटिव मॉकअप — वास्तविक कमांड आउटपुट से रेंडर किए गए फ़्रेम; यह स्क्रीनशॉट नहीं है।*

*एनिमेटेड: `pnpm install --ignore-scripts && pnpm run build` के बाद रिपॉज़िटरी के अपने gate — `pnpm test --reporter=verbose` और `pnpm run verify:package` (2026-11-21 को दोबारा चलाया गया)। सील परीक्षण `test/fixtures/valid-sealed.rep.json` को उसी handler से गुज़ारता है जो MCP सर्वर उजागर करता है।*

```sh
pnpm install
pnpm run check:lockfile
pnpm run typecheck
pnpm test
pnpm run build
pnpm run verify:package
```

lockfile ठीक वैसे ही commit किया जाता है जैसे `pnpm install --lockfile-only` उसे लिखता है (दो दस्तावेज़: पहले pnpm का अपना package-manager दस्तावेज़, फिर प्रोजेक्ट का दस्तावेज़), इसलिए स्थानीय install उसे नहीं बदलता। जब lockfile `package.json` से हट जाए या वह रूप खो दे, तो `pnpm run check:lockfile` विफल हो जाता है।

टेस्ट handler को सीधे चलाते हैं और newline-delimited stdio loop को भी जाँचते हैं; fixture `dsh-research-core` का एक सीलबंद REP रिकॉर्ड है।

## लाइसेंस

Apache-2.0। देखें [LICENSE](LICENSE)。
