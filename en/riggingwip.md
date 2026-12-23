---
title: "Rigging & Setup"
layout: single
---

Character, facial, prop, and secondary-motion rigging focused on clean deformation, predictable animator controls, and engine-safe export.

## Studio Works

### Jenny Rig (*Penknife*)
![Jenny rig demo](/assets/images/rigging/jenny/jenny_blender.gif)
- **Project / Context:** *Penknife* — The Goblin Workshop Ltd *[(public Steam page)](https://store.steampowered.com/app/4464200/Penknife/)*
<!-- https://store.steampowered.com/app/4464200/Penknife/?l=japanese -->
- **Genre / Platform:** Survival horror / PC & Steam Deck
- **Period / Status:** In development (release TBA)
- **Concept:** Production-ready character rigging and engine-handoff setup supporting facial capture, mocap polish, and secondary motion without requiring paid addons for future animators.
- **Role / Team:** Technical Animator (rigging & motion adjustment)
- **Team:** Designer / Product Owner + outsourced / collaborative artists
- **Specs / Deliverables:** Blender character setup with Epic-skeleton export mapping, UE 5.6 Control Rig cleanup workflow, and secondary-motion configuration.
- **Tools:** Blender (Rigify, FaceIt,) Unreal Engine 5.6, Kawaii Physics, Live Link Face
- **Requirements & Response:**
  - *Rigs on finished character models:* Adapted Blender's Rigify workflow to a pre-existing skeleton.
  - *Secondary motion & physics:* Integrated Kawaii Physics (reusing prior AAA production experience) for hair/cloth/secondary movement.
  ![Kawaii Physics loop](/assets/images/rigging/jenny/jenny_kawaii.gif)
  - *Mocap cleanup:* Used UE 5.6 Control Rig for in-engine motion adjustments.
- **Challenges & Solutions:**
  - *Fast facial setup:* Paired a 52-ARKit blendshape preset workflow in Blender with Unreal Live Link to hit a tight schedule.
  ![Facial animation loop](/assets/images/rigging/jenny/jenny_epic_livelink.gif)
  - *Blender-to-Epic-skeleton orientation mismatch:* Worked around Blender's Y-axis constraint expectations and avoided paid export add-ons (so unlicensed collaborators wouldn't be blocked) by copying bones into the Rigify hierarchy, constraining them, and automating link/delink with a custom script.
  <div style="display: flex; gap: 12px; align-items: flex-start; flex-wrap: wrap; margin-top: 8px;">
      <img src="/assets/images/rigging/jenny/anyrig_copiedSpine.png" alt="Rigify and Epic skeleton mapping" style="flex: 1 1 300px; max-width: 49%; height: auto;">
      <img src="/assets/images/rigging/jenny/anyRig_panel.png" alt="Custom link/delink tool UI tab" style="flex: 1 1 300px; max-width: 49%; height: auto;">
    </div>

{% include figure popup=true image_path="/assets/images/rigging/jenny/anyRig_panel.png" alt="Rigify and Epic skeleton mapping" caption="Click to inspect full size" %}

---

### Promotional Video — Control Rig & Physics Support
![Unreal Control Rig and physics support demo](/assets/images/rigging/rig_promo_controlrig.gif)
- **Problem:** Keeping secondary motion and rig controls stable under tight turnaround animation support.
- **Solution:** Built/tuned Control Rig and physics constraints to support animator iteration without breaking downstream exports.
- **Software:** Unreal Engine (Control Rig / physics setup)
- **Scope:** *Animation & rigging support · Public clip/summary only*

---

### Mobile Puzzle Game — 2D & 3D Rigging
![Mobile puzzle rigging clip](/assets/images/rigging/rig_mobile_puzzle.gif)
- **Problem:** Supporting both 2D and 3D rigged elements under strict mobile performance and data constraints.
- **Solution:** Delivered rigs structured around clip/data handoffs and reusable hierarchies rather than heavy one-off setups.
- **Software:** 2D/3D rigging & engine pipeline (clips and data only; source assets withheld)
- **Scope:** *Production work · Source assets not permitted*

---

### UE5 Universal Biped Control Rig (R&D)
![UE5 Universal Biped Control Rig demo](/assets/images/rigging/rig_ue5_universal_biped.gif)
- **Problem:** Driving non-standard biped skeletons cleanly without locking every character to a single base rig.
- **Solution:** Prototyped a modular/universal Control Rig layer to test cross-skeleton adaptability; later UE5 updates superseded parts of this approach, which informed how I scope custom vs. native rig layers today.
- **Software:** Unreal Engine 5 (Control Rig)
- **Scope:** *Personal R&D / archival architecture*

## Credited & NDA Rigging Work - PROBABYL NEED TO DELETE OR MOVE TO TOP as a general *experience on <X> things that were unfortunately cancelled

- **Credited productions:** Rigging/technical-animation contributions across commercial titles where visual assets cannot be published publicly; detailed breakdowns are available in closed/recruiter-shared materials where permitted.

## Personal Projects
