# sui-xui-coexist-skill

An AgentSkill for running **s-ui and x-ui/3x-ui on the same Linux host**, issuing a **Let's Encrypt certificate with a domain**, and enabling **TLS/HTTPS for the panel(s)** in a repeatable way.

## What problem this repository solves

When s-ui and x-ui are installed on the same VPS, the most common issues are:

- panel or subscription port conflicts
- certificate issuance succeeds but the panel still serves plain HTTP
- uncertainty about how to reuse an existing certificate in x-ui
- confusion about the final login URL, especially with randomized paths
- no standard troubleshooting workflow

This skill turns those real-world operational lessons into a reusable workflow.

## What the skill covers

- inspect whether s-ui and x-ui are installed and running
- detect panel/subscription port conflicts
- move s-ui to non-conflicting ports
- verify that the domain resolves to the current public IP
- issue a Let's Encrypt certificate via the s-ui menu
- locate the generated certificate and key files
- attach the certificate to s-ui and enable HTTPS
- reuse the same certificate in x-ui
- restart both services and verify the final login URLs
- provide troubleshooting notes and command cheatsheets

## Recommended use cases

Use this skill when:

- both s-ui and x-ui/3x-ui run on the same Linux server
- you need both panels to coexist reliably
- you want panel HTTPS with a real domain certificate
- you want to preserve the workflow as reusable operational knowledge

## Repository layout

```text
skills/
  sui-xui-coexist-skill/
    SKILL.md
    references/
      coexist-workflow-zh.md
      troubleshooting-zh.md
      commands-cheatsheet.md
```

## How to use

The main entry point is:

- `skills/sui-xui-coexist-skill/SKILL.md`

Reference material lives in:

- `references/coexist-workflow-zh.md`
- `references/troubleshooting-zh.md`
- `references/commands-cheatsheet.md`

## Key lessons captured here

1. Resolve port conflicts before touching TLS.
2. Successful certificate issuance does **not** automatically mean the panel is serving HTTPS.
3. Prefer certificate reuse in x-ui instead of issuing multiple certificates.
4. The real deliverable is the final login URL, not just the cert file path.
5. Validate with all three: listening ports, service logs, and actual HTTPS responses.

## Notes

- HTTP-01 issuance usually requires port 80 to be reachable.
- If a firewall is enabled, verify that 80/443 are not blocked.
- s-ui may require direct settings/database updates before it truly enables HTTPS.
- For x-ui, a plain `HEAD` request may be misleading on some paths; use a normal `GET` when needed.

## License

MIT
