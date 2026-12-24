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
- **Role / Team:** Technical Artist (volunteer/collaborator) — rigging & motion adjustment
- **Team:** Designer / Product Owner + outsourced / collaborative artists
- **Specs / Deliverables:** Blender character setup with Epic-skeleton export mapping, UE 5.6 Control Rig cleanup workflow, and secondary-motion configuration.
- **Tools:** Blender (Rigify, FaceIt), Unreal Engine 5.6, Kawaii Physics, Live Link Face
- **Requirements & Response:**
  - *Rigs on finished character models:* Adapted Blender's Rigify workflow to a pre-existing skeleton.
  - <div style="display: inline-flex; width: 100%; gap: 16px; align-items: flex-start; vertical-align: top;">
      <div style="flex: 1;">
        <em>Secondary motion &amp; physics:</em> Integrated Kawaii Physics (reusing prior AAA production experience) for hair/cloth/secondary movement.
      </div>
      <a href="/assets/images/rigging/jenny/jenny_kawaii.gif" style="flex: 0 0 auto;">
        <img src="/assets/images/rigging/jenny/jenny_kawaii.gif" alt="Kawaii Physics loop" style="max-width: 180px; max-height: 240px; width: auto; height: auto; display: block;">
      </a>
    </div>
  - *Mocap cleanup:* Used UE 5.6 Control Rig for in-engine motion adjustments.
- **Challenges & Solutions:**
  - <div style="display: inline-flex; width: 100%; gap: 16px; align-items: flex-start; vertical-align: top;">
      <div style="flex: 1;">
        <em>Fast facial setup:</em> Paired a 52-ARKit blendshape preset workflow in Blender with Unreal Live Link to hit a tight schedule.
      </div>
      <a href="/assets/images/rigging/jenny/jenny_epic_livelink.gif" style="flex: 0 0 auto;">
        <img src="/assets/images/rigging/jenny/jenny_epic_livelink.gif" alt="Facial animation loop" style="max-width: 240px; max-height: 240px; width: auto; height: auto; display: block;">
      </a>
    </div>
  - *Blender-to-Epic-skeleton orientation mismatch:* Worked around Blender's Y-axis constraint expectations and avoided paid export add-ons (so unlicensed collaborators wouldn't be blocked) by copying bones into the Rigify hierarchy, constraining them, and automating link/delink with a custom script.
    <div style="display: flex; gap: 12px; align-items: flex-start; flex-wrap: wrap; margin: 8px 0 12px;">
      <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
        <a href="/assets/images/rigging/jenny/anyrig_copiedSpine.png">
          <img src="/assets/images/rigging/jenny/anyrig_copiedSpine.png" alt="Rigify and Epic skeleton mapping" style="height: 260px; width: auto; max-width: 100%; object-fit: contain; display: block;">
        </a>
        <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">The X oriented bones (right) are copied into the Rigify Deform hierarchy by direct parenting. Then "Copy Rotation" from those to the skinned rig.</figcaption>
      </figure>
      <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
        <a href="/assets/images/rigging/jenny/anyRig_panel.png">
          <img src="/assets/images/rigging/jenny/anyRig_panel.png" alt="Custom link/delink tool UI tab" style="height: 260px; width: auto; max-width: 100%; object-fit: contain; display: block;">
        </a>
        <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Tool UI. Filtering, Disable Stretch and Delete All Dummies are available as options.</figcaption>
      </figure>
    </div>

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
