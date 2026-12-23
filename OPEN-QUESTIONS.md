# Open questions: PAI Protocol v0.1

Items marked *(proposed)* have a value in the draft that still needs a final OK.

## Data model (chapters 3–4)
- **Faster erasure from backups.** v0.1 rotates backups so that forgotten content is gone within 30 days. Per-backup keys that can be destroyed would make erasure immediate. Is that worth the extra complexity?
- **Registered slots.** v0.1 has 7. Which others do devices need on day one (for example `device.context#activity`, or a home or work place in a coarse form)?
- **Recommended subcategories.** Are the lists in §4.2 enough to prevent sprawl?
- **Content classifier.** What reference rules or model should nodes use to catch sensitive content filed in the wrong category? The conformance corpus needs one.
- **Taxonomy alignment.** Should the categories align with any external vocabulary effort, such as a W3C community group?

## Architecture and identity (chapters 2, 7)
- **Identity key compromise.** If the recovery key leaks, v0.1 has no way to rotate the identity key short of starting a new identity and pairing everything again (§7.6). Should a later version add identity-key rotation, for example a rotation statement signed by the old key that devices accept within a grace period? One candidate: a device waits 72 hours before it follows a certificate with new node keys, and the current node can cancel the switch within that time.
- **Freshness window.** A cache stops being used 7 days after the last message processed in order (§8.5). Should the owner be able to choose the window, up to the 30 days a relay keeps messages?
- **Device categories.** Is the list in §7.4 complete enough for day one?
- **Audit log retention.** *(proposed: at least 90 days, §6.7)*
- **Device Passport.** Certificate format and chain: maker root keys, how the stewards list them. Optional in v0.1; required for certification from 2027.05.
- **Multi-person memory** (households, teams). Not in v0.1.

## Inbox and relay (chapter 8)
- **Timing and network metadata.** Relays can see when an address talks to an inbox. Should a later version add cover traffic, batching delays, or relaying over an anonymity network?
- **Several relays per user.** v0.1 keeps all of a user's inboxes on one relay; only pairing drops live on the default relay (§8.7). Is federation across relays worth it later?
- **The default relay's address.** PAI will run it at `relay.painetwork.net`. The address is to be written into §2.6 before v0.1 is final. Until then, implementations take it from configuration (H18).
- **Relay operator standards.** Minimum standards for relay operators (logging, retention, audits). The foundation site lists this as a proposal.

## Write validation (chapter 9)
- **Baseline detector lists.** The exact phrase lists and patterns for the risk rules and the sensitivity classifier, in English and Chinese, are to be published with the conformance corpus (chapter 12). Should other languages be required in v0.1?

## Export and import (chapter 10)
- **`derived_from` and sensitivity on import.** An export holds each memory in the owner view, `derived_from` and `sensitivity` included (§10.1). §10.2 does not say what becomes of `derived_from`, whose ids belong to the old node. The import sets sensitivity afresh in check 4 (§9.5), and inheritance counts only listed memories the importer can read (§3.2). So a memory whose sensitivity was raised by a memory that is not in the file, for example one forgotten since (§3.5), comes back lower than it was. The Portability test expects the same sensitivity (§12.2). The reference node avoids this on a trusted import by keeping the sensitivity recorded in the file as a floor. It points `derived_from` at the new ids of memories from the same file that it has already accepted, and drops the rest. A rule like that in §10.2 would settle it.

## Remote access (Full profile)
- **Tunnel specification.** How the relay tunnels remote MCP connections to a home node without terminating TLS. v0.1 names the path but doesn't specify it.
- **Certificates for tunneled nodes.** A tunneled node needs a publicly trusted certificate that the relay cannot obtain for itself. Options: ACME DNS-01 plus Certificate Transparency monitoring by the node, and a Public Suffix List entry for the relay domain (to avoid per-domain issuance limits).
- **Authorization server.** It runs on the home node and its consent page opens through the tunnel. Token lifetimes, and refresh while the node is offline, are open. The grant made at consent time holds the ceiling and the auto-accept level (§6.8).

## Agents (chapters 5, Skill)
- **Client keys on shared machines.** A local client key in a config file can be read by other software on the same machine. Does a node need OS-level process checks?
- **Elicitation support.** Which clients support MCP elicitation, so pending memories can be confirmed inside the conversation?
- **Clients without Skill support.** Are rules in tool descriptions enough? Needs beta data.

## Versioning and conformance (chapters 11–12)
- **Maker registry.** The stewards keep it (§4.5, §11.3). Still open: who the stewards are, what a maker id looks like, how makers register through the foundation, and how disputes are handled (§11.5).
- **Behavior test harness.** The access, forgetting, inbox, pairing and portability tests (§12.2) need a harness. It should ship with the reference node and relay.
- **Full node certification.** Not possible until the tunnel is specified.
- **PAI Compatible mark.** Usage rules and trademark registration, for the foundation.

## Skill (Appendix B)
- **Saving without being asked.** The Skill tells agents to save durable facts without waiting to be asked. Beta data should show whether users want this, and how often agents save the wrong things.
- **One source crowding out others.** A principal could fill search results and the profile with plausible facts within its grant. A proposed SHOULD: no single source above half of the returned items when other sources have matches (§5.3, §5.4). Waiting for the owner's decision, with beta data to set the share.

## From the reference node
The reference node lists its questions about this spec in [`SPEC-QUESTIONS.md`](https://github.com/pai-network/pai-node/blob/main/SPEC-QUESTIONS.md), and marks there the ones the spec has settled. These are still open:
- **Sections A to G and I:** everything that list does not mark as settled, including the open parts of items it marks as settled in part. Among them:
  - C4: what "says the same thing" means;
  - C17: whether `observed_at` should be required in the owner view (§3.1), and whether tier 2 of `memory_profile` includes paths below `schedule.today` (§5.3);
  - F5: waiting proposals in backups. Their reasons, and pending forget requests, still travel in `ext` for now.
- **Section H (devices, pairing, inbox):** H18 (the default relay's address, above), H21, H22, H23, H26, H28 and H30, and the three below.
  - **H14, checking signatures on small devices.** JCS (RFC 8785) is heavy for a microcontroller, above all its number formatting. One candidate: senders transmit each signed object as the JCS of the object without `sig`, with `sig` appended as the last member, so that a device can verify over the bytes it received. Nested signed objects, such as `node_cert` inside `pair_confirm`, need a decision too. To settle before makers onboard in 2027.05, after a trial on real hardware.
  - **A wake hook for inboxes,** proposed with H11 (H11 itself is settled). The inbox owner would register a URL that the relay calls, with no content, when a message arrives. That would serve large maker clouds and phone push alike. The price is that the relay learns which service an inbox belongs to, so it must be opt-in.
  - **A check code at pairing.** Someone who sees the QR code or pairing code within its 10 minutes could race the real device. v0.1 limits this to one request per invitation, and the real device reports a used invitation. A short code that both screens show would let the owner catch the race.

## Product inputs
- **First partner device's write volume.** Expected writes per day, and in which categories. This sets write-check thresholds.

