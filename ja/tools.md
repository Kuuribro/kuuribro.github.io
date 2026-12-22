---
title: "ツール・パイプライン"
layout: single
---

## 会社制作

### AnyRig to Rigify
![AnyRig to Rigify demo](/assets/images/tools/tool_blenderanyrig.gif)
* **課題:** Blenderのリグ用コンストレイントはY軸向きボーンを前提とする一方、多くのゲームエンジンはX軸向きスケルトンを想定しています。
* **解決策:** Rigifyの`DEF_`階層にコンストレイント付きダミーを挿入してスキニングボーンをマッピングし、向きの制約があるボーンでもコントロールリグをフルに使えるようにしました。
* **ソフト・言語:** Blender 5.1, Python
* **ステータス:** *Penknife / The Goblin Workshop Ltd* · *社内案件／ソース非公開*

---
<!-- 
### .glb Animation Extractor
![.glb Animation Extractor demo](/assets/images/tools/tool_godotanimextractor.gif)
* **課題:** Extracting animations from `.glb` files in Godot requires digging through advanced import settings one file at a time.
* **解決策:** Batch-exports animations across multiple `.glb` files, flags take-name conflicts upfront, and auto-loads results into an animation library, saving an estimated 2–5 minutes per animation.
* **ソフト・言語:** Godot 4.6+, GDScript
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · *Release pending*

---

### Godot OpenVAT Shader Import
![AnyRig to Rigify demo](/assets/images/tools/tool_godotvat.gif)
* **課題:** OpenVAT (Vertex Animation Texture) exports require manual input to recreate properly inside Godot.
* **解決策:** Create a new material class that reads from supplied .json and auto-populates coordinate data. GLP import script scans for VAT files and generates extracted mesh / unique material if found.
* **ソフト・言語:** Blender 5.1, Godot 4.6, GDScript, GLSL
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · *In-house / Source unreleased*
 
---

### Inherited Scene Generator
![Inherited Scene Generator demo](/assets/images/tools/tool_godotinherited.gif)
* **課題** Manually creating inherited scenes (Godot's prefabs) for every asset is repetitive, slow, and prone to human error.
* **解決策:** Extends the right-click "Create Inherited Scene" workflow to apply prefixes/suffixes, optional material overrides, and target save paths. Saves an estimated ~2 minutes per asset across large libraries.
* **ソフト・言語:** Godot 4.6+, GDScript
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5599)

---

### Asset Zoo Creator
![Asset Zoo Creator demo](/assets/images/tools/tool_godotzoo.gif)
* **課題:** Comparing current in-engine visual states is difficult when pulling assets into a viewport one by one.
* **解決策:** Builds or updates labeled, evenly spaced `*_zoo.tscn` scenes from selected prefabs so artists can spin up comparison views on demand.
* **ソフト・言語:** Godot 4.6+, GDScript
* **ステータス:** *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5598)

---
-->

<!--
Fill this in when I get something personal to show!
## Personal & Pipeline Tools
-->
