# Modeling Checklists

Use these checks when structuring the asset, reviewing blockout, and validating model production.

## Part Separation

Common character/creature parts:

- body
- head
- face
- hair
- top
- bottom
- shoes
- gloves
- armor
- weapon
- bag, cloak, belt, or equipment
- accessories

For props, vehicles, weapons, and environment objects, split by function:

- silhouette-driving body
- moving mechanisms
- grip or attachment points
- collision-relevant volumes
- removable or swappable parts
- decorative surfaces

## Mesh vs Texture Decisions

Use mesh for:

- elements that affect the silhouette
- thick equipment or armor
- parts readable from gameplay distance
- moving parts
- collision-relevant shapes

Use texture or normal maps for:

- shallow patterns
- small scratches
- fabric patterns
- small metal details
- fine skin, cloth, or surface grain

Flag uncertain decisions for user approval when they affect silhouette, performance, rigging, or gameplay.

## Topology and Retopology

Check:

- deformation loops around shoulders, elbows, wrists, hips, knees, ankles, neck, jaw, and mouth when applicable
- clean topology around moving mechanical parts
- no unnecessary geometry in flat or texture-only areas
- edge flow supports the chosen rig and animations
- separated parts match the rigging and material plan

## UV and Texture

Check:

- UVs are unwrapped without missing islands
- texture resolution matches quality tier
- visible seams are placed in low-visibility areas
- required maps are present for the chosen style
- material slots are intentional and not excessive

Common map choices:

- PBR/semi-realistic: Base Color, Normal, Roughness, Metallic, Ambient Occlusion
- emissive details: Emissive
- toon/cel shading: Base Color plus Toon Ramp or engine-specific toon material support
- flat/hand-painted: Base Color and optional Normal/AO only

## Rigging and Animation

Rigging levels:

- none
- basic rig
- humanoid rig
- face rig included
- extra bones included

Extra bone candidates:

- hair
- cloak
- skirt
- tail
- wings
- weapon
- equipment parts

Default movement set:

- Idle
- Walk
- Run
- Jump
- Turn

Default combat set:

- Attack
- Hit
- Guard
- Skill
- Death

Risk checks:

- confirm Unity Humanoid compatibility or Unreal retargeting needs when relevant
- confirm root motion vs in-place animation
- confirm bone-based face rig, blendshapes, or mixed approach
- confirm whether hair/cloth/tail/wing motion is animated bones or physics

## Blockout Review

Check:

- overall silhouette
- body/object proportions
- part size and placement
- equipment and decoration thickness
- symmetry or intentional asymmetry
- moving-part clearance
- pivot and center-axis draft
- gameplay camera readability

Do not proceed to high-poly, retopology, UV, bake, or texturing before blockout approval.

## Final Modeling QA

Before final export packaging, run this as the model-production pre-export check:

- polygon target is within tier range or exception is documented
- textures fit the target resolution range
- UVs and materials are linked
- mesh/texture choices match the structuring decision
- no large shape change remains unresolved
- rigging and LOD assumptions are still compatible with the final mesh

This check does not replace final engine export packaging or Unity/Unreal validation after rigging, animation, LOD, collision, and physics are applied.
