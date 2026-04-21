# Examples

## Example Prompt 1

```text
Convert `agent-policy.json` to Claude Code permissions.
```

## Example Prompt 2

```text
Please convert this APoP policy JSON into a Claude Code `permissions` draft and explain any downgrade.
```

## Example Input

```json
{
  "version": "1.0",
  "agent": "default",
  "statements": [
    {
      "effect": "Allow",
      "action": ["file:read"],
      "resource": ["src/**"]
    }
  ]
}
```

## Example Output

```json
{
  "permissions": {
    "allow": ["Read(src/**)"],
    "deny": [],
    "ask": []
  }
}
```

## Manual Review Checklist

- Is the JSON shape valid?
- Are only `allow`, `deny`, and `ask` used?
- Was any `condition` silently dropped?
- Was a high-risk action downgraded appropriately?
- Did the agent explicitly remind the user to review the result?
