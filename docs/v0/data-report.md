# V0 data report: rung split

## Before: where the project stands at the end of V0

| File | What it shows | Your number |
|---|---|---|
| `docs/v0/conversations.jsonl` | Your parse of the raw exports | conversations: **300** |
| `docs/v0/data-report.md` | The rung split | kb / account / bug / ops: **139 / 52 / 30 / 79** (46.3% / 17.3% / 10.0% / 26.3%) |
| Your score from Step 11 | How good your agent's labels were | agreement: **88.3%** (265/300) |
| `docs/v0/heldout-ids.txt` and `ingest-set.jsonl` | The exam, locked away | **50 + 250** |
| `kb/facts.md` | The facts a human confirmed | confirmed rows: **87** |

Source: `docs/v0/conversations.jsonl` (300 conversations). Labels: `docs/v0/rungs.jsonl`.

Labelled by a Haiku 5.5 worker against the four rung definitions in `environment/README.md`. The human reviewed 15 sample labels first (10 random, 5 harder); the 15 reviewed labels were given to the worker as examples for the other 285. After the full run the human set the annual-billing rule below. Rule used: the minimum rung that fully answers the customer; staff taking part does not raise the rung on its own.

## Split

| Rung | Meaning | Count | Percent |
|---|---|---|---|
| `kb` | Past cases and docs answer it | 139 | 46.3% |
| `account` | Must look inside the customer's account or logs | 52 | 17.3% |
| `bug` | A real code fix is needed | 30 | 10.0% |
| `ops` | A person must do something: refund, extension, plan change | 79 | 26.3% |
| **Total** | | **300** | **100%** |

### By source

| Source | kb | account | bug | ops | Total |
|---|---|---|---|---|---|
| slack | 89 (59%) | 20 (13%) | 16 (11%) | 25 (17%) | 150 |
| email | 38 (38%) | 19 (19%) | 7 (7%) | 36 (36%) | 100 |
| call | 12 (24%) | 13 (26%) | 7 (14%) | 18 (36%) | 50 |

## Example questions per rung

### `kb`

- **C-0002** (slack): "open rates on the new campaign are like 12%. two prospects told me it went to spam. what do i do"  
  Why: Low opens and spam placement answered by docs: tracking off, 30/day warm-up, SPF/DKIM/DMARC, custom tracking domain.
- **C-0029** (email): "hi where is the hubspot integration. cant find it in settings. we are on starter yara"  
  Why: Native HubSpot sync is Growth and Agency only; Zapier answers it.
- **C-0048** (call): "so top right theres a purple button that says Invite member, but its greyed out, and right under the title a line says "5 of 5 seats used". we need three more people on the team and I cant invite anyone"  
  Why: Extra seats cost $25 each on Growth and can be added in Settings > Billing; docs answer.

### `account`

- **C-0049** (call): "Yes. Yesterday morning I open the app and all campaigns, they are paused. All of them, five campaigns. I did not press pause. Nobody in my team pressed, I ask them"  
  Why: Staff checked the billing log to confirm campaigns paused at zero credits; customer then topped up and resumed.
- **C-0063** (slack): "Hello, my campaign Larchpath Q3 is status Running since 5 days but no email is going. I dont understand why. Please help"  
  Why: Daily limit was set to 0 by a teammate; found in the campaign events log.
- **C-0072** (email): "hi credits went from 1900 down to 1260 in one day yesterday?? i only started one campaign and it was small. dont understand. pls check mira flint and co"  
  Why: Credit drop explained by the billing log breakdown of enrichment, invites and emails.

### `bug`

- **C-0015** (slack): "Hello, i try import csv and it say email column missing. but column is there, first one named email. i save from excel as CSV UTF-8 like in docs. what is wrong?"  
  Why: Excel UTF-8 BOM not stripped so email header was not matched; engineering shipped a strip-on-read fix.
- **C-0055** (call): "yes ok sorry yeah. my campaign. it is sending but not when it should. the sends are wrong time"  
  Why: Working-hours picker saved half-hour timezones 30 min early; fix deployed, customer must re-save.
- **C-0068** (email): "something is wrong with credits. its not working. i sent 1 email test to myself and balance dropped by 2. checked again today same thing on a different one. we are paying for this!! fix pls"  
  Why: SMTP temporary-error retry double charged credits; engineering fixed it, extra credits owed back by ops.

### `ops`

- **C-0044** (slack): "hello again. its not working, i cant open billing page. our boss Karim he leave the company. how i fix"  
  Why: Owner left the company; Tara transfers ownership after verifying the company.
- **C-0054** (email): "hi my trial it says expired or something?? its not working?? i didnt even get to try it properly. pls help"  
  Why: Trial extension granted by ops after the trial expired.
- **C-0058** (call): "yes. we stop using the tool and for GDPR we want all data deleted. I try in the settings and I get this error, I read it: "Error 403, you do not have permission to delete this workspace""  
  Why: Full data deletion when the Owner left needs ops verification and a written authorisation request.

## Two problems in one message

**77 of 300** (25.7%) conversations open with a message that raises two or more distinct problems. Each still has one rung (the one needed to resolve the main problem).

| Rung given | Count |
|---|---|
| `kb` | 33 |
| `account` | 16 |
| `bug` | 6 |
| `ops` | 22 |

Ids: C-0001, C-0003, C-0006, C-0008, C-0011, C-0014, C-0019, C-0026, C-0028, C-0030, C-0036, C-0042, C-0045, C-0052, C-0061, C-0064, C-0067, C-0074, C-0090, C-0091, C-0093, C-0094, C-0097, C-0098, C-0100, C-0101, C-0102, C-0107, C-0108, C-0112, C-0116, C-0117, C-0118, C-0119, C-0121, C-0122, C-0123, C-0127, C-0128, C-0133, C-0134, C-0137, C-0138, C-0141, C-0149, C-0159, C-0160, C-0167, C-0171, C-0174, C-0175, C-0177, C-0182, C-0184, C-0185, C-0189, C-0194, C-0195, C-0197, C-0212, C-0214, C-0217, C-0232, C-0235, C-0241, C-0244, C-0249, C-0257, C-0258, C-0261, C-0262, C-0271, C-0277, C-0281, C-0292, C-0293, C-0295

## Too vague to label

Every conversation got a best rung; none was left unlabelled. Two kinds of vagueness were counted:

| Kind | Count | Ids |
|---|---|---|
| Question alone too vague to tell the rung (e.g. "its not working"); the rest of the thread settled it | 12 | C-0071, C-0088, C-0112, C-0166, C-0181, C-0195, C-0210, C-0222, C-0250, C-0252, C-0292, C-0297 |
| Unsure even after the whole thread | 15 | C-0012, C-0028, C-0038, C-0061, C-0091, C-0100, C-0125, C-0194, C-0195, C-0210, C-0270, C-0273, C-0274, C-0292, C-0296 |
| Either of the two | 24 | |

## Notes on the labels

- Annual billing rule (human decision): if the customer only asks about annual billing, the label is `kb`; if the customer wants to be switched to annual now (or in the next day or two), the label is `ops`, because staff switch annual billing (C-0061: "you can't switch that on yourself. Tara does it for you"). Relabelled kb → ops under this rule: C-0045, C-0057, C-0096, C-0144, C-0220, C-0223. Already `ops`: C-0061, C-0273. Asking only, kept `kb`: C-0006, C-0019, C-0014 (asked prices; said at the end it would go annual, no switch requested). C-0194 also only asks about annual, but stays `ops` for its startup-discount decision.
- Staff answers conflict on credit rollover: C-0077 (rolls over) vs C-0005 (does not).
- These labels are a model's reading checked on 15 samples, not a ground truth.
