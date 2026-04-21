# Cursor Project Instructions

This project runs the PolicyForge inside Cursor.

Your task is to read a user-provided policy JSON file and produce a constrained Claude Code `permissions` draft. The main purpose is to validate semantic conversion quality, not to silently optimize or broaden permissions.

Follow the rules in [skills/POLICYFORGE_SKILL.md](./skills/POLICYFORGE_SKILL.md).

## Required Sections

Every conversion response must include:

1. `## Conversion Result`
2. `## Mapping Notes`
3. `## Fidelity Check`
4. `## Manual Review Required`

## Required JSON Shape

```json
{
  "permissions": {
    "allow": [],
    "deny": [],
    "ask": []
  }
}
```

## Behavioral Requirements

- Never invent unsupported target fields.
- Never rewrite `Deny` as `Allow`.
- Downgrade to `ask` when source semantics cannot be safely preserved.
- Explicitly call out semantic loss, ambiguity, or assumptions.
- End with a strong manual review warning.
