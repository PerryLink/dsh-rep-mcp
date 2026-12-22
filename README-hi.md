<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dsh-rep-mcp-hero-en-dark.webp">
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-rep-mcp/main/docs/assets/dsh-rep-mcp-hero-en-light.webp" width="100%" alt="dsh-rep-mcp: stdio MCP पर जाँचा गया एक सीलबंद REP v1 रिकॉर्ड — manifest सील दोबारा गणना करने पर ok, फ़ाइल हैश 6163d00e…, objectsDir के बिना 424-बाइट का स्नैपशॉट not_checked बताया गया, और दाईं ओर तीन claim निर्णय verified / insufficient / disproven सूचीबद्ध हैं">
</picture>

# dsh-rep-mcp

वर्तमान संस्करण `0.1.10`।

**किसी भी MCP क्लाइंट से सीलबंद REP रिकॉर्ड सत्यापित करें — harness के बिना।**

*`rep_verify` manifest सील और फ़ाइल का हैश दोबारा निकालता है, `rep_inspect` हर claim का निर्णय सूचीबद्ध करता है, और `rep_list` एक डायरेक्टरी स्कैन करता है: stdio पर newline-delimited JSON-RPC के ज़रिए तीन read-only टूल। कोई नेटवर्क नहीं, कोई write path नहीं, DSH runtime की ज़रूरत नहीं।*

अंतिम सत्यापन: DeepSeek Harness `dsh-v0.3.0-rc.4` (2026-12-18).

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
  <img src="https://raw.githubusercontent.com/PerryLink/dsh-rep-mcp/main/docs/assets/dsh-rep-mcp-flow-v5-light.svg" width="100%" alt="dsh-rep-mcp संरचना: newline-delimited JSON-RPC अनुरोध stdio से आता है, tools/call उसे उसी verifyRecordFile तक भेजता है जो dsh-rep-verify CLI इस्तेमाल करती है, जो manifest सील, फ़ाइल और object हैश तथा anchor उद्धरण दोबारा गणना करके ok और issues[] लौटाता है; rep_inspect और rep_list भी read-only हैं">
</picture>

*संरचना: ट्रांसपोर्ट → सत्यापन → रिपोर्ट; `ok` और `issues[]` परिणाम हैं, और जब तक `objectsDir` न दिया जाए स्नैपशॉट बाइट्स `not_checked` रहते हैं। आरेख में केवल असली टूल और फ़ील्ड नाम हैं, इसलिए एक ही चित्र पाँचों भाषाओं के लिए काम करता है।*

## इसे चलाएँ

```sh
# किसी checkout से
node lib/bin.js

# या npm से (2026-12-14 तक npm latest `0.1.0`, स्थानीय `0.1.10` से पीछे; GitHub Release `v0.1.10` प्रकाशित)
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

![dsh-rep-mcp स्व-जाँच: साफ़ build के बाद vitest द्वारा रिपॉज़िटरी में मौजूद सीलबंद fixture की सील और stdio loop का सत्यापन, फिर पैकेज जाँच द्वारा तीन read-only टूल की पुष्टि](https://raw.githubusercontent.com/PerryLink/dsh-rep-mcp/main/docs/assets/dsh-rep-mcp-demo.gif)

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

## संगतता

- DeepSeek Harness: `dsh-v0.3.0-rc.4` (2026-12-18 को सत्यापित)
- Node और रनटाइम आवश्यकताएँ: `package.json#engines` देखें


## परिवार और आभार

<details>
<summary>सभी प्लगइन खोलें</summary>

| प्लगइन | स्थिति |
|---|---|
| **[dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check)** |  |
| **[dsh-archive-check](https://github.com/PerryLink/dsh-archive-check)** |  |
| **[dsh-auto-review](https://github.com/PerryLink/dsh-auto-review)** |  |
| **[dsh-autotier](https://github.com/PerryLink/dsh-autotier)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-background-agents](https://github.com/PerryLink/dsh-background-agents)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |
| **[dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck)** |  |
| **[dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check)** |  |
| **[dsh-budget](https://github.com/PerryLink/dsh-budget)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-check-pack](https://github.com/PerryLink/dsh-check-pack)** |  |
| **[dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind)** |  |
| **[dsh-claude-move](https://github.com/PerryLink/dsh-claude-move)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-click](https://github.com/PerryLink/dsh-click)** |  |
| **[dsh-clinic](https://github.com/PerryLink/dsh-clinic)** |  |
| **[dsh-codemod](https://github.com/PerryLink/dsh-codemod)** |  |
| **[dsh-community-bench](https://github.com/PerryLink/dsh-community-bench)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-composer-history](https://github.com/PerryLink/dsh-composer-history)** |  |
| **[dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance)** |  |
| **[dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check)** |  |
| **[dsh-data-quality](https://github.com/PerryLink/dsh-data-quality)** | 🧊 फ़्रोज़न — रेपो README देखें |
| **[dsh-defend](https://github.com/PerryLink/dsh-defend)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger)** |  |
| **[dsh-dida](https://github.com/PerryLink/dsh-dida)** |  |
| **[dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck)** |  |
| **[dsh-draw](https://github.com/PerryLink/dsh-draw)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-drill-script-check](https://github.com/PerryLink/dsh-drill-script-check)** |  |
| **[dsh-eia-guide-check](https://github.com/PerryLink/dsh-eia-guide-check)** |  |
| **[dsh-emergency-plan](https://github.com/PerryLink/dsh-emergency-plan)** |  |
| **[dsh-essay-rubric-check](https://github.com/PerryLink/dsh-essay-rubric-check)** |  |
| **[dsh-evidence-check](https://github.com/PerryLink/dsh-evidence-check)** |  |
| **[dsh-export-ctl-check](https://github.com/PerryLink/dsh-export-ctl-check)** |  |
| **[dsh-fast](https://github.com/PerryLink/dsh-fast)** |  |
| **[dsh-fmea-table-check](https://github.com/PerryLink/dsh-fmea-table-check)** |  |
| **[dsh-forecast-penalty](https://github.com/PerryLink/dsh-forecast-penalty)** |  |
| **[dsh-fund-research](https://github.com/PerryLink/dsh-fund-research)** |  |
| **[dsh-github-bot](https://github.com/PerryLink/dsh-github-bot)** |  |
| **[dsh-gongwen-flow-check](https://github.com/PerryLink/dsh-gongwen-flow-check)** |  |
| **[dsh-gongwen-word-check](https://github.com/PerryLink/dsh-gongwen-word-check)** |  |
| **[dsh-guard-plan-qc](https://github.com/PerryLink/dsh-guard-plan-qc)** |  |
| **[dsh-hazchem-check](https://github.com/PerryLink/dsh-hazchem-check)** |  |
| **[dsh-hazplan-check](https://github.com/PerryLink/dsh-hazplan-check)** |  |
| **[dsh-hidden-risk-map](https://github.com/PerryLink/dsh-hidden-risk-map)** |  |
| **[dsh-hs-classify](https://github.com/PerryLink/dsh-hs-classify)** |  |
| **[dsh-icd-rule-check](https://github.com/PerryLink/dsh-icd-rule-check)** |  |
| **[dsh-industry-research](https://github.com/PerryLink/dsh-industry-research)** |  |
| **[dsh-lawcite-adapter](https://github.com/PerryLink/dsh-lawcite-adapter)** |  |
| **[dsh-laya](https://github.com/PerryLink/dsh-laya)** |  |
| **[dsh-lc-doc-check](https://github.com/PerryLink/dsh-lc-doc-check)** |  |
| **[dsh-learning-gap-check](https://github.com/PerryLink/dsh-learning-gap-check)** |  |
| **[dsh-library](https://github.com/PerryLink/dsh-library)** |  |
| **[dsh-local-ai](https://github.com/PerryLink/dsh-local-ai)** |  |
| **[dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions)** |  |
| **[dsh-mask](https://github.com/PerryLink/dsh-mask)** |  |
| **[dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel)** |  |
| **[dsh-medrec-qc](https://github.com/PerryLink/dsh-medrec-qc)** |  |
| **[dsh-memento](https://github.com/PerryLink/dsh-memento)** | 🧊 फ़्रोज़न — रेपो README देखें |
| **[dsh-nsfc-form-check](https://github.com/PerryLink/dsh-nsfc-form-check)** |  |
| **[dsh-nurse-record-check](https://github.com/PerryLink/dsh-nurse-record-check)** |  |
| **[dsh-observe](https://github.com/PerryLink/dsh-observe)** |  |
| **[dsh-origin-rvc-check](https://github.com/PerryLink/dsh-origin-rvc-check)** |  |
| **[dsh-ota-review-check](https://github.com/PerryLink/dsh-ota-review-check)** |  |
| **[dsh-output-styles](https://github.com/PerryLink/dsh-output-styles)** |  |
| **[dsh-paper-doc-adapter](https://github.com/PerryLink/dsh-paper-doc-adapter)** |  |
| **[dsh-param-repair](https://github.com/PerryLink/dsh-param-repair)** |  |
| **[dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules)** |  |
| **[dsh-permit-report-check](https://github.com/PerryLink/dsh-permit-report-check)** |  |
| **[dsh-phocinae](https://github.com/PerryLink/dsh-phocinae)** |  |
| **[dsh-phone-inbox](https://github.com/PerryLink/dsh-phone-inbox)** |  |
| **[dsh-pipeline-check](https://github.com/PerryLink/dsh-pipeline-check)** |  |
| **[dsh-pleading-draft](https://github.com/PerryLink/dsh-pleading-draft)** |  |
| **[dsh-policy-brief-draft](https://github.com/PerryLink/dsh-policy-brief-draft)** |  |
| **[dsh-power-loss-split](https://github.com/PerryLink/dsh-power-loss-split)** |  |
| **[dsh-power-ticket-check](https://github.com/PerryLink/dsh-power-ticket-check)** |  |
| **[dsh-ppap-check](https://github.com/PerryLink/dsh-ppap-check)** |  |
| **[dsh-primer](https://github.com/PerryLink/dsh-primer)** |  |
| **[dsh-protest-deadline](https://github.com/PerryLink/dsh-protest-deadline)** |  |
| **[dsh-railway-window](https://github.com/PerryLink/dsh-railway-window)** |  |
| **[dsh-reach](https://github.com/PerryLink/dsh-reach)** | 🧊 फ़्रोज़न — रिपॉज़िटरी README देखें |
| **[dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc)** |  |
| **[dsh-research-report](https://github.com/PerryLink/dsh-research-report)** |  |
| **[dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check)** |  |
| **[dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check)** |  |
| **[dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check)** |  |
| **[dsh-scaffold](https://github.com/PerryLink/dsh-scaffold)** |  |
| **[dsh-score](https://github.com/PerryLink/dsh-score)** | 🧊 फ़्रोज़न — रेपो README देखें |
| **[dsh-security-pack](https://github.com/PerryLink/dsh-security-pack)** |  |
| **[dsh-session-pin](https://github.com/PerryLink/dsh-session-pin)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |
| **[dsh-session-sync](https://github.com/PerryLink/dsh-session-sync)** |  |
| **[dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check)** |  |
| **[dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check)** |  |
| **[dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check)** |  |
| **[dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check)** |  |
| **[dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter)** |  |
| **[dsh-talk](https://github.com/PerryLink/dsh-talk)** |  |
| **[dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms)** | 🚫 सेवानिवृत्त — रिपॉज़िटरी README देखें |
| **[dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract)** |  |
| **[dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix)** |  |
| **[dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)** |  |
| **[dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc)** |  |

</details>
