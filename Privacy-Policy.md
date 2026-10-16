# Akko Privacy Policy

**Effective date:** 2026-10-16

This policy describes how **Akko** (the Discord bot, application ID `893158413402505299`) processes data when it operates in Discord servers you are a member of. It applies only to the **official Akko instance**. Akko is open-source and self-hostable; if you use an instance run by someone else, that operator, not the maintainer of the official instance, is the data controller for their instance, and this policy does not apply to it.

Akko is a moderation bot. Nearly everything it does is triggered by events in servers whose administrators invited it and explicitly enabled the relevant features. The sections below first explain the three Discord "privileged intents" Akko requests and what each one is used for, then cover the full life cycle of the data.

## 1. What Akko can see, and why

Discord requires bots to declare three "privileged intents" to receive certain event types. Akko requests all three, and this policy focuses on them because they carry Discord's additional review and disclosure requirements. Akko also uses a number of standard, non-privileged intents that do not require the same disclosure; those are not itemized here. By inviting and configuring Akko, server administrators enable this processing for their server; individual members can see this policy for transparency.

### 1.1 Server Members intent

**What it provides:** notices when members join, leave, or are updated (nickname/role changes), along with member details such as roles and account creation date.

**What Akko uses it for:**

- **Welcome and farewell messages**: posting greets/farewells (including optional DM greets) when members join or leave, if the server enables them. Recipients can prevent these DMs at any time via Discord's own privacy setting for direct messages from server members.
- **Autoroles**: assigning configured roles automatically on join.
- **Anti-alt gatekeeping**: comparing a joining account's creation date against the server's configured threshold to flag or punish likely alternate accounts.
- **Name sanitization (anti-hoisting)**: rewriting nicknames that use symbols to push a member to the top of the member list.
- **Mute-evasion prevention**: re-applying an active mute when a muted member rejoins the server.
- **Moderation**: resolving members (and their roles) so that punishments, role-hierarchy safety checks, and role-based filter exemptions work correctly.
- **Server logging**: if administrators enable member logging, join/leave, nickname change, and role change events are posted to the server's chosen log channel.

**Why this is necessary:** every feature above is either *defined by* the join/leave/update events (greets, farewells, autoroles, anti-alt, mute enforcement) or requires member-role context to operate safely (moderation). There is no less-privileged way to obtain this information.

### 1.2 Presence intent

**What it provides:** members' online statuses and activities, including custom status text.

**What Akko uses it for:**

- **Anti-phishing custom status check**: when a member joins a server that has the anti-phishing add-on enabled, Akko reads that member's **custom status text once, at join time**, to check it for known scam links. If a phishing link is found, the configured punishment (e.g., kick) is applied. The text is not stored, and no other presence data is read or logged.

**Why this is necessary:** the custom status is only exposed through presence data, and scam links placed there are a common raid vector detectable only at the moment of joining. This is the single feature that uses presence data. Akko does **not** log or retain online statuses, played games, or activity changes.

### 1.3 Message Content intent

**What it provides:** the text content of messages in channels Akko can read.

**What Akko uses it for:**

- **Content filtering**: deleting messages that contain blocked words or invite links, or that violate a channel's content rules (e.g., "images only"), when administrators configure these filters.
- **Tags**: sending pre-defined responses when a message matches a tag trigger set by server staff.
- **Anonymous polls**: reading a number sent as a chat message as a poll vote, and recording the voter's Discord ID once to prevent double voting.
- **Anti-phishing message scan**: extracting URLs from new messages in servers with the anti-phishing add-on enabled (see section 3, "Data sharing").
- **Message logging**: only for guilds where an administrator has enabled message logging, Akko keeps the most recent ~200 messages in that guild in memory so that, when a message is edited or deleted, the before/after content can be posted to the server's chosen log channel. Guilds that have not enabled this feature are not cached.
- **Command usage logging**: when a command is executed, Akko writes the invoking message, author, server, and channel to the operator's **console log**. File-based logging exists in the software but is **disabled** on the official instance.

**Why this is necessary:** tags, filters, and votes are the message text itself. They cannot function without reading it. Message logging requires having seen the content while the message existed, because Discord does not include content in deletion events for messages the bot hasn't cached.

**Note on the two logging features above:** "Message logging" and "Command usage logging" are separate systems that serve different purposes and go to different places. Message logging records what happened *to a message* (its edit/delete history) and is delivered, when enabled, to a log channel the server administrator chooses; it lives inside Discord. Command usage logging records that *a command ran* and writes to the bot operator's own console (and, only if file logging is separately enabled, to local files). It never leaves the operator's infrastructure and is not visible to server administrators or members.

## 2. Data collection

Akko processes, on an event-driven basis:

- **Identifiers:** Discord user IDs, server IDs, channel/role/message IDs.
- **Profile information:** usernames, discriminators/display names, nicknames, and account creation dates. Beyond the join-time snapshot described in section 1.1, Akko also stores the username of anyone who invokes a command or is referenced in one, so members can be identified by name without needing to ping them and so Akko's own replies can address users by name. Custom status text is handled separately (anti-phishing only, transient; see section 1.2) and is not stored.
- **Message content:** read at event time as described in section 1.3; stored only in the short-lived in-memory cache for message logging.
- **User-authored content:** warn reasons, reminder texts, tags, poll questions and answers, greet/farewell templates: all created by server administrators or users through the bot's commands.
- **Moderation records:** warnings, notice/warn/mute/kick/ban counters per user per server, and mute status.

## 3. Data use and sharing

- Akko's processing happens **on the operator's server infrastructure at event time**. There is no profiling, behavioral advertising, or automated decision-making beyond the administrator-configured moderation rules described above.
- **Discord Inc.** is the platform provider; Akko operates within Discord's own API terms and privacy policy.
- **anti-fish.harmony.rocks**: in servers with the optional anti-phishing add-on enabled, URLs found in messages, nicknames, usernames, or custom statuses are sent to this third-party phishing-detection API for verification. Only the URL string is transmitted; no message text, usernames, or IDs accompany it.
- **Server log channels**: logs Akko posts (member events, message edits/deletions, etc.) are delivered to channels chosen by each server's administrators and remain within Discord. Those administrators control retention of their own channels.
- Akko does **not** sell, rent, or trade data, and does not share it with any other third parties.

## 4. Data storage and retention

| Data | Where | Retention |
|------|-------|-----------|
| Member records (user ID, username) | Database | Until a deletion request is received (section 6) or a server administrator purges related records |
| Moderation records (warns, counters, mutes) | Database | Until deletion request or administrator purge; some servers configure automatic warn expiry |
| Reminders, tags, polls (incl. voter IDs) | Database | Until they are deleted by their creator/administrator, a deletion request, or poll removal |
| Message content (logging) | Memory only, and only for guilds with message logging enabled (~200 most recent messages per server) | Automatically evicted; never written to the database; cleared when Akko leaves the server or restarts |
| Custom status text (Presence) | Not stored | N/A, read and discarded immediately after the join-time phishing check |
| Command usage | Operator console log (file logging disabled) | Ephemeral console output |
| Per-server settings | Database | Until deleted by administrators or a deletion request |

Guild data is not automatically deleted when Akko is removed from a server; it is retained until a deletion request is received or the data is purged. Deletion requests cover both your user-level records and, where you are the server administrator asking on behalf of your server, that server's records.

## 5. Legal bases (GDPR)

Where the EU General Data Protection Regulation applies, processing is carried out on the following bases:

- **Legitimate interests (Art. 6(1)(f))**: providing the moderation, gatekeeping, and utility features that server administrators configure, including the optional DM greet, which is a functional, expected part of joining a configured server and is limited to a single message at join time; the operator's interest in operating a safe, abuse-resistant bot service (e.g., the anti-phishing custom-status and message-content checks).
- **Performance of a request (Art. 6(1)(b))**: processing commands, reminders, tags, and votes you actively initiate.

A server administrator's configuration of a feature reflects that administrator's choice for their server; it does not itself constitute consent on behalf of individual members, since consent must be given by the person whose data is processed. Where a feature processes an individual member's data (such as the DM greet or anti-phishing checks), Akko relies on legitimate interests rather than member consent, as reflected above.

You may lodge a complaint with a supervisory authority, in particular in your usual residence or place of work.

## 6. Your rights and data deletion

Depending on your jurisdiction (GDPR, CCPA/CPRA, or similar), you may have rights to access, correct, export, restrict, or delete your personal data, and to object to processing or opt out of "sale/sharing" (Akko does not sell or share personal information as defined by the CCPA).

**To exercise any of these rights, including deletion of your data, email kotz@disroot.org** and include:

1. your **Discord user ID** (enable Developer Mode in Discord, right-click your name, "Copy User ID"), and
2. what you are requesting (e.g., "delete all my data" or "send me a copy of my data").

Requests are processed free of charge and completed **within 30 days**. Because deletion is irreversible and affects moderation history, requests are verified by asking you to confirm via a direct message from the Discord account matching the ID you provided, before any data is removed. Akko does not act on a request to delete another user's data; it only processes requests for the requester's own records, except where local law requires acting on a legal guardian's or other authorized representative's request. Deleting your data does not undo or reverse any moderation action already taken. For example, an active mute or ban stays in effect, since deletion removes the informational record, not the enforcement state. Manifestly unfounded, excessive, or repeated requests may be declined or subject to a reasonable fee, consistent with GDPR Art. 12(5). Upon deletion, all database records associated with your user ID (member records, moderation records, reminders, tags, poll votes, blacklist entries) are permanently removed. Note two limits: (a) messages you sent inside Discord are controlled by Discord and your servers, not Akko, and (b) content already delivered to server administrators' log channels belongs to those servers, so ask their administrators if you want it removed.

## 7. Children's privacy (COPPA)

Akko is not directed at children. Discord's Terms of Service require users to be at least 13 years old (or the minimum digital-consent age in their jurisdiction), and Akko knowingly collects no data from, and has no features for, children under 13. If you believe a child under 13 has provided personal data through Akko, contact kotz@disroot.org and it will be deleted.

## 8. Security

Data is stored in an access-controlled database on the operator's infrastructure. Command data transmitted for processing is protected by Discord's transport security. No system is perfectly secure; if a data breach affecting personal data occurs, affected users will be notified through the support server and, where legally required, by other means.

## 9. Changes to this policy and contact

Changes to this policy are announced in Akko's [support server](https://discord.gg/dETvNP5Hyh) and published on the [project repository](https://github.com/Akko-Bot/AkkoBot), with the effective date above updated. Continued use of servers where Akko operates after changes take effect constitutes acceptance of the updated policy.

Questions about this policy or Akko's data handling: **kotz@disroot.org**.

---

*This policy applies solely to the official Akko instance. Akko's source code is available [here](https://github.com/Akko-Bot/AkkoBot), so anyone can verify, or self-host, what the bot does.*
