## List of TODO tasks for llm-tool-brave

* llm 0.32 follow-ups. 0.10.0 made the plugin 0.32-compatible (Brave_ tool
  prefix for llm -c continuation, api_key scrubbed from persisted toolbox
  config); 0.11.0 raised the floor to llm>=0.32.1 and Python>=3.11. Three
  optional 0.32-era features remain; the current floor allows all three:
  - PauseChain (llm>=0.32): raise llm.PauseChain from expensive/slow tools for
    human approval before the request is sent - e.g. answers() with
    enable_research=True burns a pricier Answers-plan query and can run for two
    minutes. Could be a constructor flag like Brave(confirm="answers,places").
  - llm_tool_call parameter (llm>=0.32): reserved tool-method parameter carrying
    the unique tool_call_id, never shown to the model. Use it as the
    BRAVE_UNTRUSTED_CONTENT marker id and as an error-dict correlation tag; see
    the TODO(llm>=0.32) comments in llm_tool_brave.py.
  - prepare() lifecycle hook (llm>=0.31) - analyze first whether it is worth it:
    could fail fast on a missing API key before the model burns a turn, but it
    runs even for llm tools listings, which currently work without any key.
    NB: llm<0.37 runs prepare() once per method of a multi-method toolbox
    (9 runs for Brave("all")); llm 0.37 runs it once per instance (llm#1761).
    So prepare() must be idempotent, or the plugin must require llm>=0.37.

* Release workflow: move publish.yml to the llm-openai-codex model
  (../llm-openai-codex/.github/workflows/publish.yml, README "Releasing").
  Why: `on: release` needs a person to create the GitHub release first, which
  needs a gh token with Contents: write. The local fine-grained token is
  read-only (HTTP 403 at v0.11.0; release was made on the web). Codex needs
  only `git push` of the tag (SSH key) - no local gh, no write token.
  Codex model:
  - trigger `on: push: tags: ["v[0-9]+.[0-9]+.[0-9]+"]`.
  - last job `release` (needs: publish) runs `gh release create` with the
    workflow GITHUB_TOKEN, `permissions: contents: write` on that job only.
    Must stay in the same workflow: a release made with GITHUB_TOKEN starts
    no other workflow, so a separate `on: release` publisher never runs.
  - notes from git: bump commit body, subjects since previous tag, compare link.
  - permissions per job: workflow `contents: read`, `id-token: write` only on
    publish. OLD (brave now): id-token: write workflow-wide, test jobs too.
  - no uv cache in the upload job (cache poisoning).
  - newer actions: checkout@v7, setup-python@v7, setup-uv@v10.3.0 (full pin:
    no major tags since v8). Brave v5/v6/v6 likely cause the DEP0169 warnings.
  Keep from brave: tag-check job (vX.Y.Z pattern + equals v+version, before
  tests), UV_NO_EDITABLE=1 job-wide (codex still has the `--no-editable` +
  plain `uv run` defect), test-lowest in publish.
  Then: README release procedure (tag push only; failure before upload =>
  delete tag, fix, re-tag; only release job failed => re-run it). Decide:
  annotated tag + "Release vX.Y.Z" (brave now) or codex lightweight tag +
  "bump: vX.Y.Z" whose body starts the release notes.

* Based on llm-tool-brave create llm-tool-bx which will simply use 'bx' CLI tool instead of http api
  - plan to be defined...

* Stage two untrusted-content hardening:
  - add broader recursive coverage for all brave response fields that can contain external page text
  - consider a fuller warning mode for fetched/full-page content if that endpoint is added later
  - detect/log suspicious prompt-injection phrases for debugging without blocking legitimate results
  - harden marker sanitization against homoglyph and zero-width spoofing patterns, following the fuller openclaw-style approach
  - add compatibility tests using captured brave response fixtures for context, web, news, images, videos, and places
