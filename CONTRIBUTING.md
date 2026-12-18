# `agentproto` Mailing List Discussion Guidelines

For **`agentproto@ietf.org`** ([archive](
https://mailarchive.ietf.org/arch/browse/agentproto))

`agentproto` (Agent Communication Protocols) is an
[IETF working group](https://datatracker.ietf.org/group/agentproto/about/)
with an [approved charter](https://datatracker.ietf.org/doc/charter-ietf-agentproto/).

This list is for humans to advance the chartered work under the agenda
managed by the working group chairs.
The responsible Area Director (AD) appoints the chairs.
Sections 1, 2 and 4 are conditions of posting.
Sections 3, 6 and 7 are advice.
These guidelines supplement IETF procedures; those procedures govern if
there is a conflict.

## 1. Scope and agenda

The chairs set and protect the agenda within the approved charter.
Posts must relate to the chartered work and respect the chairs' directions
on discussion topics and timing.
The chairs defer or redirect off-topic discussion.
For the details, see [RFC 2418](https://www.rfc-editor.org/rfc/rfc2418.html)
(BCP 25) §3.1, §3.3, and §6.1.

The charter covers agentic dialog management, a reference architecture,
and supporting use cases and requirements.
Dialog context consists of identifiers and lifecycle state, excluding
prompts and conversation memory.
The work uses existing IETF protocols and reuses security building blocks.
Read the charter for the full scope and exclusions.
Raise proposed scope changes with the chairs; expanding the scope requires
the IETF rechartering process (RFC 2418 §5).

The mailing list is the primary forum for working group discussion and
confirmation of consensus.
Bring substantive discussion and proposed decisions from meetings, GitHub,
and Slack to the list so participants can review and respond.
The chairs assess rough consensus, including unresolved technical objections;
message counts and GitHub reactions do not determine consensus.
See RFC 2418 §3.2 and §3.3.

## 2. Conduct (required)

Dispute ideas with facts and reasoned argument, not personal attacks.
This is a condition of posting, not advice.
The IETF [Note Well](https://www.ietf.org/about/note-well/) applies to
every message you send here.
It binds your posts to the IETF's conduct rules, including [RFC 7154](
https://www.rfc-editor.org/rfc/rfc7154.html) §2 (Guidelines for Conduct)
and [RFC 7776](https://www.rfc-editor.org/rfc/rfc7776.html)
(Anti-Harassment Procedures).

## 3. Etiquette (recommended)

Standard IETF guidance applies: [RFC 7154](
https://www.rfc-editor.org/rfc/rfc7154.html) §2 and [RFC 1855](
https://www.rfc-editor.org/rfc/rfc1855.html) §3.1.1.

- **Read first.** Read the archive and the relevant documents before you
post (RFC 7154 §2).
- **Be brief.** Keep messages short and on topic (RFC 1855 §3.1.1).
- **Plain text.** Send plain text only, with no HTML-only mail and no
unnecessary attachments.
- **Subject lines.** Keep them accurate, and use a new subject for a new
topic.
- **Quoting.** Quote only the lines you answer, not the whole message (RFC
1855 §3.1.1).
- **Citations.** Link the RFC, draft, or post you refer to.
- **Clear language.** Write for colleagues whose first language is not
English, and avoid slang (RFC 7154 §2).
- **Thread limits.** Let discussions end.
  Once each side has stated a position twice, take it off-list or ask the
chairs to close the thread.
  This advice limits repetition; it does not dispose of unresolved technical
objections or prevent new evidence from being considered.

## 4. AI-assisted posts (required)

1. **No automatic posting.** An AI tool or agent does not post to this list.
   A human reviews and approves every message, and is accountable for its
content.
2. **Keep text short.** Edit generated text down before you send it.
   Simplified Technical English is recommended; see section 6.
3. **Moderation.** The chairs moderate off-agenda AI threads, and say so
on-list and to the sender.
   To contest a decision, ask the chairs to explain or reverse it.
   Unresolved working group process disputes can be raised with the
   responsible AD under [RFC 2418 §3.4](https://www.rfc-editor.org/rfc/rfc2418.html#section-3.4).
   Moderation actions follow applicable IETF procedures, including the
   transition provisions in [RFC 9945 §4](https://www.rfc-editor.org/rfc/rfc9945.html#section-4)
   and its [appeals process](https://www.rfc-editor.org/rfc/rfc9945.html#section-4.1).
4. **Meta-discussion.** Do not start threads here about this policy.
   The community-wide discussion is on `ietf@ietf.org` ([archive](
https://mailarchive.ietf.org/arch/browse/ietf/)) in the thread "Dealing
with LLMs in IETF discussions".
   Moderation-policy discussion also has an official designated forum,
`mod-discuss@ietf.org` ([archive](
https://mailarchive.ietf.org/arch/browse/mod-discuss/)) for community
moderation under RFC 9945.
   Before raising it on any other list, ask that list's chairs whether the
topic is on their agenda.
   Send comments on this document to the
[`agentproto` chairs](mailto:agentproto-chairs@ietf.org).
5. **Corrections.** If the chairs flag a message in error, they will
   correct the mistake on-list.

## 5. What "slop" means

The [IETF Moderator Team's procedures][procedures] describe
[slop] as a large amount of text with no technical substance.
For example, a reply might spend hundreds of words saying only "I agree."

Judge a post by what it contributes to the discussion.
A detailed protocol analysis may need space to explain a failure case.
Using AI to write, edit or translate a message does not by itself make
the message disruptive.
Repeated accusations of AI use can themselves disrupt discussion.
Address the technical point.

Even short replies can [hinder the group's work][repetition] when they
repeat the same point and drown out other voices.
Before replying again, ask what new evidence, question or proposal you
can add.

[procedures]: https://github.com/ietf-moderators/procedures
[slop]: https://github.com/ietf-moderators/procedures/blob/main/procedures.md#handling-slop
[repetition]: https://github.com/ietf-moderators/procedures/blob/main/procedures.md#handling-behavior-that-hinders-the-work-of-the-group

## 6. Simplified Technical English (recommended)

STE is a controlled English that helps readers who are not native speakers.

- Keep sentences under 25 words.
- One idea per sentence.
- Active voice and common words.
- The same word for the same concept, every time.

The standard is a free direct download: [ASD-STE100 Issue 9](
https://www.asd-ste100.org/assets/files/ASD-STE100_ISSUE9.pdf)
Part 1 holds the writing rules and Part 2 the dictionary of approved words.
Link to it rather than reposting it, because ASD restricts reproduction.
[Wikipedia's summary](
https://en.wikipedia.org/wiki/Simplified_Technical_English) is shorter, and
is not the standard.
STE is a target here, not a conformance test.

## 7. Sustainability

Generative AI is not free.
Each prompt spends computing, energy, and those costs land on grids and
energy policy far from this list.
Delegated work is also work you stop practising, and generated text spends
every reader's attention.
Match the tool to the task: a local or offline tool can check spelling, or
summarise a thread, without a large hosted model.

## 8. Governing documents

- [AgentProto charter](https://datatracker.ietf.org/doc/charter-ietf-agentproto/):
Working group scope, deliverables, and coordination.
- [RFC 9945](https://www.rfc-editor.org/rfc/rfc9945.html) (BCP 245): IETF
Community Moderation. Its designated discussion forum is
`mod-discuss@ietf.org` ([archive](
https://mailarchive.ietf.org/arch/browse/mod-discuss/))
- [RFC 2418](https://www.rfc-editor.org/rfc/rfc2418.html) (BCP 25): Working
Group Guidelines and Procedures.
- [RFC 7154](https://www.rfc-editor.org/rfc/rfc7154.html): IETF Guidelines
for Conduct.
- [RFC 7776](https://www.rfc-editor.org/rfc/rfc7776.html): IETF
Anti-Harassment Procedures.
- [Note Well](https://www.ietf.org/about/note-well/): the notice that binds
every contribution to these rules.
