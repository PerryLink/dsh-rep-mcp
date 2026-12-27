# dsh-rep-mcp

[English](README-en.md) | [简体中文](README-zh.md) | हिन्दी

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE) [![Node](https://img.shields.io/badge/node-%5E22.19%20%7C%7C%20%3E%3D24.9-brightgreen.svg)](package.json)

<!-- automd:compat -->
Verified on DeepSeek Harness `dsh-v0.4.0-rc.1` · Node `>=24.9.0 <25 || >=26.13.1` · Standalone stdio MCP server · Read-only
<!-- /automd:compat -->

<!-- automd:npm-downloads -->
> npm कुल डाउनलोड: **702** (2026-11-10 से 2026-12-21, [आधिकारिक API](https://api.npmjs.org/downloads/point/2026-11-10:2026-12-21/dsh-rep-mcp); npm आधिकारिक गणना, CI/मिरर/बॉट सहित)
<!-- /automd:npm-downloads -->

## अवलोकन

`dsh-rep-mcp` REP v1 शोध साक्ष्य रिकॉर्ड के लिए एक स्टैंडअलोन, केवल-पठन Model Context Protocol (MCP) सर्वर है। यह `stdio` पर न्यूलाइन-डीलिमिटेड JSON-RPC के माध्यम से `rep_verify`, `rep_inspect`, और `rep_list` उपलब्ध कराता है, जिससे कोई भी MCP-संगत क्लाइंट या DeepSeek Harness MCP पैनल बिना DSH रनटाइम के सीलबंद रिकॉर्ड का ऑडिट कर सकता है।

## त्वरित शुरुआत

सीधे `npx` के माध्यम से चलाएँ या अपने MCP क्लाइंट कॉन्फ़िगरेशन में पंजीकृत करें:

```json
{
  "mcpServers": {
    "dsh-rep": {
      "command": "npx",
      "args": ["-y", "dsh-rep-mcp"]
    }
  }
}
```

कनेक्ट होने के बाद, `.research-rep/records` निर्देशिका पर `rep_list`, किसी `.rep.json` फ़ाइल पर `rep_inspect`, और उसकी मैनिफ़ेस्ट सील व हैश की पुनर्गणना के लिए `rep_verify` कॉल करें।

## मुख्य क्षमताएँ

- **क्रिप्टोग्राफ़िक सील और हैश सत्यापन (`rep_verify`)**: `dsh-rep-verify` के समान `verifyRecordFile` इंजन का उपयोग करके मैनिफ़ेस्ट सील और फ़ाइल SHA-256 हैश की पुनर्गणना करता है, `objectsDir` दिए जाने पर स्नैपशॉट ऑब्जेक्ट जाँचता है, और एंकर उद्धरण सत्यापित करता है।
- **दावा और साक्ष्य निरीक्षण (`rep_inspect`)**: रिकॉर्ड ID, साक्ष्य/दावा संख्या, मैनिफ़ेस्ट सारांश और प्रत्येक दावे का निर्णय (`verified`, `insufficient`, `disproven`, `contradicted`) लौटाता है।
- **निर्देशिका खोज (`rep_list`)**: ID और सारांश संख्या के साथ `*.rep.json` रिकॉर्ड (200 प्रविष्टियों तक सीमित) के लिए लक्षित निर्देशिका (डिफ़ॉल्ट `.`) स्कैन करता है।

## यह कैसे काम करता है

![dsh-rep-mcp workflow diagram](docs/assets/dsh-rep-mcp-flow-v5-light.svg)

`stdio` पर न्यूलाइन-डीलिमिटेड JSON-RPC अनुरोध आता है; `tools/call` इसे `dsh-research-core` के `verifyRecordFile` को भेजता है, और `rep_verify` के लिए `{ ok, issues[] }` या `rep_inspect` व `rep_list` के लिए संरचित मेटाडेटा लौटाता है। जब तक `objectsDir` पास नहीं किया जाता, स्नैपशॉट बाइट्स को `not_checked` चिह्नित किया जाता है।

## कमांड, टूल और UI

- `dsh-rep-mcp` (CLI बाइनरी) — stdio MCP सर्वर (`./lib/bin.js`) शुरू करता है।
- `rep_verify` — मैनिफ़ेस्ट सील, फ़ाइल हैश, एंकर उद्धरण और वैकल्पिक `objectsDir` स्नैपशॉट सत्यापित करता है।
- `rep_inspect` — रिकॉर्ड मेटाडेटा का सारांश देता है और सभी दावा निर्णय सूचीबद्ध करता है।
- `rep_list` — किसी निर्देशिका में अधिकतम 200 `*.rep.json` फ़ाइलें सूचीबद्ध करता है।

## कॉन्फ़िगरेशन

`dsh-rep-mcp` को किसी कॉन्फ़िगरेशन फ़ाइल की आवश्यकता नहीं है और यह प्रति कॉल टूल तर्क (`path`, `objectsDir`, `dir`) लेता है। पूर्ण टूल स्कीमा और MCP क्लाइंट सेटअप के लिए [docs/configuration.md](docs/configuration.md) देखें।

## सुरक्षा सीमाएँ, अनुमतियाँ और ज्ञात सीमाएँ

- **सख्ती से केवल-पठन**: शून्य लेखन पथ, शून्य नेटवर्क एक्सेस और शून्य टेलीमेट्री।
- **स्नैपशॉट सत्यापन दायरा**: स्नैपशॉट पेलोड हैश केवल तभी सत्यापित किए जाते हैं जब `objectsDir` स्पष्ट रूप से प्रदान किया गया हो; अन्यथा उन्हें `not_checked` के रूप में रिपोर्ट किया जाता है।
- **सूची सीमा**: `rep_list` प्रति कॉल परिणामों को 200 `*.rep.json` फ़ाइलों तक सीमित करता है।

## संगतता

- **Node.js**: `>=24.9.0 <25 || >=26.13.1` (केवल ESM)।
- **MCP क्लाइंट**: `stdio` पर न्यूलाइन-डीलिमिटेड JSON-RPC का समर्थन करने वाला कोई भी क्लाइंट, जिसमें `dsh-mcp-panel` के माध्यम से DeepSeek Harness (`>=0.4.0-rc.1 <0.5.0-0`) शामिल है।
- **रनटाइम निर्भरता**: `dsh-research-core`।

## एक्सटेंशन और उन्नत उपयोग

- `dsh-research-pack` या `dsh-research-report` द्वारा उत्पादित `.rep.json` आर्टिफैक्ट्स को स्वतंत्र रूप से सत्यापित करने के लिए CI पाइपलाइनों या बाहरी IDE में उपयोग करें।
- अन्य स्थानीय MCP सर्वरों के साथ REP सत्यापन उपलब्ध कराने के लिए DeepSeek Harness के भीतर `dsh-mcp-panel` के साथ जोड़ें।

## अक्सर पूछे जाने वाले प्रश्न

- **क्या `dsh-rep-mcp` के लिए DeepSeek Harness इंस्टॉल होना आवश्यक है?** नहीं। यह एक स्टैंडअलोन Node.js stdio MCP सर्वर है जो केवल `dsh-research-core` पर निर्भर करता है।
- **`rep_verify` किसी स्नैपशॉट के लिए `not_checked` क्यों रिपोर्ट करता है?** क्योंकि `objectsDir` छोड़ दिया गया था; कच्चे स्नैपशॉट बाइट्स को सत्यापित करने के लिए REP `objects/` निर्देशिका का पथ पास करें।

## इकोसिस्टम और अंतरसंचालनीयता

PerryLink DeepSeek Harness प्लगइन परिवार का हिस्सा। [docs/family.md](docs/family.md) में पूरा कैटलॉग ब्राउज़ करें।

## विकास और लाइसेंस

```sh
pnpm run check
```

[Apache-2.0](LICENSE) के तहत लाइसेंस प्राप्त। सुरक्षा नीति [SECURITY.md](SECURITY.md) में है।

<!-- automd:footer -->
© PerryLink contributors · Apache-2.0
<!-- /automd:footer -->
