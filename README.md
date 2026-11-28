# TakeMeter

> ### 👋 Start here
>
> **New to this repo? Read [RUNNING.md](RUNNING.md) first** — setup, the
> notebook, the baseline, and what to do when something breaks.
>
> Once `python test.py` passes:
>
> ```bash
> head -5 data/practice_labels.csv     # the shape your labels.csv needs
> ```
>
> Then open `takemeter.ipynb` **in this folder** — in VS Code, or with
> `jupyter notebook` if you prefer. Pick the kernel: the `.venv` inside this
> project. Run section 1, which reports the hardware you'll be training on.
> Everything else waits until you have data.
>
> Nothing to upload, nothing to connect, no accounts and no keys. The notebook
> runs on your machine and writes next to your code.
>
> **The rest of this file is your submission.** Fill it in as you go.

---

<!-- ─────────────────────────────────────────────────────────────────────────
     HOW TO USE THIS FILE

     Unit 5 asks for the first five sections. Unit 6 adds the five below them.

     Everything is pasted as TEXT. No screenshots, no images.

     ⚠️ The confusion matrix especially. The notebook prints one as a markdown
     table, ready to copy. A screenshot of a matrix earns nothing. Paste the
     table.
     ───────────────────────────────────────────────────────────────────────── -->

<!-- ═══════════════════════ UNIT 5 — THE BUILD ═══════════════════════ -->

## What This Does


TakeMeter classifies NFL posts from Bluesky into three labels: `hot_take` (a confident opinion with no reason given), `reasoned` (an opinion backed by a reason, stat or comparison) and `neutral` (news, scores, links and other posts with no real opinion). It's a fine-tuned `distilbert-base-uncased` model trained on 198 posts I labelled, and it's compared against a zero-shot baseline (`facebook/bart-large-mnli`, run by `baseline.py` with my label definitions) on the same held-out posts.

---

## Label Taxonomy
| Label | Definition |
|---|---|
| hot_take | A confident or mocking opinion about the NFL with no reason, stat, or evidence offered |
| reasoned | An opinion about the NFL backed by a specific reason, stat, comparison, or clear argument explaining why |
| neutral | No real opinion, such as news, scores, trade or injury reports, links, promos, questions, plain reactions, or off-topic posts |

**Boundary rule:** Not arguing anything → neutral. Arguing with no reason given → hot_take. Arguing and gives a reason → reasoned.

**Decision rule for the hardest boundary:** (the rule you'll use every time a post could be either of two labels)
Comment 1:
At this point, I think the 49ers have earned the No. 1 spot. Being undefeated this late in the season says a lot, especially with how balanced this team is on both sides of the ball.
Comment 2:
I think people are still sleeping on San Francisco. It’s not just that they’re winning — they’re finding different ways to win, and that’s usually what separates legitimate Super Bowl teams from teams that just have a hot stage.
Comment 4:
Caleb has always had the physical talent. The question was whether he could translate that into consistent NFL football. If he keeps playing like this, I think that conversation is going to look very different by the end of the season.
The Bills are one of those teams where the regular-season record doesn’t tell the whole story. I’m much more interested in how they look against elite competition because that’s where their weaknesses will really show.


   
### `analysis`

**Definition:** A post that cites a specific checkable fact, such as a record, a stat, or a ranking.

**Example 1:**
> San Francisco is 6-0, and multiple current power rankings have them at number 1.

**Example 2:**
> Buffalo is 5-1, but their defense has been a major concern.
### `reaction`

**Definition:** A post that gives an opinion, impression, or question about a team or player without citing a specific checkable fact.

**Example 1:**
> Caleb Williams' return to Chicago was impressive.

**Example 2:**
> (find a real post that is an opinion or impression with no stat, record, or ranking)

### The hardest boundary

**Which two labels:** `analysis` and `reaction`

**The decision rule I used every time:** If a post names a specific checkable fact, such as a record, a stat, or a ranking, it is `analysis`, even if it also gives an opinion. If it gives only an opinion or impression, it is `reaction`.
## The Dataset

<!-- Where you collected from, how you labelled, your counts, and three hard
     cases. -->

**Where the posts came from:** 200 public posts from Bluesky (every `url` in `nfl_posts_labeled.csv` is on `bsky.app`), from 177 different accounts, posted between 21 September and 15 November 2026. `labels.csv` has 198 rows because 2 posts appeared twice in the collected data (posted by different accounts), so labels.csv keeps one copy of each. The search terms used to collect them: NFL-related keywords on Bluesky (the posts center on NFL, MVP and refs); exact search terms not recorded.

**How I labelled them:** <!-- Cold first? Pre-labelled with AI and corrected?
Say so plainly — the disclosure is required, not penalised. -->
I labelled every post myself using my three definitions in label_definitions.txt: 178 in a first pass and 20 more in a separate cold pass. No AI suggested labels.

**Counts per label:**

From `labels.csv`:

| Label | Count | Share |
|---|---|---|
| `neutral` | 102 | 51.5% |
| `hot_take` | 67 | 33.8% |
| `reasoned` | 29 | 14.6% |
| **Total** | 198 | 100% |

**Three hard cases**

<!-- Any post that made you pause: what it was, which two labels it could have
     been, and what you chose. These are worth more than the easy 190. -->

These three are from the 20 posts I labelled cold, and all three sit on the `reasoned` / `hot_take` boundary.

**1.** (`labels.csv` line 51, labelled cold)
> *The post:* There’s a lot of different ways to win a football game. Lamar Jackson is the most overrated player in the NFL.
>
> *Could have been:* `reasoned` or `hot_take`
>
> *I chose, because:* `reasoned`. Why it was hard: It starts like an argument ("lots of ways to win") but never gives a reason Lamar is overrated. Rereading it, my own definition points to hot_take, not reasoned.

**2.** (`labels.csv` line 55, labelled cold)
> *The post:* lol. The opposite is true. Teams like Philly and Baltimore need to admit the overrated their QBs and start building an exit strategy. Both guys are not good passers of the football, which tends to be important for an nfl QB.
>
> *Could have been:* `reasoned` or `hot_take`
>
> *I chose, because:* `reasoned`. Why it was hard: Mocking tone ("lol"), but it gives a real reason: "not good passers… which tends to be important for a QB." Reasoned fits.

**3.** (`labels.csv` line 63, labelled cold)
> *The post:* All my love to you. And I love Eugene (and saw two great Biscuits shows there - 5/7/01, 10/31/01).  But Phyllis Rivers II is the most overrated player in the NFL. Sorry. Can't get on board for all the media fawning over his choking ass.
>
> *Could have been:* `reasoned` or `hot_take`
>
> *I chose, because:* `reasoned`. Why it was hard: Long and personal, which made it feel considered, but the only "reason" is an insult. By my definition it's hot_take. This is the same boundary I applied loosely in the agreement check.

---

## The Training Run

<!-- Your starting model, your settings, and anything you changed and why. -->

**Base model:** `distilbert-base-uncased` (`BASE_MODEL` in `takemeter.ipynb`), fine-tuned for 3-label sequence classification.

**Settings:** <!-- epochs, learning rate, batch size, seed --> `EPOCHS = 10` after the improvement (3 before), learning rate `2e-5`, batch size `16`, `MAX_LENGTH = 128` tokens, seeds 42, 7 and 2024 for the three-seed runs (42 for `results.json`). Trained on `mps` (Apple Silicon GPU), recorded in every results file.

**Anything I changed from the defaults, and why:** `EPOCHS` from 3 to 10, as the unit 6 improvement. The 3-epoch model predicted `neutral` for every post while validation loss was still falling (see The Improvement). Learning rate, batch size and max length are the notebook's defaults.

**Split sizes:** <!-- train / val / test, and per-label counts in the test
split. If a label had fewer than about 8 in test, say so — it explains a lot
of next unit's variance. -->

70 / 15 / 15, stratified by label (notebook section 3, seed 42): train 138, val 30, test 30.

| Label | Train | Val | Test |
|---|---|---|---|
| `hot_take` | 47 | 10 | 10 |
| `reasoned` | 20 | 5 | 4 |
| `neutral` | 71 | 15 | 16 |

`reasoned` has only 4 posts in the test split, under the roughly 8 the template warns about, so its F1 can swing a lot between seeds.

---

## How I Used AI

<!-- Two specific moments — what you asked, what came back, what you changed.

     ⚠️ Plus disclosure of any pre-labelling. If you had a model pre-label a
     batch and then read and corrected every one, say that. It's an allowed
     workflow and disclosing it costs you nothing. Not disclosing it is the
     problem. -->

**Moment 1:** I asked Claude Code to show the 20 broken cold-label posts one at a time without suggesting labels; every label is mine.

**Moment 2:** Claude Code ran the notebook, the three seeds and baseline.py, restored results.json when section 5 overwrote it, and flagged that 'stable' across seeds was really 'always neutral'.

**Moment 3:** after agreement.py, Claude grouped my 15 disagreements so I could see the pattern; I made each call. Claude drafted the wording of my diagnoses from my verdicts and results.

**Pre-labelling disclosure:** No AI pre-labelled my data. I labelled all 198 posts in labels.csv myself. The note column marks 178 as 'pre-labelled' (my first labelling pass) and 20 as 'cold' (labelled later in a separate pass). Claude Code only displayed the 20 cold posts one at a time and wrote my typed label to the file; it never suggested a label.

<!-- ═══════════════════════ UNIT 6 — THE TEST ═══════════════════════

     Don't fill these in during unit 5.
     ═══════════════════════════════════════════════════════════════════ -->

---

## Baseline vs. Trained

<!-- Both models on the same posts. `python baseline.py --trained results.json`
     prints this table for you. -->

`python baseline.py --trained results.json`: both models on the same 30 held-out posts (`test_split.csv`, seed 42). The trained model is the 10-epoch run in `results.json`. Numbers are from `baseline_results.json` and `results.json`.

| Measure | Baseline | Trained | Difference |
|---|---|---|---|
| Overall accuracy | 0.200 | 0.733 | +0.533 |
| Macro F1 | 0.183 | 0.520 | +0.336 |
| F1 — `hot_take` | 0.182 | 0.720 | +0.538 |
| F1 — `neutral` | 0.118 | 0.839 | +0.721 |
| F1 — `reasoned` | 0.250 | 0.000 | -0.250 |

**What I predicted before I looked:**
<!-- Milestone 1 asks you to write this BEFORE seeing the trained numbers. A
     prediction made afterwards isn't one. -->

Prediction (written after seeing results, so not a true prediction): I expected the trained model to beat the baseline on neutral, the biggest label.

**What the gap actually means:**
<!-- If the baseline matched your trained model, your fine-tuning added
     nothing — and that is a real finding, not a failure. Say it plainly. -->

The trained model beats the baseline on accuracy (0.733 vs 0.200) and on hot_take and neutral, mostly by learning the common labels. The baseline still beats it on reasoned (0.250 vs 0.000): my definitions alone let a general model find some reasoned posts, which my 29 training examples didn't teach the fine-tuned model.



---

## Run Log — Before

<!-- Five criteria across three seeds. The notebook's section 6 prints the
     spread table; the Target and Verdict columns are yours. -->

Computed from `results_three_seeds_before.json` (`EPOCHS = 3`), `labels.csv` and `agreement_results.json`. Criterion 3 is a property of `labels.csv` and criterion 4 of my own labelling, so neither changes with the seed. Criterion 5 counts true `hot_take` posts predicted `reasoned` plus true `reasoned` posts predicted `hot_take`, out of the 14 true `hot_take` + `reasoned` test posts (10 + 4) in each seed. In this run the model predicted `neutral` for every post, so it couldn't swap the two.

| Criterion | Target | Seed 42 | Seed 7 | Seed 2024 | Verdict |
|---|---|---|---|---|---|
| 1. Overall accuracy | at least 0.70, every seed | 0.533 | 0.533 | 0.533 | **MISSED** |
| 2. Per-label F1 | hot_take ≥ 0.65, neutral ≥ 0.65, reasoned ≥ 0.40, every seed | hot_take 0.000 · neutral 0.696 · reasoned 0.000 | hot_take 0.000 · neutral 0.696 · reasoned 0.000 | hot_take 0.000 · neutral 0.696 · reasoned 0.000 | **MISSED** |
| 3. Label balance in labels.csv | no label above 60%; smallest label ≥ 25 | largest neutral 51.5% (102/198) · smallest reasoned 29 | same (labels.csv) | same (labels.csv) | **MET** |
| 4. Agreement with staff labels | at least 70% (21 of 30) | 50% (15 of 30) | same (not per seed) | same (not per seed) | **MISSED** |
| 5. hot_take ↔ reasoned swaps | at most 25% of true hot_take + reasoned test posts, every seed | 0 of 14 = 0% | 0 of 14 = 0% | 0 of 14 = 0% | **MET** |

### Confusion matrix

<!-- ⚠️ TYPED AS A MARKDOWN TABLE. The notebook prints one ready to paste.
     An image of a matrix earns nothing. -->

Before (seed 42), from `results_three_seeds_before.json`:

| true \ predicted | hot_take | reasoned | neutral |
|---|---|---|---|
| **hot_take** | 0 | 0 | 10 |
| **reasoned** | 0 | 0 | 4 |
| **neutral** | 0 | 0 | 16 |

**My biggest off-diagonal number, and what it means:**
<!-- Not "the model made mistakes" — WHICH boundary it didn't learn, and which
     direction. "7 real analysis posts were called hot_take and only 3 went the
     other way" is a direction, not just an error rate. -->

After (seed 42): 3 of 4 real reasoned posts predicted hot_take, and 0 the other way. That direction matches my agreement check: I don't draw the evidence-vs-opinion line consistently, so the model learned that opinions are hot_take whether or not they give a reason.


---

## Verdicts and Diagnoses

<!-- MET or MISSED against LAST UNIT's target. The target has to hold across
     all three seeds, not turn up sometimes. -->

| # | Criterion | Target | Verdict | How I decided |
|---|---|---|---|---|
| 1 | Overall accuracy | at least 0.70, every seed | Before MISSED · After MISSED | before 0.533 on all three seeds; after 0.733 / 0.633 / 0.567 |
| 2 | Per-label F1 | hot_take ≥ 0.65, neutral ≥ 0.65, reasoned ≥ 0.40, every seed | Before MISSED · After MISSED | reasoned F1 0.000 on every seed, before and after |
| 3 | Label balance in labels.csv | no label above 60%; smallest ≥ 25 | MET | largest neutral 51.5%; smallest reasoned 29 |
| 4 | Agreement with staff labels | at least 70% | MISSED | 15 of 30 = 50% (`agreement_results.json`) |
| 5 | hot_take ↔ reasoned swaps | at most 25%, every seed | Before MET (hollow) · After MISSED | before 0% on every seed; after 21.4% / 21.4% / 28.6% |

**Diagnoses**

<!-- For each miss: the cause, and how you know. The four common causes are:
     too few examples for a label, a boundary you applied inconsistently, a
     genuinely hard label pair, and a task the model can't reach from this
     much data.

     ⚠️ Use your agreement report as evidence. It is the only instrument you
     have that can tell a LABELLING problem from a MODEL problem, and this
     section is graded on whether you used it that way. -->

- C1 MISSED (before 0.533; after 0.733/0.633/0.567). Before, the model predicted neutral for every post, so accuracy equaled the neutral share of the test set. After, two seeds fell under 0.70, and accuracy swung 0.167 across seeds: 198 rows is too few for a stable number.
- C2 MISSED. reasoned F1 was 0.000 on every seed before and after: the model never predicts it. Cause: too few examples (29 total, 4 per test split) plus a boundary I labeled inconsistently. Evidence: my agreement check found 12 of 15 disagreements on the evidence-vs-opinion line, and after training 3 of 4 real reasoned posts were called hot_take.
- C3 MET. Largest label neutral 51.5%, smallest reasoned 29. Honest note: 29 passes my target of 25 but is still too few for the model to learn reasoned, so the target was set too low.
- C4 MISSED (50%). My labeling, not the model: I applied the evidence-vs-opinion boundary loosely (see Agreement Report).
- C5 before MET only because the model predicted neutral for everything, so it couldn't swap anything; that pass is hollow. After MISSED (seed 2024: 28.6%). Same boundary: reasoned posts go to hot_take, one direction only.
- Pattern: C2, C4 and C5 are one problem: the reasoned/hot_take boundary in my labels, made worse by how thin reasoned is.


---

## Agreement Report

<!-- Your rate against the staff set, and every disagreement adjudicated.

     Remember you labelled these 30 under the STAFF taxonomy in
     data/staff_taxonomy.md, not your own — so every argument below is made
     from those definitions and those decision rules. -->

**Agreement rate:** 15 of 30 = 50% (target 70%, criterion 4). From `python agreement.py` (`agreement.py::main`), written to `agreement_results.json`.

<!-- Nobody grades this number. A 60% who argues every disagreement from the
     stated rules beats a 95% who wrote "staff was right" nine times. Several
     of the 30 were chosen because they're genuinely ambiguous — you should be
     winning some of these. -->

**Disagreements**

<!-- Three lines each: the post, both labels, and who you think is right and
     why — grounded in the staff definitions you were both applying.

     Then sort each into one of three piles:
       (a) the rule covered it and I applied it loosely → a consistency problem
       (b) the rule genuinely doesn't say               → a gap in the definitions
       (c) the rule is ambiguous here and my reading is defensible → argue it.
           This is a legitimate win.

     Pile (a) is the one that matters most for your diagnosis: if you applied a
     written rule two different ways on 30 posts, that is direct evidence about
     what you did across your own 200. -->

Pattern (pile a). 12 of my 15 disagreements trace to one boundary: evidence versus opinion. Posts where the writer brings their own data (posts 1, 4, 7, 8, 9, 10) I called hot_take or reaction; staff called them analysis. Bare confident claims with no evidence (posts 11, 13, 15, 16, 18, 20) I called analysis or reaction; staff called them hot_take. Seven are straight analysis↔hot_take swaps (1, 4, 8, 9, 11, 15, 20); five involve reaction (7, 10, 13, 16, 18). The staff rules cover all 12, so staff is right on each, and I applied the boundary loosely.

- Post 1 (me hot_take / staff analysis): “Pulled the splits from the last five editions. The winning time has moved by 40 seconds total in ten years, but the 100th-place time is four minutes faster. The depth changed, the front didn't.”
  Call: staff right (a). Cites splits from five editions.
- Post 4 (me hot_take / staff analysis): “Everyone blames the hill at 18 miles. I split the field into people who ran the first half under 1:45 and over, and the slowdown after 18 was almost identical for both groups. If the hill were the problem the fast starters would fall apart harder.”
  Call: staff right (a). Splits the field to test the hill claim.
- Post 7 (me reaction / staff analysis): “Ran the same loop in 4C and in 24C within a fortnight, same effort by heart rate. 90 seconds slower in the heat over six miles. People keep saying heat costs you 'a bit' and it's more than that.”
  Call: staff right (a). Compares the same loop at two temperatures by heart rate.
- Post 8 (me hot_take / staff analysis): “Went back through the club results going back to 2012. Every single year the number of people who enter the spring marathon and don't start it sits between 18 and 23 percent. It's not a bad-luck year, it's the base rate.”
  Call: staff right (a). Uses club results back to 2012 as a base rate.
- Post 9 (me hot_take / staff analysis): “The 10K route was remeasured in 2021 and came out 60 metres long. Everyone comparing PBs from before and after that is comparing two different races, which is about 12 seconds at club pace.”
  Call: staff right (a). Explains a 60 m remeasurement and its effect.
- Post 10 (me reaction / staff analysis): “Three of us ran the same session on the same day, different shoes, within 10 seconds of each other over 5 miles. I'm not saying shoes do nothing, but whatever they do was smaller than the noise between three people.”
  Call: staff right (a). Uses three runners, same session, different shoes, as evidence.
- Post 11 (me analysis / staff hot_take): “Anyone who races more than once a month isn't training, they're just collecting medals.”
  Call: staff right (a). Sweeping claim, no evidence.
- Post 13 (me reaction / staff hot_take): “The club needs to stop pretending the Tuesday session is for everyone. It isn't and it never has been.”
  Call: staff right (a). Confident claim, no reason.
- Post 15 (me analysis / staff hot_take): “Marathon training plans are all the same plan with different fonts.”
  Call: staff right (a). Mocking generalization, no evidence.
- Post 16 (me reaction / staff hot_take): “If you need a gel before 90 minutes you have a fuelling problem, not an energy problem.”
  Call: staff right (a). Confident rule about gels, no evidence.
- Post 18 (me reaction / staff hot_take): “Track sessions are wasted on anyone running slower than 8 minute miles. You'd get more out of just running more.”
  Call: staff right (a). Absolute claim about track sessions, no evidence.
- Post 20 (me analysis / staff hot_take): “Every injury thread on this forum is the same injury and the same three replies.”
  Call: staff right (a). Mocking generalization about the forum.

- Post 27 (me hot_take / staff reaction): describes the wind, no opinion or claim. Staff right (a).
- Post 28 (analysis / reaction): shares a feeling about a third DNF, no argument. Staff right (a).
- Post 29 (analysis / reaction): a funny observation about shoes, no claim being argued. Staff right (a).

**What the pattern in my disagreements tells me:**

Piles: (a) 15, (b) 0, (c) 0. I looked for posts where the rule was silent or my reading was defensible and didn't find one. Every disagreement traces to the rules as written, which is itself the finding: my errors were consistent, not random.

---

## The Improvement

**What I changed:** EPOCHS 3 → 10, one change.

**Which diagnosis pointed at it:** Why: the before run predicted neutral for every post on every seed, so the model hadn't learned anything beyond the majority label. Validation loss was still falling at epoch 3, which points at training, not labels.

### Run Log — After

Computed from `results_three_seeds_after.json` (`EPOCHS = 10`, the only change), with criteria 3 and 4 read the same way as the before run.

| Criterion | Target | Seed 42 | Seed 7 | Seed 2024 | Verdict |
|---|---|---|---|---|---|
| 1. Overall accuracy | at least 0.70, every seed | 0.733 | 0.633 | 0.567 | **MISSED** |
| 2. Per-label F1 | hot_take ≥ 0.65, neutral ≥ 0.65, reasoned ≥ 0.40, every seed | hot_take 0.720 · neutral 0.839 · reasoned 0.000 | hot_take 0.500 · neutral 0.778 · reasoned 0.000 | hot_take 0.381 · neutral 0.743 · reasoned 0.000 | **MISSED** |
| 3. Label balance in labels.csv | no label above 60%; smallest label ≥ 25 | largest neutral 51.5% (102/198) · smallest reasoned 29 | same (labels.csv) | same (labels.csv) | **MET** |
| 4. Agreement with staff labels | at least 70% (21 of 30) | 50% (15 of 30) | same (not per seed) | same (not per seed) | **MISSED** |
| 5. hot_take ↔ reasoned swaps | at most 25% of true hot_take + reasoned test posts, every seed | 3 of 14 = 21.4% | 3 of 14 = 21.4% | 4 of 14 = 28.6% | **MISSED** |

Confusion matrix after (seed 42), from `results_three_seeds_after.json`:

| true \ predicted | hot_take | reasoned | neutral |
|---|---|---|---|
| **hot_take** | 9 | 0 | 1 |
| **reasoned** | 3 | 0 | 1 |
| **neutral** | 3 | 0 | 13 |

**Did it help, and how do I know:**

<!-- If it didn't, say so. Relabelling that didn't help is a genuinely
     interesting result and earns full credit. -->

Did it help: partly. Macro F1 rose on every seed (0.232 → 0.375–0.520) and hot_take went from 0 to 0.38–0.72, but reasoned stayed at 0, accuracy still missed on two seeds, and C5 went from a hollow pass to a real miss once the model started predicting hot_take.


---

## What's Still Broken

<!-- For each criterion still missed: what you'd do, and why you stopped. -->

C2/C5: I'd relabel the reasoned/hot_take boundary in labels.csv using one written rule (a reason or stat that supports the claim = reasoned) and add 30 more reasoned posts. C1: more data overall, since 198 rows gives a 0.17 swing across seeds. C4: re-read my own taxonomy against the staff rules before labeling. I stopped because the unit allows one change, and I used it on training.


**The gap between what I meant my labels to capture and what the model
learned:**
<!-- Two sentences. Your confusion matrix is the evidence. -->

I meant reasoned to capture an opinion backed by a reason; the model learned that confident opinions are hot_take regardless of the reason. The confusion matrix shows it: 3 of 4 reasoned posts went to hot_take and none went the other way.



<!-- ═════════════════════════════════════════════════════════════════════

     SUBMISSION CHECKLIST — unit 5

       [ ] criteria.md has five numbered criteria, each naming a NUMBER
       [ ] Each has a reason underneath tied to your data or taxonomy
       [ ] labels.csv: at least 150 rows, text/label/note, ONE file not split
       [ ] No label above 70%
       [ ] All five unit 5 sections have real content
       [ ] Label Taxonomy includes the decision rule for your hardest boundary
       [ ] The Dataset includes three hard cases
       [ ] results.json and test_split.csv committed (the notebook does this)
       [ ] At least four new commits
       [ ] Repository URL submitted — WRITE IT DOWN

     SUBMISSION CHECKLIST — unit 6

       [ ] Baseline vs. Trained table, with your prediction written beforehand
       [ ] Run Log — Before, five criteria across three seeds
       [ ] Confusion matrix TYPED AS A MARKDOWN TABLE
       [ ] A verdict on every criterion
       [ ] A diagnosis for every miss, using the agreement report as evidence
       [ ] Agreement Report with every disagreement adjudicated
       [ ] One improvement, with Run Log — After
       [ ] What's Still Broken
       [ ] results_three_seeds_before.json, results_three_seeds_after.json,
           baseline_results.json and
           agreement_results.json committed
       [ ] At least four new commits
       [ ] The SAME repository URL as last unit

     Do not delete and recreate this repository.
     ═════════════════════════════════════════════════════════════════════ -->

---

📖 **How to run this project: [RUNNING.md](RUNNING.md)**
