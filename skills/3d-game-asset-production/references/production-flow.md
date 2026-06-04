# Production Flow

This reference expands the required sequence. Preserve the order.

## Stage Record

For every stage, record:

- input
- decisions needed
- role review summary
- output
- pass criteria
- approval state
- revision issues

## Gate and Invalidation Rules

- `draft_pending_approval` is allowed only while presenting a draft to the user.
- Do not enter any gated stage from a draft. The preceding gate must be `approved` or `not_applicable`.
- Before `Turnaround/model sheet`, the final reference image or written final-reference criteria must be explicitly accepted by the user.
- If a revision routes back to an earlier stage, mark all downstream stage records `stale_invalidated`.
- Reuse a downstream record only after it is regenerated, re-reviewed, or explicitly reaffirmed against the revised upstream source.
- Revalidated downstream records must keep the fixed sequence; do not jump directly from an early revision to final acceptance.

## Fixed Sequence

```text
Production brief/spec draft
-> Concept art
-> Design lock
-> Final reference image
-> Turnaround/model sheet
-> 3D model structuring
-> Production spec lock
-> Blockout review
-> 3D model production
-> Rigging/animation/LOD/collision application
-> Engine validation
-> Revision loop
```

## Production Brief/Spec Draft

Decide or draft:

- target type: character, monster, weapon, equipment, vehicle, background prop
- engine: Unity, Unreal Engine, or Unity/Unreal shared
- use purpose: player, NPC, enemy, boss, equipment/weapon, vehicle, background prop, cinematic model
- camera prominence: close hero, mid-distance unit, distant background element
- style: realistic, semi-realistic, cartoon, anime, low-poly, mobile-game style
- quality tier: Low, Medium, High, Stylized
- draft output format: `.fbx`, `.glb`/`.gltf`, `.obj`
- rigging, animation, LOD, collision, and physics needs

Output: production brief, draft spec, style keywords/references, prohibited directions.

Pass criteria: engine, purpose, style, quality range, and later comparison criteria are clear.

Approval gate: user approves the draft before concept direction.

## Concept Art

Use concept art to explore atmosphere and silhouette, not as the final modeling reference.

Output: one or more concept candidates and a recommended direction.

Pass criteria:

- silhouette reads from distance
- genre and style are clear
- details can be locked in the next stage

Approval gate: user selects or approves the concept direction.

## Design Lock

Lock:

- body/object proportions
- face or shape language
- outfit/object structure
- equipment and accessory positions
- color palette
- material direction
- repeated patterns
- moving parts
- fixed decorative parts
- excluded elements

Output: design lock spec, palette, material list, must-keep silhouette, prohibited elements.

Approval gate: user approves before final reference image.

## Final Reference Image

The final reference image must show the asset itself clearly. Avoid relying on background, mood lighting, or pose drama.

Output: final front reference and production-facing appearance criteria.

Pass criteria: outfit, equipment, colors, face/body or object shape, and materials match the design lock.

Acceptance checkpoint: user accepts the final reference image or written final-reference criteria before `Turnaround/model sheet`. If the final reference is only `draft_pending_approval`, do not start model sheet work.

## Turnaround/Model Sheet

Precondition: final reference image or written final-reference criteria is accepted.

Recommended conditions:

- front, side, back
- A-pose or T-pose for characters
- orthographic view
- same proportions, outfit, equipment, colors, and lighting
- optional 3/4 view, face close-up, separated equipment/prop images

Pass criteria:

- proportions match across views
- front details continue logically to side and back
- modeler can start blockout

Approval gate: user approves the model sheet criteria before structuring.

## 3D Model Structuring

Split the asset into modeling decisions:

- part separation list
- mesh processing elements
- texture/normal-map processing elements
- moving parts
- fixed parts
- rigging candidates
- physics candidates

Pass criteria:

- modeling work units are clear
- rigged and non-rigged parts are separated
- avoid unnecessary polygon use

## Production Spec Lock

Use structured choices instead of requiring the user to provide complex numbers.

Quality tiers:

| Tier | Typical Use | Triangle Target | Texture Target |
| --- | --- | ---: | --- |
| Low | mobile, many NPCs, background characters | 3k-8k | 512-1K |
| Medium | general game character | 10k-30k | 1K-2K |
| High | hero, boss, high-quality asset | 40k-100k+ | 2K-4K |
| Stylized | cartoon, anime, low-poly style | 8k-40k | 1K-2K |

Lock:

- engine
- use purpose
- quality tier
- output format
- rigging level
- animation scope
- texture style and maps
- LOD level
- collision and physics scope
- export criteria

Approval gate: user approves before blockout review.

## Blockout Review

Check before high-poly, retopology, UV, bake, or texturing:

- silhouette
- proportions
- part size and location
- equipment/decorative thickness
- symmetry or intentional asymmetry
- moving-part clearance
- pivot and center-axis draft
- camera-distance readability

Output: blockout model, issue list, approved proportions and part structure.

Approval gate: user approves before detailed model production.

## 3D Model Production

Production order:

```text
Blockout approval
-> High-poly or direct modeling
-> Retopology
-> UV unwrap
-> Bake
-> Texturing
-> Material setup
-> Pre-export check
```

Pass criteria:

- model fits polygon and texture targets
- UVs and textures are connected without omissions
- no large-shape revisions remain before engine export

Pre-export check: verify mesh, UVs, textures, materials, and large-shape consistency before rigging, animation, LOD, collision, or physics are finalized. Do not treat this as the final engine export package.

## Rigging/Animation/LOD/Collision Application

Apply only what the asset purpose requires:

- rigging
- skin weights
- face rig
- extra bones
- animations
- LOD models
- collision
- physics setup

Pass criteria:

- model does not break in base pose or animations
- collision fits gameplay purpose
- LOD transitions do not damage silhouette excessively

Final export package is assembled only after this stage, because rig, animation clips, LOD groups, collision meshes, and physics notes can change export contents and engine setup.

## Engine Validation

Validate in Unity or Unreal:

- scale
- center axis
- pivot position
- material display
- missing textures
- rigging
- animation
- LOD transition
- collision
- physics
- frame performance
- camera-distance readability

Approval gate: user approves final engine validation.

## Revision Loop

Route failures by cause:

- silhouette/proportion/large shape: design lock or blockout review
- front/side/back mismatch: turnaround/model sheet
- part separation or mesh/texture decision: 3D model structuring
- polygon/texture/LOD: production spec or model production
- scale/pivot/export: production spec or export settings
- material/missing texture: texturing or material setup
- rigging/animation/physics: rigging/animation/LOD/collision application

After revision, revalidate in engine.

## Representative Scenarios

### Text-only character

Route: draft type, style, purpose, quality, rigging, and animation assumptions in `Production brief/spec draft`; create concept direction from text; lock design before final reference; require accepted final reference before model sheet; use `.fbx` by default if rigged.

Key risk: vague text can hide silhouette, material, and animation needs. Keep assumptions visible in `risks` and ask only 1-3 decisions at each gate.

### Image-based monster

Route: analyze silhouette, proportions, pose, material cues, moving parts, and deformation risks from the image; keep concept art exploratory; use design lock to resolve image ambiguity; model sheet must normalize the monster into consistent front/side/back views.

Key risk: dramatic image pose or lighting can conflict with orthographic modeling needs. Route pose or view mismatch back to `Turnaround/model sheet`.

### Static background prop

Route: mark rigging and animation `not_applicable` unless the prop has gameplay motion; use mesh for silhouette-driving shape and texture/normal maps for shallow detail; prefer `.obj` or `.glb` when production constraints allow.

Key risk: over-modeling background detail. Production spec should constrain texture size, LOD, collision, and camera-distance readability.

### Vehicle, weapon, or rigged monster

Route: identify pivot, attachment/grip points, moving mechanisms, collision volumes, rig hierarchy, physics candidates, and animation scope before production spec lock; require Technical Artist and Rigging/Animation Specialist review before blockout approval.

Key risk: gameplay behavior depends on pivot, scale, motion clearance, and export settings. Treat unclear pivot or attachment behavior as an approval point.

### Engine-validation failure routing

Route: classify the failed check, return to the earliest owning stage, mark all downstream records `stale_invalidated`, revise in sequence, then run engine validation again.

Examples: missing texture routes to material setup/model production; broken animation routes to rigging/animation/LOD/collision application; bad scale or pivot routes to production spec/export settings; wrong silhouette routes to design lock or blockout review.
