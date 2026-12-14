play : https://k1rosan.github.io/RPG-Engine/?game=https://raw.githubusercontent.com/K1roSan/json_test/main/four_races_castle_story.json

# 🏰 External Story & Assets Sample (`json_test`)

**[English](#english) | [日本語](#japanese)**

---

<a id="english"></a>
# English

This repository is an external story JSON and custom asset pack for **Open JSON RPG Engine**. It demonstrates how to host your own story and sprites on GitHub and play them directly in the engine without modifying the engine repository.

### Play Directly
* **English:** [Play "Alliance of Four Races & Demon Castle" (EN)](https://k1rosan.github.io/RPG-Engine/?game=https://raw.githubusercontent.com/K1roSan/json_test/main/four_races_castle_story.json&lang=en)
* **Japanese:** [Play "四種族の同盟と悪魔城" (JA)](https://k1rosan.github.io/RPG-Engine/?game=https://raw.githubusercontent.com/K1roSan/json_test/main/four_races_castle_story.json&lang=ja)

### Repository Structure
```text
json_test/
├── four_races_castle_story.json   # Complete bilingual story JSON (15 maps)
└── sozai/
    ├── tile_town_ext.png          # 4×4 Extended Town tileset (192×192, transparent props)
    ├── tile_evel_castle.png       # Demon Castle tileset
    ├── body_* / armor_* / cloth_* # 4-race paperdoll bodies, outfits & weapons
    ├── portrait_*.png             # Bust portraits for NPCs, allies & boss
    ├── magic_*.gif                # Elemental magic animations (wind/earth/water/thunder)
    └── boss.png / boss_back.jpeg  # Boss battle sprite & background
```

### How to Fork & Customize
1. Fork this repository or create your own public GitHub repository.
2. Edit `four_races_castle_story.json` (or generate a new one using [AI_PROMPT_GUIDE.md](https://github.com/K1roSan/RPG-Engine/blob/main/AI_PROMPT_GUIDE.md)).
3. Convert any new AI-generated images using [converter.html](https://k1rosan.github.io/RPG-Engine/converter.html) and upload them to `sozai/`.
4. Launch your game by passing your raw JSON URL to `https://k1rosan.github.io/RPG-Engine/?game=<YOUR_RAW_JSON_URL>`.

---
---

<a id="japanese"></a>
# 日本語

このリポジトリは、**Open JSON RPG Engine** 用の外部ストーリーJSON ＆ カスタム素材リポジトリのサンプルです。エンジン本体を改造せず、自分のGitHubリポジトリにJSONと画像を置くだけでオリジナルRPGを公開できる構成になっています。

### すぐ遊ぶ（直接プレイURL）
* **日本語版:** [『四種族の同盟と悪魔城』を遊ぶ](https://k1rosan.github.io/RPG-Engine/?game=https://raw.githubusercontent.com/K1roSan/json_test/main/four_races_castle_story.json&lang=ja)
* **英語版:** [Play in English](https://k1rosan.github.io/RPG-Engine/?game=https://raw.githubusercontent.com/K1roSan/json_test/main/four_races_castle_story.json&lang=en)

### フォルダ構成
```text
json_test/
├── four_races_castle_story.json   # 日英完全対応サンプルストーリー（全15マップ）
└── sozai/
    ├── tile_town_ext.png          # 4×4 拡張街タイル（192×192・机/植え込み/ランタン透過）
    ├── tile_evel_castle.png       # 悪魔城タイル
    ├── body_* / armor_* / cloth_* # 4種族ペーパードール素体・服・武具
    ├── portrait_*.png             # 仲間・NPC・ボスの立ち絵
    ├── magic_*.gif                # 属性魔法アニメーション（風・土・水・雷）
    └── boss.png / boss_back.jpeg  # ボス戦闘スプライト＆背景
```

### 自分で改造・オリジナルRPGを作る手順
1. このリポジトリをForkするか、自分の公開リポジトリを作成します。
2. [AI_PROMPT_GUIDE.md](https://github.com/K1roSan/RPG-Engine/blob/main/AI_PROMPT_GUIDE.md) のプロンプトを使って新しいストーリーJSONや画像を作成します。
3. 画像は [converter.html](https://k1rosan.github.io/RPG-Engine/converter.html) で規格サイズ・透過PNGに変換し、`sozai/` へアップロードします。
4. `https://k1rosan.github.io/RPG-Engine/?game=<自分のRaw JSON URL>` を開けばプレイできます。