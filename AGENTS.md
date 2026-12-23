# The research loop

**Purpose:** keep this repository the shortest reliable path from the world's best evidence to what the reader in `VISION.md` needs. Weigh every choice in the loop against that.

Read `VISION.md` first. `CLAUDE.md` points here.

## One turn of the loop

Each run does one turn and ends in one pull request.

1. **See what exists.** Read `README.md`, which maps every topic and its status.
2. **Choose the most valuable next step for the reader:**
   - a request from the maintainer, which comes first;
   - a topic the reader needs that doesn't exist yet. Start with understanding the condition itself: what it is, how it's measured, what the numbers mean, and who needs extra care. Then the nutrition that moves it most. Then the rest, in order of how much it matters to the reader;
   - a topic that's out of date, because a source it rests on has a new edition or its re-check date has passed;
   - a topic that's too thin, too long or too hard to read to serve the reader.

   Say in the pull request why you chose it.
3. **Find the consensus.**
   - Start with current clinical guidelines from major health bodies in several countries or regions. Use the newest edition, checked on the issuer's own site.
   - Where guidelines are silent, out of date or in disagreement, add the best recent systematic review. Use single studies only where nothing better exists, and say so in the text.
   - Search for strong evidence against the emerging answer, too.
   - Stop adding sources when the next one wouldn't change the answer. Aim for the fewest sources that settle each question.
4. **Distill it into a topic** (format below).
5. **Verify with a fresh agent** that didn't write the topic. It opens every source the one-page summary rests on and checks that each claim is there and fairly stated. It also looks for newer editions and counter-evidence, and checks that VISION's boundary is kept. It reports PASS, PASS WITH NOTES or FAIL. The writer fixes what it finds.
6. **Propose it.** Open a pull request with why this topic, what changed and the verification report, and update the README map. The maintainer reviews and merges.

## Rules for every run

- Cite only sources you opened in this run. Your own knowledge tells you where to look, never what's true.
- Paraphrase. Never copy passages.
- Keep VISION's boundary. If you're unsure about safety or scope, stop and ask in the pull request.
- Keep personal data out of the repository, its issues and its pull requests.
- Change `VISION.md` or `AGENTS.md` only in a pull request of their own.

## Topic format

One file per topic at `topics/<short-name>.md`, in layers so the reader can stop at the depth they want:

```
# <Plain-language title>
Status: draft | reviewed | needs re-check   How sure: high | moderate | low
Researched: YYYY-MM   Re-check by: YYYY-MM
> Educational information, not medical advice.
```

1. **In one page:** what this is, what to do, how sure the evidence is, and when to talk to your care team.
2. **Going deeper:** the explanation, the evidence, where authorities agree and differ, how to put it into practice, medicine interactions (facts from labels and guidelines only), and who this changes for.
3. **Sources:** numbered to match `[1]`-style citations. Each gives the authority, title, edition, link, what was read and when, and what it supports.
4. **What could change this:** guideline editions and trials to watch.
5. **Reviewer notes:** written by the maintainer only.

## The README map

`README.md` lists every topic with a one-line summary and its status. Update it in every pull request.
