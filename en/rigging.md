---
title: "Rigging & Setup"
layout: single
---

**Credited productions:** Rigging/technical-animation contributions across commercial titles where visual assets cannot be published publicly. Personal Projects used as demonstration where professional materials are not available.

## Studio Works

### Jenny Rig (*Penknife*)
{: #jenny-rig style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>The Goblin Workshop Ltd. ・ <a href="https://store.steampowered.com/app/4464200/Penknife/">Steam page</a> ・ (In development, release TBA)</em></p>
<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/jenny_blender.gif">
      <img src="/assets/images/rigging/jenny/jenny_blender.gif" alt="Jenny rig demo" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;"></figcaption>
  </figure>
</div>

<!-- - **Project / Context:** *Penknife* — The Goblin Workshop Ltd -->
<p style="margin: 0 0 0.35em;"><strong>Genre / Platform:</strong> Survival horror / PC & Steam Deck</p>
<!-- - **Period / Status:** In development (release TBA) -->
<p style="margin: 0 0 0.35em;"><strong>Specs:</strong> Production-ready character rigging, skin weight painting, and in-engine setup supporting facial capture, motion capture polish, and secondary motion without requiring paid addons for future team members.</p>
<p style="margin: 0 0 0.35em;"><strong>Role:</strong> Technical Artist (collaborator) ・ Rigging & Motion</p>
<p style="margin: 0 0 0.35em;"><strong>Team:</strong> Designer / Product Owner + outsourced / collaborative team members.</p>
<p style="margin: 0 0 0.35em;"><strong>Tools:</strong> Blender (Rigify, FaceIt), Unreal Engine 5.6, Kawaii Physics, Live Link Face</p>
<p style="margin: 0 0 0.35em;"><strong>Requirements:</strong></p>

<div style="display: flex; gap: 16px; align-items: flex-start; flex-wrap: wrap; margin: 0 0 16px;">
  <ul style="flex: 1 1 280px; min-width: 0; margin: 0;">
    <li><em>Rigs & skinning on character models:</em> Full skin weight painting and adapted Blender's Rigify workflow to a pre-existing skeleton.</li>
    <li><em>Secondary motion & physics:</em> Integrated Kawaii Physics (reusing prior AAA production experience) for hair/cloth/secondary movement.</li>
    <li><em>Mocap animation cleanup:</em> Used Unreal Engine 5.6 Control Rig for in-engine motion adjustments.</li>
  </ul>
  <figure style="display: flex; flex: 0 1 160px; flex-direction: column; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/jenny_kawaii.gif" style="display: block;">
      <img src="/assets/images/rigging/jenny/jenny_kawaii.gif" alt="Kawaii Physics loop" style="max-width: 100%; max-height: 240px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
  </figure>
</div>

**Challenges & Solutions:**

<div style="display: flex; gap: 16px; align-items: flex-start; flex-wrap: wrap; margin: 0 0 8px;">
  <ul style="flex: 1 1 280px; min-width: 0; margin: 0;">
    <li><em>Fast facial setup:</em> Paired an ARKit blend shapes workflow in Blender with Unreal Live Link to hit a tight schedule.</li>
    <li><em>Blender-to-Epic-skeleton orientation mismatch:</em> Worked around Blender's Y-axis constraint expectations and avoided paid export add-ons (so unlicensed collaborators wouldn't be blocked) by copying bones into the Rigify hierarchy, constraining them, and automating link/delink with a custom script.</li>
  </ul>
  <figure style="display: flex; flex: 0 1 200px; flex-direction: column; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/jenny_epic_livelink.gif" style="display: block;">
      <img src="/assets/images/rigging/jenny/jenny_epic_livelink.gif" alt="Facial animation loop" style="max-width: 100%; max-height: 240px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
  </figure>
</div>
<div style="display: flex; gap: 12px; align-items: flex-start; flex-wrap: wrap; margin: 8px 0 12px;">
  <figure style="display: flex; flex: 2 1 300px; flex-direction: column; min-width: 0; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/anyrig_copiedSpine.png">
      <img src="/assets/images/rigging/jenny/anyrig_copiedSpine.png" alt="Rigify and Epic skeleton mapping" style="height: 300px; width: 100%; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">The X oriented bones (the spine within the mesh) are copied into the Rigify deform bone hierarchy by direct parenting. Then "Copy Rotation" constraint from those to the skinned rig.</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 150px; flex-direction: column; min-width: 0; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/jenny/anyRig_panel.png" style="display: flex; justify-content: center;">
      <img src="/assets/images/rigging/jenny/anyRig_panel.png" alt="Custom link/delink tool UI tab" style="height: 300px; width: auto; max-width: 100%; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Tool UI. Filtering, Disable Stretch and Delete All Dummies are available as options.</figcaption>
  </figure>
</div>

---

### UE 5 Motion (*Coyote 3DCG Promo Video*)
{: style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Coyote 3DCG Studio ・ <a href="https://crdg.jp/en/games/cg/coyote3d/">Home Page</a> ・ (2024)</em></p>

<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="margin: 0; max-width: 100%; text-align: center;">
    <a href="/assets/images/animation/CRUE/crue_finalshot.gif">
      <img src="/assets/images/animation/CRUE/crue_finalshot.gif" alt="Video outro shot - animated 50% in Unreal Engine" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center;">My assigned animated shot. Early blocking done in Maya, but all tweening and polish done inside Unreal Engine to test capabilities for animators.</figcaption>
  </figure>
</div>

<p style="margin: 0 0 0.35em;"><strong>Genre / Platform:</strong> Promotional CG video / Unreal Engine showcase</p>
<!-- - **Period / Status:** 2024 (completed) -->
<p style="margin: 0 0 0.35em;"><strong>Specs:</strong> Secondary motion setup in Unreal Engine + 2 animated shots for a Promotional video advertising the studio's Unreal Engine capabilities to prospective clients.</p>
<p style="margin: 0 0 0.35em;"><strong>Role:</strong> Rigging Support, R&D, and Motion Designer</p>
<p style="margin: 0 0 0.35em;"><strong>Team:</strong> 21 total (19 creative, 2 production staff)</p>
<p style="margin: 0 0 0.35em;"><strong>Tools:</strong> Autodesk Maya, Unreal Engine 5.2 (Control Rig, Kawaii Physics)</p>
<p style="margin: 0 0 0.35em;"><strong>Requirements:</strong></p>

- *In-engine secondary motion to reduce animator load:* Integrated Kawaii Physics and tuned parameters for hair and cloth.
- *Per-shot secondary motion art direction:* Baked real-time Kawaii Physics onto animation clips and reverse-solved onto an Unreal Engine Control Rig so animators could edit curves directly.
  <div style="display: flex; justify-content: center; margin: 8px 0 16px;">
    <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
      <a href="/assets/images/animation/CRUE/crue_secondaryCollage.gif">
        <img src="/assets/images/animation/CRUE/crue_secondaryCollage.gif" alt="Secondary motion compilation" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
      </a>
      <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Various samples of secondary motion from the final video.</figcaption>
    </figure>
  </div>

**Challenges & Solutions:**

- *Unreal Engine vs Maya animation experiments:* The team required early checkpoints done in Maya, but I was able to complete animation tweening, review revisions, and polish of my shots entirely inside Unreal Engine 5.2's sequencer.

{% include video id="OO69zMPYx_4" provider="youtube" %}
<p style="font-size: 0.8em; color: #aaa; margin: 4px 0 16px; text-align: center;">Short sample of the finished video, including credits.</p>

---

<!--
### 3D / 2D Mobile — (*Puzzle Panic!*)
![Mobile puzzle rigging clip](/assets/images/rigging/rig_mobile_puzzle.gif)
- **Details Coming Soon** 

---
-->
## Personal Projects

### Zeal Rig (R&D)
{: #zeal-rig style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Personal R&D ・ (2024 - Ongoing)</em></p>
<!-- TODO: Replace this placeholder header GIF with a better Zeal Rig hero visual. -->
<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: 100%; max-width: 100%; margin: 0;">
    <!-- padding-bottom is relative to the frame width, not the GIF height. This GIF is 84.8% as tall as it is wide, so 75% shows about 88% of its height; use about 63.6% to show 75% of the GIF. -->
    <a href="/assets/images/rigging/autorigger/makerig_optim.gif" style="position: relative; display: block; width: 100%; height: 0; padding-bottom: 55%; overflow: hidden;">
      <img src="/assets/images/rigging/autorigger/makerig_optim.gif" alt="Zeal Rig script building a full character rig" style="position: absolute; top: 0; left: 0; width: 100%; height: auto; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Rig fully created via script.</figcaption>
  </figure>
</div>

<div style="display: flex; gap: 16px; align-items: flex-start; flex-wrap: wrap; margin: 0 0 12px;">
  <div style="flex: 1 1 320px; min-width: 0;">
    <p style="margin: 0;"><strong>Goals:</strong> Build a full biped character rig from scratch, without third-party auto-riggers or existing frameworks.
      <br>Complete skin-weight painting.
      <br>Use morph targets for deformation support.</p>
    <p style="margin: 8px 0 0;"><strong>Tools:</strong> Autodesk Maya, Python</p>
  </div>
  <figure style="display: flex; flex: 0 1 280px; flex-direction: column; min-width: 0; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/autorigger/elbow_corrective.png" style="display: block;">
      <img src="/assets/images/rigging/autorigger/elbow_corrective.png" alt="Elbow deformation comparison using a corrective morph target" style="max-width: 100%; max-height: 240px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center;">Example: Corrective morph target for improved elbow deformation.</figcaption>
  </figure>
</div>

**Challenges & Solutions:**
- *Script-rebuildable modular rig:* Prototyped each body region manually first, documented the node graph, and reconstructed it via scripted functions. Caught hierarchy, naming, and connection bugs early after each module rather than waiting until the full skeleton was wired.
- *Gimbal Avoidance:* Added a secondary rotation control to major controls to provide a solution to gimbal locks.
- *IK/FK switch access:* Linked limb IK/FK attributes from a hidden shape node to all major controls down each limb so animators don't have to hunt for switch handles.
- *Bendy limbs:* Used a ribbon setup to drive the position and rotation of twist bones.
- *Space switching:* Provided local and global space switching across both FK and IK controls rather than hardcoding a single reference frame.
- *Foot rolls:* Used locators at the edges of the foot as pivot points in nested rotational groups to roll the foot around its edges.

<div style="display: flex; gap: 12px; align-items: flex-start; margin: 8px 0 16px;">
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/spine_smaller_optim.gif">
      <img src="/assets/images/rigging/autorigger/spine_smaller_optim.gif" alt="Zeal Rig spine setup demonstration" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">IKFK Spine controls and movement.</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/armribbons_optim.gif">
      <img src="/assets/images/rigging/autorigger/armribbons_optim.gif" alt="Ribbon-driven arm deformation in the Zeal Rig" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Ribbon-driven arm bend and twist deformation.</figcaption>
  </figure>
</div>
<div style="display: flex; gap: 12px; align-items: flex-start; margin: 8px 0 16px;">
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/spaces_optim.gif">
      <img src="/assets/images/rigging/autorigger/spaces_optim.gif" alt="Local and global space switching on Zeal Rig controls" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Local and Global space controls for all limbs, both IK and FK.</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/autorigger/footrolls_optim.gif">
      <img src="/assets/images/rigging/autorigger/footrolls_optim.gif" alt="Nested foot-roll pivots on the Zeal Rig" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Foot roll controls</figcaption>
  </figure>
</div>
---

### UE 5 Universal Biped Control Rig (*R&D*)
{: #ue5-universal-biped-control-rig style="margin-bottom: 0;"}
<p style="margin-top: 0; margin-bottom: 16px;"><em>Personal R&D ・ <a href="https://github.com/Kuuribro/UE5-Uni-Biped-Control-Rig">Github Link</a> ・ (2024)
    <br>Model provided by <a href="https://www.patreon.com/rafaknight/posts/shantae-3d-model-14330557">Rafaknight</a>.</em></p>

<div style="display: flex; justify-content: center; margin: 8px 0 16px;">
  <figure style="display: flex; flex-direction: column; width: fit-content; max-width: 100%; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/multirigs2.gif">
      <img src="/assets/images/rigging/ue5biped/multirigs2.gif" alt="Universal Biped Control Rig demonstrated on multiple characters" style="max-width: 100%; max-height: 360px; width: auto; height: auto; display: block; margin: 0 auto;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">The same control-rig setup adapted to multiple biped characters.</figcaption>
  </figure>
</div>

<p style="margin: 0 0 0.35em;"><strong>Goals:</strong> Extend Unreal Engine 5.3's Mannequin Control Rig to support arbitrary biped skeletons without requiring Epic's bone names or orientations, with customizable procedural FK and finger controls.</p>
<p style="margin: 0 0 0.35em;"><strong>Tools:</strong> Unreal Engine 5.3 (Control Rig), Blender</p>

**Challenges & Solutions:**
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
      <img src="/assets/images/rigging/ue5biped/facial_optimized.gif" alt="Facial controls demonstrated in the UE 5 Control Rig" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Facial controls spawn helper bones for UV-offset eyes, generate controls for facial bones, and allow for blend shape group objects.</figcaption>
  </figure>
  <figure style="display: flex; flex: 1 1 0; flex-direction: column; min-width: 0; margin: 0;">
    <a href="/assets/images/rigging/ue5biped/hairprocedural.gif">
      <img src="/assets/images/rigging/ue5biped/hairprocedural.gif" alt="Procedural controls updating in the UE 5 Control Rig" style="width: 100%; height: 240px; object-fit: contain; display: block;">
    </a>
    <figcaption style="width: 0; min-width: 100%; font-size: 0.8em; color: #aaa; margin-top: 4px; text-align: center; overflow-wrap: break-word;">Procedural controls updating as their settings change.</figcaption>
  </figure>
</div>

{% include video id="j5wfEzVewhI" provider="youtube" %}
<p style="font-size: 0.8em; color: #aaa; margin: 4px 0 16px; text-align: center;">Setup tutorial for the UE 5 Universal Biped Control Rig.</p>
