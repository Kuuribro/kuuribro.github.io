---
title: "Rigging & Setup"
layout: single
---

PULL THE DEETS OUT OF THE TITLE OF EACH
Put those into a second line, after title, before visual. 
ALSO - pull the bullet points from the first level of notes. OR ask for a way to un-indne them. it's eatign unnecessary space.

Character, facial, prop, and secondary-motion rigging focused on clean deformation, predictable animator controls, and engine-safe export.

## Studio Works

- **Credited productions:** Rigging/technical-animation contributions across commercial titles where visual assets cannot be published publicly; detailed breakdowns are available in closed/recruiter-shared materials where permitted.

### Jenny Rig (*Penknife*) *[(Steam page)](https://store.steampowered.com/app/4464200/Penknife/)* (*In development (release TBA)*)
<!-- https://store.steampowered.com/app/4464200/Penknife/?l=japanese -->
![Jenny rig demo](/assets/images/rigging/jenny/jenny_blender.gif)
<!-- - **Project / Context:** *Penknife* — The Goblin Workshop Ltd -->
- **Genre / Platform:** Survival horror / PC & Steam Deck
<!-- - **Period / Status:** In development (release TBA) -->
- **Specs:** Production-ready character rigging and in-engine setup supporting facial capture, mocap polish, and secondary motion without requiring paid addons for future team members.
- **Role:** Technical Artist (collaborator) — Rigging & Motion
- **Team:** Designer / Product Owner + outsourced / collaborative artists
- **Tools:** Blender (Rigify, FaceIt) Unreal Engine 5.6, Kawaii Physics, Live Link Face
- **Requirements:**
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

### Motion Support (*Coyote 3DCG Promotional Video*) [Coyote 3DCG Studio](https://crdg.jp/en/games/cg/coyote3d/) (*2024*)
{% include video id="OO69zMPYx_4" provider="youtube" %}
- **Genre / Platform:** Promotional CG video / Unreal Engine showcase
<!-- - **Period / Status:** 2024 (completed) -->
- **Specs:** Secondary-motion setup in Unreal Engine + 2 animated shots for a Promotional video advertising the studio's Unreal Engine capabilities to prospective clients.
- **Role:** Rigging Support, R&D, and Motion Designer 
- **Team:** 21 total (19 creative 2 production staff)
- **Tools:** Autodesk Maya, Unreal Engine 5.2 (Control Rig, Kawaii Physics)
- **Requirements:**
  - *In-engine secondary motion to reduce animator load:* Integrated Kawaii Physics and tuned parameters for hair and cloth.
    ![Secondary motion compilation](/assets/images/animation/CRUE/crue_secondaryCollage.gif)
  - *Per-shot secondary-motion art direction:* Baked real-time Kawaii Physics onto animation clips and reverse-solved onto a UE Control Rig so animators could edit curves directly.
- **Challenges & Solutions:**
  - *Full UE animation workflow vs. Maya playblast expectations:* Satisfied rough Maya playblast checkpoints while completing animation tweening, review revisions, and polish inside Unreal Engine 5.2.
    ![Animated shot breakdown](/assets/images/animation/CRUE/crue_finalshot.gif)

---

<!--
### 3D / 2D Mobile — (*Puzzle Panic!*)
![Mobile puzzle rigging clip](/assets/images/rigging/rig_mobile_puzzle.gif)
- **Details Coming Soon** 

---
-->
## Personal Projects

### Zeal Rig (*R&D*)
- **Details Coming Soon**

### UE5 Universal Biped Control Rig (*R&D*) [Github ](https://github.com/Kuuribro/UE5-Uni-Biped-Control-Rig) (*2024*)
![UE5 Biped rig demo](/assets/images/rigging/ue5biped/multirigs2.gif)
- **Context:** Personal R&D — [Github](https://github.com/Kuuribro/UE5-Uni-Biped-Control-Rig)
- **Specs:** Extend Unreal Engine 5.3's Mannequin Control Rig to drive arbitrary biped skeletons without forcing them onto the Epic Skeleton naming or orientation standard. Also added customizable procedural FK/finger controls.
- **Tools:** Unreal Engine 5.3 (Control Rig), Blender
- **Challenges & Solutions:**
  - *IK Spine minimum-node constraint:* Worked around the IK node's 4-node minimum by spawning temporary helper/dummy nodes to satisfy the curve solver, then constraining the actual spine joints back to it.
    <!-- Optional: ![UE5 IK spine workaround](/assets/images/rigging/ue5_biped/ik_spine_setup.gif) -->
  - *Baked naming and axis assumptions:* Replaced hardcoded `CR_Mannequin` construction and Forward Solve assumptions with per-part axis variables piped into rotation math (trading off extra evaluation checks for broader compatibility).
  - *Procedural FK & finger customization:* Extended the existing procedural finger-generation pattern with shape, color, and size parameters and applied the same customization model to extra FK chains.
    <!-- Optional: ![Control Rig graph and axis overrides](/assets/images/rigging/ue5_biped/control_rig_graph.png) -->
{% include video id="bK93pMGEgvk" provider="youtube" %}
