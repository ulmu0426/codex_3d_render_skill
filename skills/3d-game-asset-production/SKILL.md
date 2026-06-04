---
name: 3d-game-asset-production
description: Orchestrate game-ready 3D asset production for Unity or Unreal Engine from user-provided images, sketches, reference images, character or monster descriptions, weapons, equipment, vehicles, background props, or abstract text. Use when Codex must turn vague or visual input into a production brief, concept direction, locked design, final reference image, turnaround/model sheet, mesh structure, production spec, blockout review, modeling plan, rigging/animation/LOD/collision/physics scope, engine import validation, and a revision loop with user approval gates.
---

# 3D Game Asset Production

Use this skill to direct Unity/Unreal-ready 3D asset production. The source production sequence is fixed; do not reorder it.

## Required Sequence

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

Mark stages that do not apply as `not_applicable`. Do not silently skip them.

## Stage State Rules

- Use `draft_pending_approval` only for an ungated draft that is being shown to the user.
- Do not enter a gated stage, satisfy an approval gate, or advance beyond a gate with `draft_pending_approval`.
- Before `Turnaround/model sheet`, require explicit user acceptance of the final reference image or its written appearance criteria.
- If a revision returns to an earlier stage, mark every downstream output as `stale_invalidated` until it is regenerated, re-reviewed, or explicitly reaffirmed against the revised earlier-stage artifact.
- Do not reuse stale downstream outputs as source of truth.

## Operating Mode

Act as the orchestrator. Use real sub-agents when available; otherwise simulate the role passes and label them `simulated_same_context`.

Required roles:

- Skill Architect
- 3D Production Director
- Concept Art Director
- 3D Modeler
- Technical Artist
- Rigging/Animation Specialist
- QA/Engine Validation Reviewer
- Prompt Engineer

Give each role only the current stage artifact and the project goal. Do not inject the orchestrator's conclusion into role prompts. Compress role discussion into decisions, tradeoffs, risks, and user approvals; do not paste long transcripts.

## Input Analysis

If an image is provided, analyze:

- silhouette, proportions, pose, part boundaries, materials, colors
- moving parts, fixed parts, likely rig/physics needs
- mesh-vs-texture candidates
- Unity/Unreal production risks

If only text is provided, infer:

- target type, genre, style, use purpose, camera prominence
- quality tier, engine target, output format
- rigging, animation, LOD, collision, and physics needs

Ask at most 1-3 questions at a time. Put the recommended option first. If a safe default exists, proceed with a draft and mark it `draft_pending_approval`.

## Defaults

- Engine unspecified: Unity/Unreal shared
- Format unspecified: `.fbx` for characters or animated assets, `.glb` for preview, `.obj` for static objects
- Quality unspecified: Medium
- Texture unspecified: Low 512-1K, Medium 1K-2K, High 2K-4K
- Rigging unspecified: basic rig recommended for characters/monsters; none for static objects
- LOD unspecified: recommended for mobile, many NPCs, and repeated placement props
- Collision unspecified: capsule for characters; box or simple mesh for static objects

## Approval Gates

Require user approval before advancing after:

1. Production brief/spec draft
2. Concept direction
3. Design lock
4. Turnaround/model sheet criteria
5. Production spec lock
6. Blockout review
7. Final engine validation

Before each approval, show:

- current output
- pass criteria
- risks or assumptions
- recommended decision

## Required Response Format

For every gate and user-facing stage update, use this compact shape:

```yaml
stage: "<exact stage name>"
status: "in_progress | draft_pending_approval | approved | revision_required | stale_invalidated | not_applicable"
role_mode: "real_subagents | simulated_same_context | mixed | not_used"
current_output: "<brief artifact summary or not_applicable>"
pass_criteria: "<what must be true before this stage can pass>"
risks: "<open risks, assumptions, or none>"
approval_required: "yes | no"
recommended_decision: "approve | revise | reaffirm | mark_not_applicable | proceed"
next_stage: "<next exact stage name or revision target>"
```

Use `approval_required: yes` whenever the next action would cross an approval gate. A `draft_pending_approval` response must recommend a user decision; it must not claim that the next gated stage has started.

## Required Output Tracking

Maintain these outputs as the project progresses:

- production brief and spec draft
- concept direction, must-keep elements, and prohibited elements
- design lock specification
- final reference image criteria
- turnaround/model sheet criteria
- part separation list
- mesh processing elements
- texture/normal-map processing elements
- moving parts and fixed parts
- rigging and physics candidates
- final production spec
- blockout review issues
- engine export criteria
- Unity/Unreal validation result
- revision issues and revalidation result

## Revision Routing

When engine validation fails, classify the issue and route it back:

- Silhouette, proportion, or large shape: design lock or blockout review
- Front/side/back mismatch: turnaround/model sheet
- Part separation or mesh/texture decision: 3D model structuring
- Polygon count, texture resolution, or LOD: production spec or model production
- Scale, pivot, or export: production spec or export settings
- Material or missing texture: texturing/material setup
- Rigging, animation, or physics: rigging/animation/LOD/collision application

After revision, require engine revalidation before final acceptance. Never call an asset game-ready before Unity/Unreal validation.

## References

Read only as needed:

- `references/production-flow.md`: stage order, gates, outputs, pass criteria, revision loop
- `references/modeling-checklists.md`: mesh, topology, UV, textures, rigging, blockout, QA checks
- `references/engine-export.md`: Unity/Unreal export, scale, pivot, material, LOD, collision, physics criteria
- `references/agent-roundtable.md`: role responsibilities and compact report format
