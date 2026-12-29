---
title: "Rigging & Setup"
layout: single
---

PULL THE DEETS OUT OF THE TITLE OF EACH
Put those into a second line, after title, before visual. 
ALSO - pull the bullet points from the first level of notes. OR ask for a way to un-indne them. it's eatign unnecessary space.

Character, facial, prop, and secondary-motion rigging focused on clean deformation, predictable animator controls, and engine-safe export.

## Studio Works

**Credited productions:** Rigging/technical-animation contributions across commercial titles where visual assets cannot be published publicly; detailed breakdowns are available in closed/recruiter-shared materials where permitted.

### Jenny Rig (*Penknife*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>The Goblin Workshop Ltd. <a href="https://store.steampowered.com/app/4464200/Penknife/">Steam page</a> (In development, release TBA)</em></p>
![Jenny rig demo](/assets/images/rigging/jenny/jenny_blender.gif)

<!-- - **Project / Context:** *Penknife* — The Goblin Workshop Ltd -->
**Genre / Platform:** Survival horror / PC & Steam Deck
<!-- - **Period / Status:** In development (release TBA) -->
<br>**Specs:** Production-ready character rigging and in-engine setup supporting facial capture, mocap polish, and secondary motion without requiring paid addons for future team members.
<br>**Role:** Technical Artist (collaborator) — Rigging & Motion
<br>**Team:** Designer / Product Owner + outsourced / collaborative artists
<br>**Tools:** Blender (Rigify, FaceIt) Unreal Engine 5.6, Kawaii Physics, Live Link Face
<br>**Requirements:**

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

**Challenges & Solutions:**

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

### Motion Support (*Coyote 3DCG Promotional Video*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em><a href="https://crdg.jp/en/games/cg/coyote3d/">Coyote 3DCG Studio</a> (2024)</em></p>

{% include video id="OO69zMPYx_4" provider="youtube" %}

**Genre / Platform:** Promotional CG video / Unreal Engine showcase
<!-- - **Period / Status:** 2024 (completed) -->
<br>**Specs:** Secondary-motion setup in Unreal Engine + 2 animated shots for a Promotional video advertising the studio's Unreal Engine capabilities to prospective clients.
<br>**Role:** Rigging Support, R&D, and Motion Designer
<br>**Team:** 21 total (19 creative 2 production staff)
<br>**Tools:** Autodesk Maya, Unreal Engine 5.2 (Control Rig, Kawaii Physics)
<br>**Requirements:**

- *In-engine secondary motion to reduce animator load:* Integrated Kawaii Physics and tuned parameters for hair and cloth.
  ![Secondary motion compilation](/assets/images/animation/CRUE/crue_secondaryCollage.gif)
- *Per-shot secondary-motion art direction:* Baked real-time Kawaii Physics onto animation clips and reverse-solved onto a UE Control Rig so animators could edit curves directly.

**Challenges & Solutions:**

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
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Details coming soon.</em></p>

### UE5 Universal Biped Control Rig (*R&D*) (*2024*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em><strong>Project / Context:</strong> Personal R&D — <a href="https://github.com/Kuuribro/UE5-Uni-Biped-Control-Rig">UE5 Universal Biped Control Rig</a></em></p>

<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="margin: 0; max-width: 100%; text-align: center;">
    <a href="/assets/images/rigging/ue5biped/multirigs2.gif">
      <img src="/assets/images/rigging/ue5biped/multirigs2.gif" alt="Universal Biped Control Rig demonstrated on multiple characters" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block;">
    </a>
    <figcaption style="font-size: 0.8em; color: #aaa; margin-top: 4px;">The same control-rig setup adapted to multiple biped characters.</figcaption>
  </figure>
</div>

<br>**Goal:** Extend Unreal Engine 5.3's Mannequin Control Rig to support arbitrary biped skeletons without requiring Epic's bone names or orientations, with customizable procedural FK and finger controls.
<br>**Tools:** Unreal Engine 5.3 (Control Rig), Blender
<br>**Challenges & Solutions:**
- *Skeleton naming and orientation:* Replaced hardcoded `CR_Mannequin` construction and Forward Solve assumptions with per-part bone and axis variables, so the rig can be configured for different skeleton conventions.
- *IK spine minimum-node constraint:* The curve solver requires at least four nodes. Temporary helper nodes satisfy that requirement, while the actual spine joints are constrained to the resulting curve.
- *Procedural controls:* Extended the procedural finger setup with customizable control shape, color, and size, and applied the same approach to additional FK chains.

<div style="display: flex; gap: 12px; align-items: flex-start; justify-content: center; flex-wrap: wrap; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/ue5biped_instructions.png">
      <img src="/assets/images/rigging/ue5biped/ue5biped_instructions.png" alt="Bilingual setup instructions for loading and configuring a new character" style="height: 300px; width: auto; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Setup notes for importing a character, assigning bones, and configuring the rig.</figcaption>
  </figure>
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/ue5biped_constants.png">
      <img src="/assets/images/rigging/ue5biped/ue5biped_constants.png" alt="Arms section of the Control Rig setup graph with bone and axis variables" style="height: 300px; width: auto; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Arms setup graph: bone arrays and configurable primary and up axes.</figcaption>
  </figure>
</div>

<div style="display: flex; gap: 12px; align-items: flex-start; margin: 8px 0 16px;">
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/facial_optimized.gif">
      <img src="/assets/images/rigging/ue5biped/facial_optimized.gif" alt="Facial controls demonstrated in the UE5 Control Rig" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Facial controls in action.</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/hairprocedural.gif">
      <img src="/assets/images/rigging/ue5biped/hairprocedural.gif" alt="Procedural controls updating in the UE5 Control Rig" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Procedural controls updating as their settings change.</figcaption>
  </figure>
</div>

{% include video id="bK93pMGEgvk" provider="youtube" %}
