---
title: "Tools and Pipeline"
---

<!--
Personal Notes:
Experienced Technical Artists structure tools pages around problem-to-outcome scanning rather than documentation. Recruiters and lead TAs spend 15–30 seconds on a tools page—they want to see what bottleneck existed, what the tool did, and visual proof in motion, not installation steps or API flags.
How TAs Showcase Tools Effectively

    Lead with a short GIF or muted looping video (5–15 seconds): Nothing sells a pipeline tool faster than watching 40 files get batch-processed in 2 seconds or seeing a mismatched skeleton snap cleanly onto a control rig.

    Use a 3-line "Problem → Solution → Stack" structure: Keep text scannable.

        Problem: One sentence on the manual pain point or human error risk.

        Solution: One sentence on how the tool automates or safeguards it.

        Tech / Status: Engine/DCC, language, and a link (GitHub/ArtStation) or "In-house / Source unreleased" tag.

    Group by context, not file size: Even small scripts belong under Production / Studio Tools or R&D / Personal Tools depending on where they were built. Grouping your 4 tools cleanly shows production mindset—solving real artist friction rather than writing code for code's sake.

    Skip manuals and code walls: If someone wants to read your code, they click the GitHub link. Keep the portfolio page focused on artist UX and workflow impact.

TOOLS TO INCLUDE:

Godot Animation Extractor + Library Sync
Godot Inherited Scenes generator
Godot Asset Zoo creator
Blender AnyRigToRigify

    
-->

## Studio Works

### Inherited Scene Generator
![Inherited Scene Generator demo](/assets/images/tools/tool_blenderinherited.gif)
* **Problem:** Manually creating inherited scenes (Godot's prefabs) for every asset is repetitive, slow, and prone to human error.
* **Solution:** Extends the right-click "Create Inherited Scene" workflow to apply prefixes/suffixes, optional material overrides, and target save paths—saving an estimated ~1 minute per asset across large libraries.
* **Stack & Status:** Godot 4.6+, GDScript · *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5599)

---

### Asset Zoo Creator
![Asset Zoo Creator demo](/assets/images/tools/tool_godotzoo.gif)
* **Problem:** Comparing current in-engine visual states is difficult when pulling assets into a viewport one by one.
* **Solution:** Builds or updates labeled, evenly spaced `*_zoo.tscn` scenes from selected prefabs so artists can spin up comparison views on demand.
* **Stack & Status:** Godot 4.6+, GDScript · *FPS Title (TBA) / Shadow Tower Ltd* · [Godot Asset Library](https://godotengine.org/asset-library/asset/5598)

---

### .glb Animation Extractor
![.glb Animation Extractor demo](/assets/images/tools/tool_godotanimextractor.gif)
* **Problem:** Extracting animations from `.glb` files in Godot requires digging through multi-click advanced import settings.
* **Solution:** Batch-exports animations across multiple `.glb` files, flags take-name conflicts upfront, and auto-loads results into an animation library—saving an estimated 2–5 minutes per animation.
* **Stack & Status:** Godot 4.6+, GDScript · *FPS Title (TBA) / Shadow Tower Ltd* · *Release pending*

---

### AnyRig to Rigify
![AnyRig to Rigify demo](/assets/images/tools/tool_blenderanyrig.gif)
* **Problem:** Blender rigging constraints favor Y-oriented bones while many game engine subsystems expect X-oriented skeletons.
* **Solution:** Maps skinned bones to Rigify `DEF_` bones via intermediate constraint dummies inside the Rigify hierarchy, enabling a full control rig without altering export orientation.
* **Stack & Status:** Blender 5.1, Python · *Penknife / The Goblin Workshop Ltd* · *In-house / Source unreleased*

---

### Godot VAT Shader Import
![AnyRig to Rigify demo](/assets/images/tools/tool_blenderanyrig.gif)
* **Problem:** Blender rigging constraints favor Y-oriented bones while many game engine subsystems expect X-oriented skeletons.
* **Solution:** Maps skinned bones to Rigify `DEF_` bones via intermediate constraint dummies inside the Rigify hierarchy, enabling a full control rig without altering export orientation.
* **Stack & Status:** Blender 5.1, Python · *Penknife / The Goblin Workshop Ltd* · *In-house / Source unreleased*

---

<!--
Fill this in when I get something personal to show!
## Personal & Pipeline Tools
-->
