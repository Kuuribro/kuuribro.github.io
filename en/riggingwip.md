---
title: "Rigging & Setup"
layout: single
---

**Credited productions:** Rigging/technical-animation contributions across commercial titles where visual assets cannot be published publicly. Personal Projects used as demonstration where professional materials are not available.

## Studio Works

### Jenny Rig (*Penknife*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>The Goblin Workshop Ltd. ・ <a href="https://store.steampowered.com/app/4464200/Penknife/">Steam page</a> ・ (In development, release TBA)</em></p>
![Jenny rig demo](/assets/images/rigging/jenny/jenny_blender.gif)

<!-- - **Project / Context:** *Penknife* — The Goblin Workshop Ltd -->
<p style="margin: 0 0 0.35em;"><strong>Genre / Platform:</strong> Survival horror / PC &amp; Steam Deck</p>
<!-- - **Period / Status:** In development (release TBA) -->
<p style="margin: 0 0 0.35em;"><strong>Specs:</strong> Production-ready character rigging, skin weight painting, and in-engine setup supporting facial capture, mocap polish, and secondary motion without requiring paid addons for future team members.</p>
<p style="margin: 0 0 0.35em;"><strong>Role:</strong> Technical Artist (collaborator) — Rigging &amp; Motion</p>
<p style="margin: 0 0 0.35em;"><strong>Team:</strong> Designer / Product Owner + outsourced / collaborative team members.</p>
<p style="margin: 0 0 0.35em;"><strong>Tools:</strong> Blender (Rigify, FaceIt), Unreal Engine 5.6, Kawaii Physics, Live Link Face</p>
<p style="margin: 0 0 0.35em;"><strong>Requirements:</strong></p>

- *Rigs &amp; skinning on character models:* Full skin weight painting and adapted Blender's Rigify workflow to a pre-existing skeleton.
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

### UE5 Motion (*Coyote 3DCG Promo Video*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Coyote 3DCG Studio ・ <a href="https://crdg.jp/en/games/cg/coyote3d/">Home Page</a> ・ (2024)</em></p>

{% include video id="OO69zMPYx_4" provider="youtube" %}

<p style="margin: 0 0 0.35em;"><strong>Genre / Platform:</strong> Promotional CG video / Unreal Engine showcase</p>
<!-- - **Period / Status:** 2024 (completed) -->
<p style="margin: 0 0 0.35em;"><strong>Specs:</strong> Secondary-motion setup in Unreal Engine + 2 animated shots for a Promotional video advertising the studio's Unreal Engine capabilities to prospective clients.</p>
<p style="margin: 0 0 0.35em;"><strong>Role:</strong> Rigging Support, R&amp;D, and Motion Designer</p>
<p style="margin: 0 0 0.35em;"><strong>Team:</strong> 21 total (19 creative 2 production staff)</p>
<p style="margin: 0 0 0.35em;"><strong>Tools:</strong> Autodesk Maya, Unreal Engine 5.2 (Control Rig, Kawaii Physics)</p>
<p style="margin: 0 0 0.35em;"><strong>Requirements:</strong></p>

- *In-engine secondary motion to reduce animator load:* Integrated Kawaii Physics and tuned parameters for hair and cloth.
  ![Secondary motion compilation](/assets/images/animation/CRUE/crue_secondaryCollage.gif)
- *Per-shot secondary-motion art direction:* Baked real-time Kawaii Physics onto animation clips and reverse-solved onto a UE Control Rig so animators could edit curves directly.

**Challenges & Solutions:**

- *UE vs Maya animation experiments:* The team required early checkpoints done in Maya, but I was able to complete animation tweening, review revisions, and polish of my shots entirely inside Unreal Engine 5.2's sequencer.
<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="margin: 0; max-width: 100%; text-align: center;">
    <a href="/assets/images/animation/CRUE/crue_finalshot.gif">
      <img src="/assets/images/animation/CRUE/crue_finalshot.gif" alt="Video outro shot - animted 50% in Unreal Engine" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block;">
    </a>
    <figcaption style="font-size: 0.8em; color: #aaa; margin-top: 4px;">My assigned animated shot. Early blockin done in Maya, but all tweening and polish done inside Unreal Engine to test capabilities for animators.</figcaption>
  </figure>
</div>

---

<!--
### 3D / 2D Mobile — (*Puzzle Panic!*)
![Mobile puzzle rigging clip](/assets/images/rigging/rig_mobile_puzzle.gif)
- **Details Coming Soon** 

---
-->
## Personal Projects

### Zeal Rig (R&D)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Personal R&amp;D (2024 - Ongoing)</em></p>
<!-- TODO: Replace this placeholder header GIF with a better Zeal Rig hero visual. -->
<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/autorigger/makerig_optim.gif">
      <img src="/assets/images/rigging/autorigger/makerig_optim.gif" alt="Zeal Rig script building a full character rig" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Building the full rig with the custom Make Rig tool.</figcaption>
  </figure>
</div>

<p style="margin: 0 0 0.35em;"><strong>Specs:</strong> Full biped character rig built from scratch with zero third-party auto-riggers or existing rigging frameworks.</p>
<p style="margin: 0 0 0.35em;"><strong>Specs:</strong> Full skin weight painting, with extra deformation support done via morph-targets.</p>
<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/autorigger/elbow_corrective.png">
      <img src="/assets/images/rigging/autorigger/elbow_corrective.png" alt="Elbow deformation comparison using a corrective morph target" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Elbow corrective morph target for improved deformation.</figcaption>
  </figure>
</div>
<p style="margin: 0 0 0.35em;"><strong>Tools:</strong> Autodesk Maya, Python</p>

- *Script-rebuildable modular rig:* Prototyped each body region manually first, documented the node graph, and reconstructed it via scripted functions.
  <div style="display: flex; gap: 12px; align-items: flex-start; justify-content: center; flex-wrap: wrap; margin: 8px 0 16px;">
    <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
      <a href="/assets/images/rigging/autorigger/spine_smaller_optim.gif">
        <img src="/assets/images/rigging/autorigger/spine_smaller_optim.gif" alt="Zeal Rig spine setup demonstration" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block;">
      </a>
      <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Spine rig setup and movement.</figcaption>
    </figure>
  </div>
- *Gimbal mitigation &amp; clean limb ergonomics:* Added secondary gimbal-offset controls on major controls, ribbon-driven bendy/twist limbs, and nested locator-pivot foot-roll hierarchies.

**Challenges &amp; Solutions:**
- *Script-rebuildable modular rig:* Prototyped each body region manually first, documented the node graph, and reconstructed it via scripted functions. Caught hierarchy, naming, and connection bugs early after each module rather than waiting until the full skeleton was wired.
- *Anti-gimbal controls:* Added a secondary rotation control to major controls to provide a solution to gimbal locks.
- *IK/FK switch access:* Linked limb IK/FK attributes from a hidden shape node to all major controls down each limb so animators don't have to hunt for switch handles.
- <div style="display: inline-flex; width: 100%; gap: 16px; align-items: flex-start; flex-wrap: wrap; vertical-align: top; margin: 8px 0 16px;">
    <div style="flex: 1 1 240px; min-width: 0;">
      <em>Bendy limbs:</em> Used a ribbon setup to drive the position and rotation of twist bones.
    </div>
    <figure style="display: flex; flex: 0 1 240px; flex-direction: column; max-width: 100%; margin: 0;">
      <a href="/assets/images/rigging/autorigger/armribbons_optim.gif" style="display: block;">
        <img src="/assets/images/rigging/autorigger/armribbons_optim.gif" alt="Ribbon-driven arm deformation in the Zeal Rig" style="max-width: 100%; max-height: 240px; width: auto; height: auto; display: block; margin: 0 auto;">
      </a>
      <figcaption style="font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center;">Ribbon-driven arm bend and twist deformation.</figcaption>
    </figure>
  </div>
- *Space switching:* Allowed local and global space switching across both FK and IK controls rather than hardcoding a single reference frame.
  <div style="display: flex; justify-content: center; margin: 8px 0 16px;">
    <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
      <a href="/assets/images/rigging/autorigger/spaces_optim.gif">
        <img src="/assets/images/rigging/autorigger/spaces_optim.gif" alt="Local and global space switching on Zeal Rig controls" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block;">
      </a>
      <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Switching control spaces between local and global references.</figcaption>
    </figure>
  </div>
- *Foot rolls:* Used locators at the edges of the foot as pivot points in nested rotational groups to roll the foot around its edges.
  <div style="display: flex; justify-content: center; margin: 8px 0 16px;">
    <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
      <a href="/assets/images/rigging/autorigger/footrolls_optim.gif">
        <img src="/assets/images/rigging/autorigger/footrolls_optim.gif" alt="Nested foot-roll pivots on the Zeal Rig" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block;">
      </a>
      <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Foot roll controls pivoting around the foot edges.</figcaption>
    </figure>
  </div>

---

### UE5 Universal Biped Control Rig (*R&D*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Personal R&amp;D — <a href="https://github.com/Kuuribro/UE5-Uni-Biped-Control-Rig">UE5 Universal Biped Control Rig</a></em>
    <br>Model provided by <a href="https://www.patreon.com/rafaknight/posts/shantae-3d-model-14330557">Rafaknight</a>.</p>

<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/multirigs2.gif">
      <img src="/assets/images/rigging/ue5biped/multirigs2.gif" alt="Universal Biped Control Rig demonstrated on multiple characters" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">The same control-rig setup adapted to multiple biped characters.</figcaption>
  </figure>
</div>

<p style="margin: 0 0 0.35em;"><strong>Goal:</strong> Extend Unreal Engine 5.3's Mannequin Control Rig to support arbitrary biped skeletons without requiring Epic's bone names or orientations, with customizable procedural FK and finger controls.</p>
<p style="margin: 0 0 0.35em;"><strong>Tools:</strong> Unreal Engine 5.3 (Control Rig), Blender</p>

**Challenges &amp; Solutions:**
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
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Facial controls spawn helper bones for UV-offset eyes, generate controls for facial bones, and allow for blend shape group objects.</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/hairprocedural.gif">
      <img src="/assets/images/rigging/ue5biped/hairprocedural.gif" alt="Procedural controls updating in the UE5 Control Rig" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Procedural controls updating as their settings change.</figcaption>
  </figure>
</div>

{% include video id="j5wfEzVewhI" provider="youtube" %}
