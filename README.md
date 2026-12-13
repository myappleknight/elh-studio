# ELH Studio｜台灣免綁月費・按秒計價 AI 影視與音樂 MV 創作算力平台
**Pay-Per-Second AI Video & Beat-Synced Music Video Storyboard Studio (MiniMax H3, Seedance 2.5, Kling 2.6, Wan 3.0, Veo 3) — Official Taiwan VAT Tax Invoice Supported**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/myappleknight/elh-studio/blob/main/examples/colab_mv_calculator.ipynb)
[![Live Studio](https://img.shields.io/badge/ELH_Studio-Live_Web_App-d9b478?style=flat-square)](https://api.easylifehub.net/studio/)
[![OpenAPI 3.1](https://img.shields.io/badge/OpenAPI-3.1.0-6ba539?style=flat-square)](https://api.easylifehub.net/studio/openapi.json)
[![Remote MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-4b8bbe?style=flat-square)](https://api.easylifehub.net/studio/mcp)

---

## 為什麼做 ELH Studio？（Why ELH Studio?）

許多創作者、音樂人（例如 Suno 原創音樂作者）與台灣公司行銷團隊在使用國外 AI 影片平台時，常遇到三大痛點：
1. **強迫綁定高額月費**：每月動輒美金 \$30～\$99，沒用完月底直接歸零。
2. **無法開立台灣統編發票報帳**：海外刷卡單據難以直接作為台灣中小企業進項稅額或國內報帳憑證。
3. **複雜代幣換算與角色不連戲**：幾百點 Credits 算不出每秒到底幾塊錢台幣；做 MV 或連續短劇時角色換件衣服臉就變別人。

**ELH Studio（由天野手創工作室・統一編號 41252628 營運）** 採用最誠實直球的 **「免綁月費・用幾秒算幾秒（台幣透明計價）」**，並正式支援開立台灣發票與三聯式統編發票：

- 🚀 **線上立即使用（免費拆 MV 分鏡與劇本試算）**：https://api.easylifehub.net/studio/
- 📓 **Google Colab 離線零費用每秒成本＆MV 分鏡試算表**：[點此在 Colab 直接開啟執行](https://colab.research.google.com/github/myappleknight/elh-studio/blob/main/examples/colab_mv_calculator.ipynb)

---

## 即時支援模型與每秒台幣參考單價（TWD Per-Second Rates, Excl. 5% VAT）

| 模型家族 (Model Family) | 480P 草稿 (TWD/sec) | 720P 高清主力 (TWD/sec) | 1080P / 2K 旗艦 (TWD/sec) | 核心強項 (Best For) |
|---|---:|---:|---:|---|
| **MiniMax H3（海螺 03）** | **NT\$ 1.14 / 秒** | **NT\$ 1.83 / 秒** | NT\$ 5.94 / 秒 (2K) | 新一代導演級運鏡・微表情演技與主體鎖臉 |
| **Seedance 2.5** | NT\$ 1.41 / 秒 | **NT\$ 1.93 / 秒** | NT\$ 2.89 / 秒 | 音畫對嘴・多角色參考與戲曲唱腔連戲主力 |
| **海螺 Hailuo 02** | — | NT\$ 2.06 / 秒 | NT\$ 3.60 / 秒 | 經典細膩人物特寫與情緒張力 |
| **可靈 Kling 2.6** | — | NT\$ 2.25 / 秒 | NT\$ 3.99 / 秒 | 大幅度三維運鏡・首尾關鍵幀轉場與武打動態 |
| **萬相 Wan 3.0** | NT\$ 1.35 / 秒 | NT\$ 2.70 / 秒 | — | 高性價比批次短影音草稿 |
| **Google Veo 3** | — | NT\$ 6.86 / 秒 | NT\$ 11.43 / 秒 | 好萊塢級物理光影與原生立體環境音場 |

*(即時動態報價請以線上 API `GET https://api.easylifehub.net/studio/api/public/pricing` 回傳為準)*

---

## 三大創作起點（3 Creation Entry Points）

1. **🎵 上傳 1 首歌製作 MV**：上傳 MP3/WAV 音檔並貼上歌詞，系統依 BPM 節拍自動對拍拆解為逐鏡時間軸與總秒數預算表，一鍵鋪入畫布。
2. **📜 從劇本開始**：支援影片主題（Series）與集數管理（Episodes），同一名演員可建立多種劇中狀態（如：常服、落難扮乞丐、大婚禮服、夜行衣）與專屬固定聲線，跨集自動連戲。
3. **🎬 從無限畫布開始**：自由連接首尾關鍵幀（First/Last Keyframes）與多模態 `@素材` 引用，先用本機樣片或低價檔排戲，滿意再鎖定高清出片。

---

## 開發者與 AI 代理人串接（Remote MCP & OpenAPI）

本服務提供 **零邊際成本公開查詢 API** 與 **Model Context Protocol (Streamable HTTP) 遠端伺服器**，供 Claude Desktop、Cursor、Codex 與各類 AI 代理人免費查詢即時每秒台幣報價與自動拆解音樂 MV 分鏡：

- **Remote MCP URL**: `https://api.easylifehub.net/studio/mcp`
- **MCP Registry Name**: `io.github.myappleknight/elh-studio`
- **OpenAPI 3.1 Spec**: `https://api.easylifehub.net/studio/openapi.json`

### Claude / Cursor MCP 設定範例
```json
{
  "mcpServers": {
    "elh-studio": {
      "url": "https://api.easylifehub.net/studio/mcp"
    }
  }
}
```

### 內建公開 MCP 工具（Tools）
- `quote_ai_video_twd`：輸入模型（如 `minimax-h3`、`seedance-2.5`）、解析度與秒數，回傳未稅／含 5% 台灣發票總額。
- `plan_music_video_storyboard`：輸入歌曲總秒數、BPM 與歌詞，免費自動拆出對拍 MV 逐鏡分鏡表與台幣預算。

---

## 聯絡與支援（Contact）
- **營運單位**：天野手創工作室（Amano Hands Studio / EasyLifeHub 生活神器研究所，統一編號 `41252628`）
- **官方主站**：https://easylifehub.net
- **客服與企業報帳聯絡信箱**：support@easylifehub.net
