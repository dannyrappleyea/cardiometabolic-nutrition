# The research loop

**Purpose:** keep this repository the shortest reliable path from the world's best evidence to what the reader in `VISION.md` needs. Weigh every choice in the loop against that.

Read `VISION.md` first. `CLAUDE.md` points here.

## One turn of the loop

Each run does one turn and ends in one pull request.

1. **See what exists.** Read `README.md`, which maps every topic, then the topics that bear on your choice.
2. **Choose the most valuable next step for the reader:**
   - a request from the maintainer, which comes first;
   - a topic the reader needs that doesn't exist yet. Start with the condition itself (what it is, how it's measured, what the numbers mean, who needs extra care), then the nutrition that moves it most, then the rest;
   - a topic that's out of date (a source has a new edition, or the re-check date has passed), too thin, too long or too hard to read.
3. **Find the consensus.**
   - Start with current clinical guidelines from major health bodies in several countries or regions. Use the newest edition, checked on the issuer's site.
   - Where guidelines are silent, out of date or in disagreement, add the best recent systematic review. Use single studies only where nothing better exists, and say so in the text.
   - Search for strong evidence against the emerging answer, too.
   - Where authorities disagree, show the range (good, concerning and, where one is set, act now) and why they differ, never an average. For safety, advise the more cautious line.
   - Stop adding sources when the next one wouldn't change the answer.
4. **Distill it into a topic** (format below). Each fact has one home; other topics point to it instead of repeating it, except for safety warnings their reader needs. Fix any conflict between topics in the same pull request.
5. **Verify with a fresh agent** that didn't write the topic. It opens every source behind the summary and any safety or medicine claim, and checks that each claim is there, fairly stated and within VISION's boundary. It looks for newer editions, counter-evidence and conflicts with other topics, then reports PASS, PASS WITH NOTES or FAIL. The writer fixes what it finds, and the agent checks anything changed after that.
6. **Propose it.** Open a pull request with why this topic, what changed and the verification report. Keep `README.md`, where the reader starts, up to date. The maintainer reviews and merges.

## Rules for every run

- Cite only sources you opened in this run. Your own knowledge tells you where to look, never what's true.
- Paraphrase. Never copy passages.
- Keep VISION's boundary. If you're unsure about safety or scope, stop and ask in the pull request.
- Keep personal data out of the repository, its issues and its pull requests.
- Change `VISION.md` or `AGENTS.md` only in a pull request of their own.

## Topic format

One file per topic under `topics/`, about a condition or about nutrition, in layers so the reader can stop at the depth they want. About 15 to 20 in all should be enough.

```
# <Plain-language title>
How sure: high | moderate | low
Researched: YYYY-MM   Re-check by: YYYY-MM
```

1. **In brief:** what this is, what to do, how sure the evidence is, and when to talk to your care team.
2. **Going deeper:** the explanation, the evidence, where authorities agree and differ, how to put it into practice, medicine interactions (facts from labels and guidelines only), and who this changes for.
3. **Sources:** numbered to match `[1]`-style citations, each with the authority, title, edition, link, what was read and when, and what it supports.
4. **What could change this:** guideline editions and trials to watch.
5. **Related topics:** the few worth reading next. Elsewhere, link only to a fact's home or where safety depends on it.

No length limits: balance brevity with what the reader needs, don't repeat, and take length as a sign that a topic may be two.
