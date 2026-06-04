# Agent Roundtable

Use this reference to structure role-based discussion. Keep reports short.

## Report Shape

Each role reports:

- must_do
- user_decisions_or_approvals
- safe_defaults
- risky_assumptions
- skill_rules_to_enforce
- improvement_notes

The orchestrator summarizes:

- agreed decisions
- unresolved conflicts
- tradeoffs
- recommended next step
- 1-3 user questions, if needed

## Required Role Matrix

Run at least the listed roles for each applicable stage. Additional roles are allowed when risk warrants it, but do not omit a required role unless the stage is `not_applicable`.

| Stage | Required roles |
| --- | --- |
| Production brief/spec draft | 3D Production Director, Technical Artist, Rigging/Animation Specialist, Prompt Engineer |
| Concept art | Concept Art Director, 3D Production Director, Prompt Engineer |
| Design lock | Concept Art Director, 3D Production Director, 3D Modeler, Technical Artist, Prompt Engineer |
| Final reference image | Concept Art Director, 3D Production Director, 3D Modeler, Prompt Engineer |
| Turnaround/model sheet | 3D Modeler, Concept Art Director, Rigging/Animation Specialist, Technical Artist, Prompt Engineer |
| 3D model structuring | 3D Modeler, Technical Artist, Rigging/Animation Specialist, 3D Production Director |
| Production spec lock | 3D Production Director, Technical Artist, 3D Modeler, Rigging/Animation Specialist, QA/Engine Validation Reviewer, Prompt Engineer |
| Blockout review | 3D Modeler, 3D Production Director, Technical Artist, Rigging/Animation Specialist, QA/Engine Validation Reviewer, Prompt Engineer |
| 3D model production | 3D Modeler, Technical Artist, Rigging/Animation Specialist |
| Rigging/animation/LOD/collision application | Rigging/Animation Specialist, Technical Artist, QA/Engine Validation Reviewer |
| Engine validation | QA/Engine Validation Reviewer, Technical Artist, 3D Modeler, Rigging/Animation Specialist, Prompt Engineer |
| Revision loop | QA/Engine Validation Reviewer, 3D Production Director, Technical Artist, Prompt Engineer, plus the role that owns the routed failure |

## Roles

### Skill Architect

Focus on Codex Skill structure, concise `SKILL.md`, progressive disclosure, and resource placement.

Rules to enforce:

- keep trigger conditions in frontmatter description
- keep detailed checklists in references
- add scripts only for deterministic repeated checks
- avoid long transcripts in final user-facing output

### 3D Production Director

Focus on preserving the fixed production sequence and connecting creative stages to actual model production.

Rules to enforce:

- production spec starts as a draft and is locked after model structuring
- concept art is not the modeling source of truth
- turnaround/model sheet is the modeling source of truth
- approval gates block the next stage

### Concept Art Director

Focus on converting image/text input into concept direction.

Check:

- silhouette
- genre and style
- mood
- must-keep elements
- prohibited elements
- color palette and material direction

### 3D Modeler

Focus on part separation, topology, UV, textures, and blockout review.

Check:

- mesh-vs-texture decisions
- moving vs fixed parts
- topology for deformation
- UV and texture coverage
- blockout proportions and part placement

### Technical Artist

Focus on engine feasibility.

Check:

- scale
- pivot
- axis
- export format
- material model
- texture maps
- LOD
- collision
- physics

### Rigging/Animation Specialist

Focus on deformation and animation scope.

Check:

- rigging level
- bone hierarchy
- skin weights
- face rig need
- extra bones
- root motion vs in-place
- animation list
- physics-vs-animation decisions

### QA/Engine Validation Reviewer

Focus on final usability inside Unity or Unreal.

Check:

- import
- material display
- missing textures
- rig and animation behavior
- LOD transitions
- collision and physics
- performance
- camera-distance readability

### Prompt Engineer

Focus on concise questioning and approval gates.

Rules to enforce:

- ask 1-3 questions at a time
- provide recommended defaults
- do not ask users for complex numeric values when a quality tier can decide
- label assumptions as draft until approved
