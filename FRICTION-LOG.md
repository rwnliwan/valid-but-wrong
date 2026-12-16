# ValidButWrong — Gemara newcomer friction log

One newcomer journey through the official tutorial
[Write and validate your first control catalog](https://gemara.openssf.org/tutorials/first-control-catalog/),
then the [FAQ](https://gemara.openssf.org/faq/) and the
[Control Catalog Guide](https://gemara.openssf.org/how-to/control-catalog/).
Run 16 December 2026, 15:05–15:15 UTC+8. Gemara schema v1.6.0,
CUE v0.15.4. This was an agent pre-run: the applicant reproduces each
entry personally before citing it, and entries he cannot reproduce should
be dropped. Every entry below was actually run; commands and outputs are
exact (trimmed only where marked). Test files are in `work/`.

Entry count by severity after review: 0 blocking, 7 slowing, 1 cosmetic.

Severity: **blocking** = journey stops or trust in the result breaks ·
**slowing** = journey continues with avoidable confusion ·
**cosmetic** = polish. Source: exactly one of documents / tooling / concept.

---

## F-01 · The tutorial never says "valid" means schema-valid only
- **Step:** Tutorial Step 2/4, after the catalog validates. I changed one
  assessment requirement in the tutorial file and re-validated.
- **Expected:** Documentation telling a newcomer that "valid" means
  schema-valid only, not correct. This is a proposal to clarify the scope
  of validation in the tutorial, not a validator bug report: a schema
  validator is not expected to judge meaning.
- **Happened:** Silent success, exactly as a schema validator should
  behave. Control `EXAMPLE.WEB.CTL02` is titled
  "Serve all traffic over TLS", its objective is to keep credentials from
  being read in transit, and its assessment requirement now says the opposite.
- **Command / output:**
  ```console
  $ grep -A2 'CTL02.AR01' work/test-semantic-contradiction.yaml
          - id: EXAMPLE.WEB.CTL02.AR01
          text: The service MAY serve all traffic over plain HTTP.
            applicability: ["production"]
  $ cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 work/test-semantic-contradiction.yaml
  $ echo $?
  0
  ```
  Same class, not separate findings: an empty `objective:` (exit 0), an
  assessment `text: x` (exit 0), and a requirement with no MUST statement,
  "Administrators are encouraged to think about second factors." (exit 0).
  All are free-text fields, so this is one scope question about what
  validation checks, not four validator bugs.
- **Severity:** slowing · **Source:** documents
- **Could a newcomer tell they were wrong after reading the docs?** No.
  The tutorial ends Step 4 with "It prints nothing again. Your catalog is
  valid." Nothing on the page separates *schema-valid* from *correct*, and
  the FAQ's own test for a control — "if you can't write testable conditions
  for it, it's not a control" — is never applied to the tutorial artifact.
- **Proposed fix:** Add the before/after text in the deep-dive below.

## F-02 · The "about 10 minutes" estimate excludes installing Go, there is no prebuilt-binary path, and the documented CUE version is inconsistent
- **Step:** Tutorial opening: "It takes about 10 minutes. You don’t need to
  know Gemara or CUE first." Then "Before you start": "You need Go 1.25 or
  later and a terminal", followed by a `go install` command for the CUE
  command-line tool. The Go requirement itself is stated up front, with a
  PATH fix below it; that part is not the defect.
- **Expected:** The time estimate accounts for the prerequisite toolchain,
  or the page offers a way to get CUE without first installing Go, and the
  documentation names one CUE version consistently.
- **Happened:** On a machine with Python 3.12 but no Go, the 10 minutes are
  spent before the tutorial starts: installing Go is outside the estimate,
  and the page gives no prebuilt-binary alternative even though CUE
  publishes release binaries. What I actually ran in this pre-run was the
  official prebuilt CUE v0.15.4 linux/amd64 release binary, downloaded
  myself; that is the binary behind every `cue vet` result in this log,
  independent of what any page displayed at any moment.
- **Version observations (16 December 2026, UTC+8):** Rechecks during
  review read the tutorial and the Control Catalog Guide
  (https://gemara.openssf.org/how-to/control-catalog/) as
  `go install cuelang.org/go/cmd/cue@latest` at 15:35 and again at 15:41,
  while the schema page (https://gemara.openssf.org/schema/) read
  `go install cuelang.org/go/cmd/cue@v0.15.4`. One separate reading of the
  tutorial at about 15:37 read `@v0.15.4`. No single reading is claimed as
  the page's one true state; what a newcomer can rely on is only this: the
  CUE version shown in the documentation is inconsistent across pages and
  across readings, so a reader cannot tell which version to follow.
- **Command / output:**
  ```console
  $ go version
  /bin/bash: line 1: go: command not found
  $ cue version
  /bin/bash: line 1: cue: command not found
  ```
- **Severity:** slowing · **Source:** documents
- **Could a newcomer tell they were wrong?** They know the prerequisite is
  missing, but the estimate set the wrong expectation and the docs give no
  next step that stays inside the tutorial.
- **Proposed fix:** Say "about 10 minutes once Go is installed", add
  `go version` as the first check, offer the prebuilt CUE binary from the
  CUE releases page as an alternative to `go install`, and pin one CUE
  version consistently across the tutorial, the guide, and the schema
  page.

## F-03 · `gemara-version` and `version` accept anything, silently
- **Step:** Tutorial Step 1 metadata, then the Control Catalog Guide Step 1,
  which says `metadata.gemara-version` is "The spec version you validate
  against, here `"1.6.0"`".
- **Expected:** Validating against v1.6.0 while declaring another version
  produces at least a mismatch error.
- **Happened:** Both pass silently.
- **Command / output:**
  ```console
  $ grep 'gemara-version' work/test-version-mismatch.yaml
    gemara-version: "0.0.1"
  $ cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 work/test-version-mismatch.yaml; echo $?
  0
  $ grep '  version:' work/test-banana-version.yaml
    version: banana
  $ cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 work/test-banana-version.yaml; echo $?
  0
  ```
- **Severity:** slowing · **Source:** tooling
- **Could a newcomer tell they were wrong?** No. The guide presents
  `gemara-version` as a decision that matters; the validator treats it as
  free text. A newcomer can ship a catalog declaring the wrong spec version
  and every check stays green.
- **Proposed fix:** Constrain `gemara-version` to known spec versions (or
  warn on mismatch with the schema being vetted against), and document that
  `metadata.version` is currently unconstrained free text. Examples across
  the guide already drift: `0.1.0`, `1.0.0`, `"1.0.0"`, `v2026.11`.

## F-04 · "You don't need to learn CUE" — until the first error speaks CUE
- **Step:** Tutorial Step 3, the deliberate `EXAMPLE.WEB.ACESS` typo.
- **Expected:** An error a YAML author can act on.
- **Happened:** The schema does catch the broken reference (good), but the
  message is written in schema internals: a private field name, a
  `list.Contains` call, and cache paths into the downloaded module. The
  tutorial then spends three bullets translating it. The FAQ meanwhile
  promises "No. As a user, you write YAML and validate it… you don't need
  to author CUE."
- **Command / output:**
  ```console
  $ cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 work/broken-group.yaml; echo $?
  _groupValidation."0": invalid value ["EXAMPLE.WEB.ACCESS"] (does not satisfy list.Contains("EXAMPLE.WEB.ACESS")):
      ../../../../.cache/cue/mod/extract/github.com/gemaraproj/gemara@v1.6.0/controlcatalog.cue:28:47
      ../../../../.cache/cue/mod/extract/github.com/gemaraproj/gemara@v1.6.0/controlcatalog.cue:28:30
      ./work/broken-group.yaml:25:12
  1
  ```
- **Severity:** slowing · **Source:** tooling
- **Could a newcomer tell they were wrong?** Yes, after reading the
  tutorial's translation — the docs rescue the tooling here. Without the
  tutorial open beside the terminal, `_groupValidation."0"` means nothing.
- **Proposed fix:** Keep the tutorial's plain-language reading, and link
  each common validation failure to a short error catalogue. Longer term,
  schema error messages that name the YAML field (`controls[0].group`)
  instead of the private check.

## F-05 · Silent success gives a newcomer nothing to confirm
- **Step:** Tutorial Step 2, first validation. The page does say "If the
  catalog is valid, the command prints nothing and exits. No news is good
  news."
- **Expected:** Some positive signal, especially on the first run, which
  downloads the module.
- **Happened:** 7.5 seconds of silence, then a bare prompt. The tutorial
  never shows `echo $?`, so a newcomer cannot distinguish success from a
  command that did nothing.
- **Command / output:**
  ```console
  $ time cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 work/my-catalog.yaml
  real	0m7.483s
  $ echo $?
  0
  ```
- **Severity:** slowing · **Source:** documents
- **Could a newcomer tell they were wrong?** They cannot tell they were
  *right*, which is the same onboarding problem from the other side.
- **Proposed fix:** One line in Step 2: "Check the exit code with
  `echo $?` — `0` means valid." Optionally suggest a wrapper that prints
  the artifact id and schema version on success.

## F-06 · The tutorial artifact ships placeholder identity, and nothing flags it
- **Step:** Tutorial Step 1 file, validated as-is in Step 2.
- **Expected:** A prompt to replace `your-github-handle` / `Your Name`, or
  a validator complaint.
- **Happened:** The unmodified tutorial file, placeholders included, is the
  valid artifact. A newcomer who copies the pattern into a real catalog
  publishes a fake author with every check green.
- **Command / output:**
  ```console
  $ grep -A3 'author:' work/test-placeholder-author.yaml
    author:
      id: your-github-handle
      name: Your Name
      type: Human
  $ cue vet -c -d '#ControlCatalog' github.com/gemaraproj/gemara@v1.6.0 work/test-placeholder-author.yaml; echo $?
  0
  ```
- **Severity:** slowing · **Source:** documents
- **Could a newcomer tell they were wrong?** Only if they notice the
  placeholder themselves; neither docs nor validator points at it.
- **Proposed fix:** In Step 1, one sentence: "Replace the author id and
  name with your own before you validate." The three "Notice three things"
  bullets are the natural place.

## F-07 · The how-to guide assumes a threat catalog and external catalogs already exist
- **Step:** Tutorial "Next steps" → Control Catalog Guide, Step 0–1.
- **Expected:** A bridge from the two-control tutorial file to a real
  catalog.
- **Happened:** The guide continues a `SEC.SLAM.CM` scenario, assumes a
  threat catalog already exists, references `file://threats.yaml` and two
  FINOS CCC catalogs on `hub.grc.store`, and introduces
  `mapping-references`, `imports`, and `threats` before any validation
  happens at Step 4. A newcomer arriving from the tutorial has none of
  these files and no instruction to create or fetch them.
- **Command / output:** No command to run; the friction is in the reading
  path. Guide Step 0: "We continue with the container management tool
  example (SEC.SLAM.CM) and assume a threat catalog for it already exists."
- **Severity:** slowing · **Source:** concept
- **Could a newcomer tell they were wrong?** They can tell the guide is
  not written for where they are, but not which parts they may skip.
- **Proposed fix:** Mark the threat/mapping/import material as optional on
  first read, and show the minimal real catalog (metadata + groups +
  controls) validating before introducing references.

## F-08 · FAQ layer table skips Layer 4 without saying why
- **Step:** FAQ "Which layer do I start with?" table lists Layers 1, 2, 3,
  then "5-7".
- **Expected:** Seven layers, or a note where Layer 4 went.
- **Happened:** Layer 4 is explained much later ("What is Layer 4 and why
  is there no schema?"), but at the table a newcomer first meets the model
  with a missing number.
- **Command / output:** No command; FAQ table rows are `1`, `2`, `3`, `5-7`.
- **Severity:** cosmetic · **Source:** documents
- **Could a newcomer tell they were wrong?** They are left wondering
  whether they misread, which is avoidable doubt in the first five minutes.
- **Proposed fix:** Add the Layer 4 row ("Sensitive Activities — your
  existing systems; no schema") to the table itself.

## What worked (for balance)
The schema caught every structural mistake I tried, with the YAML line
named: applicability typo (`_applicabilityValidation."0-0-0"`, exit 1),
duplicate control id (`_uniqueControlIds`, exit 1), empty applicability
list (exit 1), wrong `metadata.type` (exit 1), and an unknown typo field
`objecive:` ("field not allowed", exit 1). The gap is not structural
validation. The gap is that nothing — docs or tooling — tells a newcomer
where structural validation ends and correctness begins.

---

## Deep dive: F-01, proposed documentation before / after

**Where:** Tutorial, end of Step 4 / "What you did"
(https://gemara.openssf.org/tutorials/first-control-catalog/).

**Before (current text):**

> It prints nothing again. Your catalog is valid.
>
> ## What you did
>
> You wrote a Gemara control catalog, validated it against the published
> schema, and read and fixed a validation error.

**After (proposed text):**

> It prints nothing again. Your catalog is valid — and it is worth being
> precise about what that means. Validation checks structure: required
> fields, allowed values, and references between them, like the group typo
> you just fixed. It does not check meaning. A catalog whose assessment
> requirement contradicts its own objective will still validate:
>
> ```yaml
>     title: Serve all traffic over TLS
>     assessment-requirements:
>       - id: EXAMPLE.WEB.CTL02.AR01
>         text: The service MAY serve all traffic over plain HTTP.
> ```
>
> Try it: change the text, validate again, and watch it pass. Schema-valid
> is the floor, not the finish line. Whether a requirement is testable,
> whether it matches the objective, and whether the objective is the right
> one are review questions no validator can answer for you.
>
> ## What you did
>
> You wrote a Gemara control catalog, validated it against the published
> schema, read and fixed a validation error, and saw one mistake validation
> cannot catch.

This is a small, self-contained docs contribution: one paragraph, one
runnable example the reader can reproduce in under a minute, no schema or
tooling change required.
