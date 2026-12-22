---
title: "Tools and Pipeline"
layout: single
---

## Studio Works

### AnyRig to Rigify
![AnyRig to Rigify demo](/assets/images/tools/tool_blenderanyrig.gif)
* **Problem:** Blender rigging constraints favor Y-oriented bones while many game engine subsystems expect X-oriented skeletons.
* **Solution:** Maps skinned bones to Rigify `DEF_` bones via intermediate constraint dummies inside the Rigify hierarchy, enabling a full control rig without altering export orientation.
* **Software & Language:** Blender 5.1, Python
* **Status:** *Penknife / The Goblin Workshop Ltd* · *In-house / Source unreleased*

---

### .glb Animation Extractor
![.glb Animation Extractor demo](/assets/images/tools/tool_godotanimextractor.gif)
* **Problem:** Extracting animations from `.glb` files in Godot requires digging through multi-click advanced import settings.
* **Solution:** Batch-exports animations across multiple `.glb` files, flags take-name conflicts upfront, and auto-loads results into an animation library—saving an estimated 2–5 minutes per animation.
* **Software & Language:** Godot 4.6+, GDScript
* **Status:** *FPS Title (TBA) / Shadow Tower Ltd* · *Release pending*

---

### Godot OpenVAT Shader Import
![AnyRig to Rigify demo](/assets/images/tools/tool_godotvat.gif)
* **Problem:** Vertex Animation Texture exports require manual input to recreate inside Godot.
* **Solution:** Create a new material class that reads from supplied .json and auto-populates coordinate data. GLP import script scans for VAT files and generates extracted mesh / unique material if found.
* **Software & Language:** Blender 5.1, Godot 4.6, GDScript, GLSL
* **Status:** *FPS Title (TBA) / Shadow Tower Ltd* · *In-house / Source unreleased*
 
---

### Inherited Scene Generator
![Inherited Scene Generator demo](/assets/images/tools/tool_godotinherited.gif)
* **Problem:** Manually creating inherited scenes (Godot's prefabs) for every asset is repetitive, slow, and prone to human error.
* **Solution:** Extends the right-click "Create Inherited Scene" workflow to apply prefixes/suffixes, optional material overrides, and target save paths—saving an estimated ~1 minute per asset across large libraries.
* **Software & Language:** Godot 4.6+, GDScript
* **Status:** *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5599)

---

### Asset Zoo Creator
![Asset Zoo Creator demo](/assets/images/tools/tool_godotzoo.gif)
* **Problem:** Comparing current in-engine visual states is difficult when pulling assets into a viewport one by one.
* **Solution:** Builds or updates labeled, evenly spaced `*_zoo.tscn` scenes from selected prefabs so artists can spin up comparison views on demand.
* **Software & Language:** Godot 4.6+, GDScript
* **Status:** *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5598)

---

<!--
Fill this in when I get something personal to show!
## Personal & Pipeline Tools
-->
