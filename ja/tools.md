---
title: "ツール・パイプライン"
layout: single
---

DCCからエンジンへの反復的な受け渡し作業をなくし、セットアップのミスを早期に検知するためのエディタプラグイン・インポーター・パイプラインツール群です。

## 会社制作

### AnyRig to Rigify
![AnyRig to Rigify demo](/assets/images/tools/tool_blenderanyrig.gif)
* **課題:** Blenderのリグ用コンストレイントはY軸向きボーンを前提とする一方、多くのゲームエンジンはX軸向きスケルトンを想定しています。
* **解決策:** Rigifyの`DEF_`階層にコンストレイント付きダミーを挿入してスキニングボーンをマッピングし、向きの制約があるボーンでもコントロールリグをフルに使えるようにしました。
* **ソフト・言語:** Blender 5.1, Python
* **ステータス:** *Penknife / The Goblin Workshop Ltd* · *社内ツール*

---

### .glb Animation Extractor
![.glb Animation Extractor demo](/assets/images/tools/tool_godotanimextractor.gif)
* **課題:** Godotで`.glb`からアニメーションを抽出するには、インポートの詳細設定をファイルごとに確認する必要があります。
* **解決策:** 複数`.glb`のアニメーションを一括エクスポートし、テイク名の重複を事前に検出。結果をアニメーションライブラリに自動登録し、1アニメーションあたり推定2〜5分を削減します。
* **ソフト・言語:** Godot 4.6+, GDScript
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · *社内ツール*

---

### Godot OpenVAT Shader Import
![Godot OpenVAT Shader Import demo](/assets/images/tools/tool_godotvat.gif)
* **課題:** OpenVAT (Vertex Animation Texture) のエクスポートは、Godot内で正しく再現するために手動入力が必要です。
* **解決策:** `.json`を読み込んで座標データを自動入力するマテリアルクラスを新規作成します。`.glb`インポートスクリプトがVATファイルを検出し、該当時は抽出メッシュと専用マテリアルを生成します。
* **ソフト・言語:** Blender 5.1, Godot 4.6, GDScript, GLSL
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · *社内ツール*
 
---

### Inherited Scene Generator
![Inherited Scene Generator demo](/assets/images/tools/tool_godotinherited.gif)
* **課題** アセットごとに`継承シーン`（Godotのプレハブ）を手動作成するのは反復作業で、時間がかかり、ミスも起きやすいです。
* **解決策:** 右クリックの「継承シーンを作成」を拡張し、プレフィックス／サフィックス、任意のマテリアル上書き、保存先パスを指定可能です。大規模ライブラリでも1アセットあたり推定約2分を削減します。
* **ソフト・言語:** Godot 4.6+, GDScript
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5599)

---

### Asset Zoo Creator
![Asset Zoo Creator demo](/assets/images/tools/tool_godotzoo.gif)
* **課題:** エンジン内での現在の見た目を比較しにくいです。
* **解決策:** 選択したプレハブから、ラベル付き・等間隔の`*_zoo.tscn`シーンを生成／更新し、必要なときに比較ビューをすぐ用意できるようにします。
* **ソフト・言語:** Godot 4.6+, GDScript
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5598)

---

<!--
Fill this in when I get something personal to show!
## Personal & Pipeline Tools
-->
