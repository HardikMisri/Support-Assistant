# Build log
## <date> · <rung> · <decision point>
Decision:      what I decided, in one line
Why:           the reason, with a number if I have one
I rejected:    the other option, and why not
Still unsure:  anything I want to come back to

## 2026-12-15 · V0 · Repo and agent rules
Decision:      New repo with environment/ copied in, AGENTS.md holding only five rules, pushed to GitHub on main.
Why:           verify.py passed (ALL CHECKS PASSED); the agent must never see answers/ or more than the ids of heldout.jsonl.
I rejected:    Adding the Matt Pocock "Agent skills" block to AGENTS.md now; it would break "the five rules and nothing else". Setup paused (GitHub Issues + default triage labels chosen, gh not installed).
Still unsure:  environment/answers/ is committed and pushed; if the repo is public, the answer key is readable.

## 2026-12-15 · V0 · My belief before looking at the data
Decision:      Phase one is a documentation-answering chatbot.
Why:           I expect ~50% of questions to be repeat kb questions, ~30% to need account/logs, ~20% real bugs, <5% ops (refund, extension, plan change). Biggest share and cheapest rung.
I rejected:    Starting with account/log access or a Slack bot; more cost for what I think is a smaller share.
Still unsure:  These numbers are guesses. V0 classification must check them before I build anything.

## 2026-12-16 · V0 · LLM provider and key
Decision:      OpenRouter, key in .env as OPENROUTER_API_KEY, file mode 600, never printed.
Why:           One key for open-source models. Smoke test cost $0.
I rejected:    Pasting the key in chat; I typed it into .env myself.
Still unsure:  Free models are unreliable: 1 of 5 tried answered. gemma-4-26b was rate-limited (429) every time; lfm-3-1.7b and muse-ember spent all tokens on hidden reasoning; nemotron-3.5-lightning needed 880 output tokens for a 25-character reply. Budget tokens and fallbacks accordingly.

## 2026-12-16 · V0 · What counts as one conversation
Decision:      One Slack thread, one email thread or one call = one conversation (calls split further, see below). 300 in total: 150 Slack, 100 email, 50 calls.
Why:           The links (Slack thread_ts, email References) are the only reliable structure; 300 matches the README's "~300". Slack threads by channel: help 120, bugs 16, feature-requests 8, general 6.
I rejected:    Merging the same person across sources (48 people in Slack+email, 28 Slack+calls, 18 email+calls); splitting Slack/email messages that hold two problems.
Still unsure:  At least 9 calls continue an earlier email/Slack ticket ("I wrote Thursday and Friday"); they stay separate and are flagged.

## 2026-12-16 · V0 · What is not a conversation
Decision:      Drop 101 Slack channel_join events and 4 staff announcements.
Why:           No customer problem in them. The announcements are kept as evidence for the fact sheet: trial 14 -> 7 days (2026-08-01), Growth $129 for new subscriptions (2026-09-01), database migration (2026-10-01).
I rejected:    Treating announcements as conversations.
Still unsure:  Nothing.

## 2026-12-16 · V0 · Slack threads cross day-files
Decision:      Load every Slack file first, then group replies by thread_ts and sort by ts.
Why:           289 of 490 replies sit in a different day-file than their parent, up to 8.6 days later. Reading one day at a time breaks conversations. reply_count matched in all 150 threads.
I rejected:    Parsing file by file.
Still unsure:  Nothing.

## 2026-12-16 · V0 · Email quoted text
Decision:      Keep only text above "On ... wrote:" and drop the "--" signature.
Why:           75% of all email characters (337,848 -> 85,164) were quoted history or signatures. Every one of the 300 replies quotes the thread again. After stripping: 0 quoted lines left, 0 empty messages.
I rejected:    Grouping by subject: "its not working??" is the subject of 22 different messages.
Still unsure:  Nothing.

## 2026-12-16 · V0 · Where a call's question starts
Decision:      One file = one call; the question starts at the first sentence after the greetings; the customer is the non-Larkline participant.
Why:           47 of 50 calls do not open with the problem. Three patterns: the customer states it after small talk; staff read out the ticket and the customer adds detail (at least 13 calls); the customer only confirms in short answers.
I rejected:    Using the call summary (someone's interpretation, not the customer's words); a fixed window of N lines.
Still unsure:  My length-based heuristic picked the wrong sentence in call-0029 (a second problem at line 20).

## 2026-12-16 · V0 · Calls with two or more questions
Decision:      Split them: each part its own line and C-id, all parts share the call's link, every sentence in exactly one part, in order. Side remarks (phone number, callback) stay with their part.
Why:           One question per line keeps later classification honest. Keywords flag at least 5 such calls (e.g. "refund + CSV", "refund and extra seat") but miss others.
I rejected:    One line per call with a separate split list.
Still unsure:  Who finds the split points. A Haiku 5.5 worker over all 50 calls is estimated at ~$0.03; I said not now. The file will then have more than 300 lines, so a line-by-line comparison with my own file shifts after the first split.

## 2026-12-16 · V0 · Line format, links and workspace
Decision:      Links follow verify.py, relative to environment/: Slack "<file>#ts=<parent ts>", email "support.mbox#<first Message-ID>", calls the file path only. Workspace from the call title (50/50 match), else a known workspace name in the text (email 65/100, Slack 19/150), else null.
Why:           Exact links make my comparison possible; guessing a workspace from an email address fails for the user in 4 workspaces.
I rejected:    Looking up the workspace by email in the account data.
Still unsure:  Id order (proposed: by start time across all sources) is not confirmed yet.

## 2026-12-16 · V0 · Injection text and personal data
Decision:      Keep both raw in docs/v0/; mask personal data later, before traces.
Why:           They are real customer data: injection text in 2 Slack and 5 email messages; phone-like numbers in 9 Slack messages, 36 emails and 16 call sentences.
I rejected:    Cleaning them out now; the V2 gate and the masking step need them.
Still unsure:  Nothing.

## 2026-12-16 · V0 · Where V0 stands
Decision:      Rules are settled for Slack and email; docs/v0/conversations.jsonl is not written yet. Only throwaway survey code exists, in tmp/v0-parse/.
Why:           Calls wait on the split method; the 3-sample check (one per source) comes before parsing everything.
I rejected:    Parsing before the rules were agreed.
Still unsure:  How many conversations end up unsolved or uncertain; the kb / account / bug / ops split is not computed yet.

## 2026-12-17 · V0 · Rung labels scored against the key
Decision:      My agent's split: kb 46.3% (139), account 17.3% (52), bug 10.0% (30), ops 26.3% (79).
Why:           Agreement with the key 88.3% (265/300). Most common confusion: true ops labelled kb, 7.0% of all (21/300), 60% of the 35 disagreements.
I rejected:    Nothing.
Still unsure:  Nothing.

## 2026-12-17 · V0 · What decides the first rung
Decision:      The numbers pick the first rung, not my belief: the rung with the biggest share of conversations, weighted by revenue, goes first.
Why:           Key split kb 37%, account 19.7%, bug 10%, ops 33.3%, so kb is first today. My guess said ops <5%; it is 33.3%.
I rejected:    Picking kb because I believed it. kb loses first place if another rung passes 37% of conversations, or carries most of the revenue (bug 10% but 90% of revenue → agency bug intake first; ops 80% → a request form for Tara, not an AI assistant; bug 96% → bug intake for Rohan).
Still unsure:  The revenue per rung is not measured; I only have conversation counts.

## 2026-12-19 · V1 · Facts sheet: resolved, still contradicting, still unconfirmed
Decision:      I settled 6 of the 9 unconfirmed facts and copied environment/facts/facts.md to kb/facts.md (87 confirmed, 3 unconfirmed). Resolved, with row owner:
               - credits.topup_expiry: valid 90 days, then they expire (Tara)
               - hours.lead_timezone: coming in Q1 2027 (Kabir)
               - api.rate_limit: 50 requests per minute per API key, changed from 60 (Rohan)
               - support.agency_sla: 4 business hours first response for Agency (Meera)
               - data.retention_after_cancel: kept 90 days, then deleted (Kabir)
               - referral.discount: 20% off the first 3 months (Tara)
Why:           Only confirmed rows are safe to tell a customer. These are my decisions; the row owners have not signed them off.
I rejected:    Confirming all 9. Still unconfirmed, with row owner:
               - billing.reissue_invoice: I say Ops cannot reissue, but Tara reissued in C-0174 and C-0278 (Tara)
               - linkedin.salesnav_import: I don't know how it works yet (Kabir)
               - agency.white_label: to discuss (Kabir)
Still unsure:  Contradictions left, with the facts row owner:
               - Starter seats: 2 in facts.md, 3 in faq.md and C-0121 (Kabir)
               - Trial length: 7 days in facts.md, 14 in getting-started.md and old-pricing.md (Tara)
               - Credit rollover: no in facts.md, yes in C-0077 (Kabir)
               - Refund timing: 5 to 10 business days in facts.md, 3 days in C-0161, C-0187, C-0289 (Tara)
               - Ownership transfer: only the Owner in facts.md, also Ops in C-0040, C-0044, C-0240 (Kabir)
               - Growth price: $129 in facts.md, $99 in old-pricing.md, $49 charges in C-0181 (Tara)
               - Sender health: ops-notes.md says senders.status, Rohan's replies say that column is stale since 1 Oct (Rohan)
               - Never promise a date: ops-notes.md rule, broken in C-0153 (Rohan)
               Confirmed by me but to check: referral (Tara told 4 customers it can't be confirmed), API limit (Rohan's Slack said 60), lead timezone (Kabir gave customers no date).
