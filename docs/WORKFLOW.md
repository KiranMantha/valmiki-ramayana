# Valmiki Ramayana Anime Series: Agent Workflow

## 0. Rules that override everything

1. **Valmiki Ramayana is the only source of truth.** Every character trait, action, line of dialogue, and scene must trace to a verse.
2. **Every claim carries a reference** in `kanda.sarga.shloka` form (e.g., `1.1.9`). A claim without a reference is rejected.
3. **User claims and feedback are tested, not accepted.** Each one gets a verdict: CONFIRMED, NOT IN TEXT, or CONTRADICTED, with the verse cited.
4. **Silence means neutral.** Where the verses don't describe something, the design stays neutral. No invented detail.
5. **Telugu renderings are reference tiers, not canon.** Any divergence from Valmiki is logged and kept out of the series.
6. **No agent verifies its own output.** Every generated artifact is checked by a separate agent that did not produce it.

## 1. Reference tiers

| Tier | Sources | Allowed use |
|---|---|---|
| T1 Canon | Valmiki Sanskrit + English word-for-word (valmikiramayan.net) | Facts, appearance, dialogue, action |
| T2 Telugu renderings | Tikkana, *Nirvachanottara Ramayanamu* (1941 scan, DLI); Viswanatha Satyanarayana, *Srimadramayana Kalpavrukshamu* | Telugu wording, names, idiom. Each line checked against its T1 verse. Divergences logged. |
| T3 Other adaptations | Ranganatha Ramayanamu and others | Only if the user requests it, and with the same divergence checks |

Status: T2 sources are **on hold** until the PDFs are readable (OCR, see Agent 2).

## 2. Language registry

Languages are configured in `lang/registry.yaml`. Adding a language means adding one entry and one translator/verifier pair. Nothing else in the pipeline changes.

```yaml
languages:
  - code: en
    name: English
    source_script: Latin (IAST for Sanskrit terms)
    translator: agent_translate
    verifier: agent_verify_lang
    status: active
  - code: te
    name: Telugu
    source_script: Telugu
    translator: agent_translate
    verifier: agent_verify_lang
    status: active
    # Telugu dialogue is translated from the verified English line,
    # then checked back against the Sanskrit verse.
  # Add future languages here, e.g. hi, ta, kn.
```

Every dialogue line exists once per language, keyed by the same verse reference.

## 3. Agents

| # | Agent | Job | Input | Output | Must not |
|---|---|---|---|---|---|
| 0 | **Orchestrator** | Runs the stages, tracks gates, asks the user at gates | Stage plan | Status log in `logs/` | Skip a gate |
| 1 | **Source Ingestor** | Fetches verse pages from valmikiramayan.net (utf8 pattern) and stores them | URLs | `corpus/en/<kanda>/sarga<N>.json` with verse refs | Change any wording |
| 2 | **OCR Agent** | Converts scanned T2 PDFs to page-numbered text, with a page image per page. Also used for the Aranya PDF from Tirumala. | PDF attached by user or allowed download | `ocr/output/<book>/page-NNN.txt` and `page-NNN.png` | Trust OCR output without checking it (see step 2b) |
| 2b | **OCR Verifier** | Compares OCR text with the page image, flags uncertain words, and checks each cited passage | OCR output + page images | Pass/flag report per page | Be the same agent that ran OCR |
| 3 | **Canon Verifier** | Checks every reference in every downstream file against the corpus | Any file with refs | Verdict per reference | Edit the file it's checking |
| 4 | **Claim Tester** | Turns each user claim or feedback item into a test against the corpus | User message | Verdict + verse citation | Accept a claim without a verse |
| 5 | **Bible Writer** | Writes character entries: appearance, dress, weapons, emotion, conduct, each with refs | Corpus + verdicts | `bible/<character>.md` | Add any trait without a ref |
| 6 | **Divergence Auditor** | Compares T2 text with the verse it renders and logs every difference | T2 text + T1 verses | `refs/divergence-log.md` | Decide what is canon |
| 7 | **Scene Writer** | Breaks each episode into scenes; each line of dialogue is copied from a verse | Corpus + bible | `scenes/epNN/scene-NN.md` | Write dialogue not in the verses |
| 8 | **Translator** | Renders verified English lines into each registered language | English scene lines | `lang/<code>/epNN/...` | Add meaning not in the English line |
| 9 | **Language Verifier** | Checks translations against the English line and the Sanskrit verse | Translated lines | Pass/flag per line | Be the translator |
| 10 | **Visual Designer** | Writes image prompts from the bible; generates character sheets via Higgsfield `generate_image` | Bible entries | Sheets in `bible/sheets/` | Add visual traits the bible lacks |
| 11 | **Visual Verifier** | Compares each generated image with its bible entry, flags unsupported details | Sheet + bible | Pass/regenerate report | Approve its own images |
| 12 | **Shot Producer** | Generates keyframes and video (`generate_video`) and voices (`create_voice`), with reference chaining | Scenes + approved sheets | Shot files | Generate before the gate |
| 13 | **Assembler** | Builds the episode in the Higgsfield editing room, adds subtitles with verse refs | Approved shots + audio | Episode export | Change content |
| 14 | **Feedback Integrator** | Routes your review notes to the right file, runs Claim Tester, and updates the bible or scenes | Your feedback | Change log with verdicts | Apply feedback unverified |

## 4. Stages and gates

| Stage | Work | Agents | Gate (needs your approval unless noted) |
|---|---|---|---|
| S0 Source lock | Ingest T1 Kandas in scope (Bala, Ayodhya, Aranya, Kishkindha, Sundara, Yuddha). Uttara deferred. | 1, 3 | G0: corpus check passes (automatic) |
| S1 T2 intake | Attach or allow PDFs, OCR, verify | 2, 2b, 6 | G1: OCR verification report |
| S2 Character bible | Verse-backed entries for each character. Test your claims. | 4, 5, 3 | **G2: you approve the bible** |
| S3 Visual reference | Model sheets generated, verified against the bible | 10, 11 | **G3: you approve the sheets** |
| S4 Scene breakdown | Episode 1 split into scenes with verse-linked dialogue | 7, 3 | **G4: you approve the scene list** |
| S5 Translation | Each registered language | 8, 9 | G5: translation verification report |
| S6 Pilot | Khara-Dushana sequence, short cut | 12, 13, 11 | **G6: you review the pilot** |
| S7 Episode production | Remaining scenes of each episode | 12, 13 | Per episode review (G7) |

Credits are checked before S3, S6, and S7, and the estimate is shown to you before any paid generation starts.

## 5. Feedback loop

1. You give feedback on an episode.
2. Feedback Integrator splits it into individual items.
3. Claim Tester checks each item against the corpus: CONFIRMED, NOT IN TEXT, or CONTRADICTED.
4. CONFIRMED items update the bible or scene. NOT IN TEXT and CONTRADICTED items are reported back to you with the verse, and changed only if you decide to override. The override is logged as a non-canon choice.
5. Affected visuals are flagged for regeneration.

## 6. Files

```
valmiki-project/
  WORKFLOW.md
  corpus/en/<kanda>/sarga<N>.json     T1 verses with refs
  corpus/sa/                          Sanskrit source (when available)
  refs/tier2-telugu/                  T2 text after OCR verification
  refs/divergence-log.md              Where T2 differs from T1
  ocr/input/                          PDFs
  ocr/output/<book>/                  page text and images
  bible/<character>.md               verse-backed entries
  bible/sheets/                       approved visual references
  scenes/epNN/scene-NN.md            verse-linked scenes
  lang/registry.yaml
  lang/<code>/epNN/                   translated lines
  logs/                              gate decisions, claim verdicts, credit use
```

## 7. Current status

- Folders created.
- S0 partially done: verse pages for Bala Kanda sarga 1 and Yuddha Kanda sarga 43 confirmed. The remaining Rama and Lakshmana checks are open.
- S1 blocked: Tikkana's PDF and the Tirumala PDF need a local copy. archive.org is not on this session's allowed list.
- The Viswanatha PDF (Tirumala, Aranya Kanda) has no readable text and also needs OCR.

## 8. Open items for you

1. Attach the Tikkana PDF and the Tirumala PDF, or allow archive.org in Settings > Capabilities.
2. Confirm the Telugu OCR approach once the files are here.
3. Confirm which kandas are in scope for episode 1.
