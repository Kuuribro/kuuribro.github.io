---
title: "Plugins and Tools"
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
-->

## Studio Works

### Unannounced Indie & Commercial Projects (2026)
*Pipeline automation, asset management, and rigging tools built for active production teams. Specific project titles and source code are currently under NDA / pending release.*

---

## Personal & Pipeline Tools

<img width="1040" height="906" alt="ryan-mandseth-inherited-asset-generator2" src="https://github.com/user-attachments/assets/ae1b3641-70f3-4318-ae67-9b3d88256fd1" />

### Automated Inherited Scene Generator (Godot 4)
* **Stack:** Godot 4, GDScript (`EditorPlugin`)
* **Problem:** Manually creating `pre_`-prefixed inherited `.tscn` wrappers for every imported `.glb` asset—and replacing raw `.glb` instances across levels—is slow and error-prone.
* **Solution:** Batch-generates inherited scenes with normalized root node names, auto-assigns material overrides, and swaps direct `.glb` placements in scenes with clean `.tscn` instances.
* **Links:** [View Breakdown on ArtStation](https://ryanmandseth.artstation.com/projects/G1k9N1)

---

<img width="1279" height="984" alt="ryan-mandseth-asset-zoo-maker3" src="https://github.com/user-attachments/assets/8bc6f103-55d5-4480-8a34-5d528510bcc5" />

### Automated Asset Zoo Scene Builder (Godot 4)
* **Stack:** Godot 4, GDScript (`EditorScript` / `@tool`)
* **Problem:** Reviewing lighting, scale, and material consistency across dozens of props or characters requires manually laying out and updating test scenes.
* **Solution:** Scans target asset directories and automatically generates an organized grid layout scene so artists and look-dev leads can inspect all assets at once.
* **Links:** [View Breakdown on ArtStation](https://ryanmandseth.artstation.com/projects/q0obny)

---

<img width="480" height="400" alt="giphy" src="https://github.com/user-attachments/assets/1dd97606-2418-4b6d-86cc-1c7e0635fd4e" />

### Automated Animation Extractor (Godot 4)
* **Stack:** Godot 4, GDScript (`EditorPlugin`)
* **Problem:** Re-exporting multi-clip character FBX/GLB files often requires manually extracting, naming, and updating standalone `.res`/`.anim` animation resources for AnimationPlayers and AnimationTrees.
* **Solution:** Parses imported animation libraries and batch-exports clean, consistently named standalone animation files ready for state machine integration.
* **Status:** *In active production use — GitHub release pending*

---

<img width="480" height="400" alt="giphy" src="https://github.com/user-attachments/assets/1dd97606-2418-4b6d-86cc-1c7e0635fd4e" />

### Any-Rig to Rigify Bridge (Blender 5.1)
* **Stack:** Blender 5.1, Python
* **Problem:** Driving an existing game skeleton with Rigify usually fails or twists meshes when the target armature's local bone axes and roll orientations don't match Rigify's conventions.
* **Solution:** Maps Rigify `DEF-` bones to any pre-skinned armature regardless of bone axis orientation, generates an isolated intermediate constraint hierarchy, and preserves clean game-ready FBX export without modifying the base deform skeleton.
* **Status:** *In active production use — GitHub release pending*
