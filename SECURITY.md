# Security

PAI holds people's memory. A flaw in the protocol can affect every node that follows it, so we treat security problems in this specification as urgent.

## Reporting a vulnerability

Please report it privately, not in a public issue:

1. Open the **Security** tab of this repository.
2. Choose **Report a vulnerability**.
3. Describe the problem.

Only the maintainers can see the report.

A useful report says:

- which section of `spec/pai-spec-0.1.md`, which schema or which tool definition is affected;
- what an attacker can do when a node, device or relay follows the specification exactly, and what they need first (a paired device, a client key, control of a relay, a crafted memory ...);
- a scenario or message sequence that shows it.

We will confirm that we received it, keep you informed while we work on a change to the specification, and credit you when the change is published, unless you would rather not be named.

## What is in scope

- The specification: the memory object, categories and sensitivity, the six MCP tools, grants, identity and pairing, the encrypted inbox and relay, write validation, export and backups.
- The JSON Schemas, the tool definitions, the standard Skill and the conformance data in this repository.

Bugs in a particular implementation belong to that implementation. For the reference home node, relay and device SDKs, report to the [pai-node repository](https://github.com/pai-network/pai-node). If you are not sure, report it here.

## Versions

PAI Protocol 0.1 is a draft. Changes go into the `main` branch and are recorded in the specification's change process (§11.5).
