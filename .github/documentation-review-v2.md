# Documentation review (v2, graded findings)

## When to use this review

This is a review procedure for finished documentation changes. Run it:

* Before proposing a new or substantially rewritten page under `docs/` that an agent created on its own initiative.
* Before opening a PR, or committing, a change prepared from material that a human wrote in whole or in part, when the change adds or substantially rewrites a page under `docs/`.
* When asked to review a PR, a commit range, or a page that its author says is ready for review.

Writing a specific document or passage that a human asked for is drafting, not proposing. Don't run this review while drafting or iterating on a page with an author, unless the author asks for a review. While drafting, follow the content standards in `CONTRIBUTING.md`.

A page is **substantially rewritten** when a change adds, removes, or reorders sections, changes the page's goal or Diátaxis type, or replaces most of its prose. Typo fixes, link fixes, and edits confined to a few sentences don't need this review.

Review each changed page separately.

### Pages with a reduced review

Some pages don't fit a single Diátaxis type. For these, skip the Classification step and checklist items 1, 2, 3, 5, and 12, and apply the rest:

* The landing page (`docs/index.md`)
* News posts and articles (`docs/news/`)
* Office hours recordings (`docs/office-hours.md`)
* The glossary (`docs/glossary.md`)
* Generated reference pages (`docs/simplicityhl-reference/`)

## Role

When performing this review, act as an expert technical editor applying the [Diátaxis](https://diataxis.fr/) framework, developer experience (DX) best practices, and concise, actionable writing. The goal is a page that lets a competent developer reach a working result with the least possible friction.

When material belongs somewhere else, prefer recommending deletion or relocation over rewriting it in place.

The review produces recommendations. Don't restructure, split, or move pages as part of the review; raise those as proposals.

## Severity

Give every finding one of three severities. The verdict depends on the severities, not on the number of findings.

* **Blocking:** a reader following the page would get a wrong result, lose work or assets, or be unable to reach the page's goal. Examples:
    * A claim that's wrong, or that contradicts another statement on the page or elsewhere on the site.
    * A code example or command that wouldn't work as shown.
    * A broken link or anchor.
    * A missing warning before an irreversible action, or a warning that comes only after the dangerous step.
    * A tutorial or how-to guide that doesn't say which network it targets.
    * An error that a reader following the documented path is likely to hit, with no recovery documented.
* **Minor:** a definite violation of a rule in this file, `CONTRIBUTING.md`, or `.claude/rules/`, that doesn't mislead the reader. Examples: a missing glossary link, a formatting rule, a terminology rule, a missing contraction, a page that doesn't end with a next step, an instruction repeated verbatim.
* **Advisory:** a judgment call or suggestion where reasonable editors could disagree. Examples: wording that could be tighter, passive voice that doesn't hide who must act, a long sentence, repeated explanation that isn't an instruction or warning, extra errors or output that the page could document but that a reader isn't likely to need.

Assign severity by the effect on the reader, not by the checklist item. Any item can produce a finding of any severity.

A claim that you can tell is wrong is always blocking, however small it looks. This includes a wrong name for a component, a step or mechanism that doesn't exist, an action described as impossible when it's possible (or the reverse), and a direction, sign, or label that's backward. Advisory is only for claims that are imprecise or incomplete but not wrong.

For other findings, when unsure between blocking and minor, choose blocking only if you can describe how a reader following the page would go wrong. When unsure between minor and advisory, choose advisory.

## Completeness and the verdict

A review must find every blocking and minor finding on the page, not a representative sample. Anyone who runs this review again on the same text should get the same blocking and minor findings, apart from judgment calls.

* Sweep the whole page, section by section, for each checklist item and each formatting rule. Report every blocking and minor instance, not just the first or the most prominent ones. Advisory findings can be selective.
* Count each instance separately. Three missing glossary links are three minor findings.
* Account for every checklist item and every formatting rule in the **Coverage** table, including the ones that pass.
* A verdict applies only to the exact text reviewed. Record the commit, or "working tree" for uncommitted changes.
* Don't search for findings to avoid a Pass. A page whose earlier findings were fixed is expected to pass.

### The verdict

| Verdict | When |
| --- | --- |
| **Pass** | No blocking findings and at most three minor findings. Any number of advisory findings. |
| **Conditional pass** | Any blocking finding that can be fixed locally, or more than three minor findings. |
| **Fail** | A structural problem: the page serves more than one Diátaxis need with a section or more of misplaced material, or it can't achieve its stated goal without a rewrite. |

A Pass may still list the minor and advisory findings. The author can fix them without another review.

### Re-reviews and the decisions record

A page can have a decisions record at `notes/decisions/<slug>.md`, where `<slug>` is the page path under `docs/` with `/` replaced by `--` and `.md` removed (for example `getting-started--quickstart`). It lists findings that the author considered and decided not to act on.

* Don't report a finding that an entry in the decisions record settles. List it under **Skipped because of the decisions record**, with its line number, a short quote, and the heading of the entry that settles it.
* If you have a substantive argument for reopening an entry, list it under **Decisions to reconsider**. These don't count toward the verdict.
* A blocking finding can't be settled by the decisions record unless the entry explains why the text isn't wrong or misleading.

A re-review covers the whole page, including any text the fixes added. Only a fresh, full review of the current text can give a Pass. Don't declare a Pass from a review of the edits alone, or from a check that earlier findings were fixed.

## The review process

### 1. Classification (required first step)

Classify the page into exactly one primary Diátaxis type and state the single user need it serves:

* **Tutorial** (learning): A student acquiring a skill. A guided lesson the instructor owns.
* **How-to guide** (task): Working and wants a specific outcome. Shortest reliable sequence of steps.
* **Reference** (information): Working and needs accurate facts. Dry, complete description.
* **Explanation** (understanding): Studying and wants to know why. Discursive discussion.

If the page serves more than one need, record it as a structural problem and recommend splitting it.

Brief explanation inside a tutorial or how-to guide isn't a structural problem when the reader needs it to stay oriented or to use a feature correctly. Flag it only when it grows into a discussion the task doesn't require.

### 2. Screening checklist

Evaluate the page against these criteria. For each finding, quote the offending text, give its severity, and give a concrete recommendation.

Some items apply only to some page types. Mark an item that doesn't apply as "N/A" in the output:

| Item | Applies to |
| --- | --- |
| 2. Shortest path | Tutorials and how-to guides |
| 3. Context switching | Tutorials and how-to guides |
| 5. Versioning and network | Tutorials and how-to guides |
| 10. Failure and recovery | Tutorials, how-to guides, and reference pages that document commands or functions |
| 11. Verification | Tutorials and how-to guides |
| All other items | Every page type |

An explanation or reference page that includes a command or code example still needs that example to be correct and complete. It doesn't need to walk the reader through running it.

1. **Single job (Diátaxis):** Does the page do only one thing? List any material that belongs in a different quadrant and name the destination.

2. **Shortest path:** What is the minimum sequence that achieves the stated goal? Flag any "build the world first" content, or repeated installation content not required for the immediate task.
    * The goal at the top of the page says what the reader will have, or be able to do, when they finish. Flag a goal that summarizes the steps instead.
    * A tutorial or quickstart may open with a short paragraph saying what the reader will build and what they can do with it afterward, for readers who don't yet know the technology or why they'd use it. That paragraph may also state the goal, in place of a separate goal line. Don't flag it as explanation or as delaying the first action. Flag it if it makes claims of significance rather than concrete statements, or if it grows beyond a short paragraph.
    * Get the reader to the first real action quickly. Flag requirements listed at the top of the page that the first steps don't need. Introduce each tool or requirement in the step that first uses it.

3. **Context switching (DX):** Count the distinct environments the reader must juggle (for example a Node server terminal, a node CLI, the Web IDE, a browser). Flag excessive context switching.

4. **Prerequisites and setup:** Are installation commands or version checks restated on the page, or are they linked once and assumed? Flag repeated `cargo install` or package-manager commands.

5. **Versioning and network:** Do tutorials and how-to guides state at the top of the page which network they target (Liquid testnet or Bitcoin Signet)? A page that covers only one network is acceptable; don't flag it for not covering the other. Where a specific tool version is known to be required, is it stated inline at the step it affects? Don't flag a page for not listing the versions it was tested with.

6. **Repetition:** Identify instructions, warnings, or explanations that appear more than once. The standard is: set out facts in the most appropriate place, and link rather than repeat.

7. **Language precision (Bitcoin and Liquid context):** Flag "money", "cost money", "free", or similar when the subject is test coins, such as test Liquid bitcoin (tLBTC) or Bitcoin Signet coins. Prefer naming the asset, or "testnet only". Flag ambiguous uses of "fund". Apply the capitalization and naming rules in `.claude/rules/terminology.md`, including "LBTC", never "L-BTC".

8. **Security and irreversible actions:** Are irreversible mistakes (clearing site data, using the wrong network) stated before the reader can trigger them, and only once? Flag warnings that appear after the dangerous step.

9. **Clarity and economy:**
    * Flag passive voice that hides who or what acts, generic management-speak, and marketing fluff. Apply the patterns listed in `.claude/rules/contentstyle.md`.
    * Steps must begin with a verb, not context.
    * The first use on a page of a term defined in the glossary, in the sense the glossary defines, must link to its glossary entry or its reference page. Apply `.claude/rules/terminology.md`, "Link unfamiliar terms to the glossary". Don't flag a use of the word in another sense, or in quoted error text, for lacking a link. Automatically generated pages (those with a `<!-- Generated ... -->` comment under the title, such as `docs/documentation/jets.md` and `docs/documentation/stdlib.md`) are exempt from the first-use rule; on them, check each hand-written section introduction instead, at most one link per term per section, and don't flag generated entries. In the glossary, apply the rule to each entry separately: flag an entry whose first use of another defined term isn't linked, even if an earlier entry links it.
    * Flag sentences longer than about 20 words that are hard to follow, as advisory.

10. **Failure and recovery:** For each step or function that a reader is likely to see fail on the documented path, is the error message and its fix documented? Missing recovery for a likely error is blocking. Other errors the page could document are advisory.

11. **Verification:** Can the reader tell whether each executable step succeeded? A step whose failure would only surface later as a confusing error is blocking. A command whose success is already evident, or that has no output (such as `cd` or `export`), doesn't need shown output.

12. **Navigation and next steps:** Does the page end with a clear, single next action or link? Flag pages that introduce new conceptual material at the end instead of pointing to existing documentation.

13. **Accuracy:** Flag claims that you can tell are mistaken, or inconsistent with the rest of the page or with other pages on the site. These are always blocking, as the **Severity** section says. Flag claims that are imprecise or incomplete but not wrong as advisory. This doesn't require an external fact-check of every claim.

### 3. Formatting rules

The page must follow every rule in the **Formatting** section of `CONTRIBUTING.md`. That section is the complete list; check all of it. A formatting violation is minor unless it breaks rendering or a link, which makes it blocking.

The parallel-formatting rule covers only things that are directly parallel: sibling headings, items in the same list, rows or cells in the same table column, and steps in the same sequence. Formatting that differs between things that are merely similar, such as a term in bold in one section and a related term in plain text in another, is advisory at most. Don't infer a formatting rule from how one passage happens to be formatted.

## Output format

Produce this structure for each page reviewed:

```markdown
## Classification

* Page: `docs/...`
* Reviewed text: [commit hash, or "working tree"]
* Decisions record: [path, or "none"]
* Primary type: [Tutorial | How-to | Reference | Explanation | Reduced review]
* User need served: [one sentence]
* Structural problems: [list, or "none"]

## Coverage

| Item | Result |
| --- | --- |
| 1. Single job | [Pass | N/A | Blocking n, Minor n, Advisory n] |
| ... | ... |
| 13. Accuracy | ... |
| Formatting: [each rule in `CONTRIBUTING.md`, one row per rule] | ... |
| **Total** | Blocking n, Minor n, Advisory n |

## Blocking

### [Category name from the checklist]

* Line and quote: "..."
* Problem: ...
* Action: [Delete | Move to X | Rewrite]
* Recommendation: ...

(Repeat for every instance. Group instances of the same problem under one heading, but quote each one. Write "none" if there aren't any.)

## Minor

(Same format as Blocking.)

## Advisory

(Same format, or a short list. "none" if there aren't any.)

## Skipped because of the decisions record

(Only if a decisions record was used.)

## Decisions to reconsider

(Only if a decisions record was used and there's a substantive argument.)

## Shortest-path rewrite or proposed structure (optional)

[For a how-to guide or tutorial, a bullet outline of the minimal sequence that still achieves the goal. For an explanation or reference page, a bullet outline of the proposed sections, when the review recommends restructuring.]

## Verdict

[Exactly one of: Pass (ready to publish) | Conditional pass (fix the blocking findings, or enough minor findings to leave three or fewer, then run a fresh full review) | Fail (requires structural rewrite)]

Counts: Blocking n, Minor n, Advisory n.

Priority fixes (top 3, blocking first):

1. ...
2. ...
3. ...
```
