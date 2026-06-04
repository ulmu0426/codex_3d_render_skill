# Engine Export

Use this reference when locking production specs, exporting, and validating in Unity or Unreal.

## Output Format Defaults

- Unity/Unreal character or animated asset: `.fbx`
- Web preview or simple sharing: `.glb` or `.gltf`
- Static object: `.obj`

Do not assume `.glb` or `.obj` is suitable for a rigged production character unless the user explicitly accepts the limitation.

## Shared Export Criteria

Track:

- file format
- unit scale
- center axis
- pivot position
- origin placement
- transform freeze/apply state
- material slots
- texture paths and names
- rig and animation export settings
- LOD naming and grouping
- collision naming and assignment
- physics settings or engine-side setup notes

## Pre-export Check vs Final Export Package

Pre-export check happens after model production material setup and before final rigging, animation, LOD, collision, and physics application is accepted.

Use pre-export check to verify:

- mesh integrity
- UV and texture links
- material slot intent
- polygon and texture targets
- large-shape consistency with the approved blockout and model sheet
- whether rig, LOD, collision, or physics assumptions still fit the final mesh

Do not label the pre-export check as `game_ready`, final engine export, or final engine validation.

Final engine export package is assembled only after rigging, animation, LOD, collision, and physics scope is applied or marked `not_applicable`.

Final package should include or document:

- final model file in the locked format
- referenced textures and material setup notes
- rig and skinning data when applicable
- animation clips and root-motion/in-place notes when applicable
- LOD files or groups when applicable
- collision meshes or collider setup notes
- physics setup notes or engine-side requirements
- scale, pivot, axis, and import-setting expectations

## Pivot Guidance

Confirm pivot/origin when it affects gameplay:

- character: usually ground contact center
- weapon: grip or attachment point
- vehicle: center or gameplay handling reference
- modular prop: placement snap point
- door, lever, or mechanism: hinge or rotation axis
- environment object: placement center or base

Treat pivot as a user approval point if unclear.

## Materials and Textures

Validate:

- materials render under default engine lighting
- texture maps are connected
- texture color space is appropriate
- transparent, emissive, metallic, roughness, or toon-ramp settings are intentional
- no required texture is missing

For cartoon or stylized assets, do not force every PBR map. Match the style and engine material model.

## LOD

LOD is recommended for:

- mobile assets
- many NPCs
- repeated placement props
- distant background elements

LOD is optional or case-dependent for:

- single hero character
- boss model
- cinematic-only model

Check that LOD transitions preserve silhouette and do not produce obvious popping at gameplay camera distances.

## Collision

Defaults:

- character: capsule collider
- static simple prop: box collider
- irregular static object: simple mesh collider
- gameplay-critical shape: custom collider

Confirm collision precision when it affects gameplay, navigation, cover, hit detection, or physics.

## Physics

Physics candidates:

- hair
- cloth or cloak
- skirt
- tail or wings
- dangling equipment

Confirm whether physics is engine-side setup, bone animation, or a separate simulation requirement.

## Engine Validation Checklist

Validate in Unity or Unreal:

- imports without errors
- scale is correct
- center axis is correct
- pivot is correct
- material display is correct
- textures are present
- rig works
- animations work
- LOD transitions work
- collision works
- physics works
- frame performance is acceptable
- silhouette and colors read at gameplay camera distance

Never mark the asset `game_ready` before this validation passes.
