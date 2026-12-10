# Workflow publishing

GitHub is the workflow CMS. Publish through a pull request in this template repository.

1. Put the ComfyUI workflow JSON under `workflows/`. Every JSON in that directory must have exactly one entry in root `catalog.json`.
2. Add the catalogue entry, and its set in `website.json` if it starts a new folder (see "Template page" below), in the same PR: stable `id`, exact `file` path, title, description, model, output, tags, `status: "published"`, `publishedAt` (UTC ISO date), difficulty (`Beginner` or `Advanced`), and nonempty `inputs`/`outputs` arrays (`Text`, `Image`, `Video`, `Audio`, `Reference pack`). Notes are optional. `body` is optional Markdown shown on the workflow's website page (headings, lists, bold, links; no HTML tags; under 20,000 characters); `description` stays the one-line summary. `settings` is an optional ordered list of recommended settings shown collapsed on the page: `[{ "label": "Sampler", "value": ["lcm", "euler"] }]`. A value is one string or a list of up to 12 alternatives; labels are unique, plain text, no HTML. Cover images are not accepted by the platform importer yet; omit `coverImage`. Do not include credentials, personal paths or private prompts.
3. Preserve existing IDs and publication dates when updating a workflow. Dates describe original publication, not the latest edit. A new workflow needs a real nonfuture date so website Recent/New works.
4. Run the shared catalogue validator before pushing. The `catalog-check` GitHub Actions job uses the same validator and is required before merging; it checks complete file coverage, metadata, safe paths and JSON structure without building the website.
5. Merge the passing PR, then follow "Update the website" below. Adding or changing a workflow isn't finished until you have checked the website or told the owner what it is waiting for.

Never add workflow JSON without catalogue metadata, bypass the required check, or publish directly to the platform's generated catalogue. Workflow relationships and optional guide links remain platform-managed. Workflow updates must not modify unrelated template/runtime configuration. Registry entries for the workflow's own models are related.

Local validation: run `npx --yes --package=https://codeload.github.com/Hearmeman24/comfyui-qwen-template/tar.gz/066a32758d4f883bc068656c27fd3a486649eacd catalog-check --root . --base-ref "$(git rev-parse origin/master)"`. CI uses this exact pinned contract.

## Update the website

hearmemanai.com doesn't read this repository. It serves its own exact copies of the workflow files, with their prompts, notes and settings. One CircleCI job in the private `Hearmeman24/hearmemanai-platform` repository (`.circleci/publish-workflows.yml`, in its own CircleCI project) makes them. Whenever you add or change a workflow, make sure the website gets it.

Before you start, read "Free workflow updates" in that repository's current instructions. They win over this section: `gh api -H "Accept: application/vnd.github.raw" repos/Hearmeman24/hearmemanai-platform/contents/.claude/skills/staging-ops/SKILL.md`. If that section is missing or you can't read it, stop and tell the owner.

### What to change

- **A workflow already on the website:** normally only its JSON. There is no ledger, hash or version file to update. Keep its `id`, `file` and `publishedAt`.
- **Its models:** see "Model registry".
- **Its recommended settings or notes:** change `settings` or `notes` in `catalog.json`. They are published with the workflow.
- **Any other `catalog.json` text** (title, description, `body`, tags and so on): it's built into the website, so it also needs a platform PR and release.
- **A new workflow:** add its JSON, its one `catalog.json` entry and its models here. Publishing skips it until a platform PR adds it (`import-workflows.mjs --add`, which also updates the template page). That needs the owner's yes, then a release the owner approves. Ask the owner, and say it isn't on the website yet.
- **A new model set, or a changed flag, default or precision switch in `template.json`:** update `website.json` in the same PR (see "Template page" below). Publishing updates the page.
- **Moving, renaming or removing a workflow's file, or changing its `id`:** get the platform change agreed first. If the workflow is on the website, every publish from this repository fails until that platform PR merges.

A missing or extra `catalog.json` entry stops every publish from this repository, even for a workflow that isn't on the website. So does one failing workflow that is on the website.

### Template page (`website.json`)

The page `https://hearmemanai.com/runpod-templates/wan-2-2/` lists this template's model sets, workflow counts and environment variables. The platform builds them from `template.json` (flags, folders, defaults, precision switches), `catalog.json` (workflows) and `website.json` (the words). Never edit counts, variable names or defaults by hand in the platform.

- **Sets:** one entry per group of workflows shown on the page: `{ "folder": "<folder under workflows/>", "label": "...", "description": "..." }`. A workflow belongs to the set with the longest folder that holds it (`"."` holds only top-level files), and every workflow in a set must come from one flag. Every workflow in `catalog.json` must fall in a set.
- **`environment`:** a `description` (and optional `label`) for every flag that installs workflows and every `swap_groups` variable. Add `defaultValue` only when RunPod's template form presets a different value than the pod's own default.
- **`hidden`:** flags that install no listed workflows (extra models only).
- **`extraEnvironment`:** variables the template reads elsewhere (tokens, CivitAI, registry switches), written out in full. A group titled `Model selection` adds to that group.

Publishing builds the page from the merged commit and puts it live with the workflows, on staging then production, within minutes. No platform PR or release is needed. If the page can't be built (a workflow in no set, a flag without words, or words for a variable the template doesn't have), this repository publishes nothing until it is fixed, and the run's log says which. To check before merging, run from the platform repository: `node --import tsx apps/website/scripts/template-cms/template-pages.ts --source-root <this checkout> --repository Hearmeman24/comfyui-wan --check`. It fails with the same reason. When it only reports that the copy built into the site differs, that is expected: visitors get the live page.

### Model registry (`src/models_registry.json`)

Every model file an active node uses needs one entry. The template uses this file too, so it must also pass this repository's checks.

```json
"example_lora.safetensors": {
  "url": "https://huggingface.co/<owner>/<repo>/resolve/main/<path>/example_lora.safetensors",
  "subdir": "loras"
}
```

- **Key:** the model's filename, exactly as the workflow uses it. Two entries whose keys end in the same filename can make it ambiguous, and then the import fails.
- **`url`:** a direct HTTPS download from Hugging Face (`/<owner>/<repo>/resolve/<revision>/<path>`), or from civitai.com or civitai.red (`/api/download/models/<number>`). Never put a token or key in it. The import checks every link and the filename it serves. Gated Hugging Face models are allowed.
- **`subdir`:** the model's folder. If the workflow selects `folder/example_lora.safetensors`, use `loras/folder`. With no folder in the workflow, use just `loras`.
- **Same PR:** put registry and workflow changes together.
- **Changing only a link:** the website keeps its built-in links while the workflow still matches the version its built-in copy came from. Ask for a platform change. Don't edit the workflow just to force an update.

### Publish and check

1. **Start:** every push to `master` starts the job. It compares this repository's latest commit with the one production publishes. It publishes if `workflows/`, `catalog.json`, `src/models_registry.json`, `template.json` or `website.json` changed, or if it can't tell; otherwise, it stops early. It also builds the template page and publishes it with the workflows; a page it can't build stops this repository's publish, and the log names the fix. It publishes to staging first, then to production if staging worked. One run covers all four template repositories, and CircleCI may skip an older waiting run. That's safe, because the next run checks every repository again.
2. **Watch:** open your run, or a newer one, on the [publishing project's page](https://app.circleci.com/pipelines/circleci/32X8cuEZM12jEx8zikBAvi/5BYfphYG1BGmx7W4nXRLDN). If you can't open it, use step 4 to check that the change went live, and tell the owner you couldn't see the run. For each repository it publishes, the log should show "Published to production."
3. **If it fails:** production keeps this repository's current version, and the other repositories can still publish. The reason is in the log under this repository's name. Fix source problems here in a new PR; merging it tries again. The only check on a workflow's text is Gitleaks, which looks for API keys. If it finds one, this repository's update stops, and the log gives the file and line, not the key. Remove the key here and tell the owner to replace it, because this repository is public and the key stays in its history. For a false alarm, tell the owner. Never hide a key to get past the check, or loosen the check. After a platform fix merges, the job needs a new manual run from its `main`, because CircleCI's "Rerun" keeps the old code. Ask the owner if you can't start one.
4. **Check production:** open `https://hearmemanai.com/data/workflow-updates/wan-2-2.json` (cached for about a minute). Check that `workflows` contains the workflow's `id`. After `git fetch origin master`, its `commit` must be your merge commit or a later one that includes it: `git merge-base --is-ancestor <your-merge-commit> <commit>`. If you changed none of the paths in step 1, an older commit is fine. A 404 means nothing from this repository is live yet: tell the owner.
5. **Check the page:** open `https://hearmemanai.com/comfyui-workflows/<id>/`. Check that the preview, settings, notes and model links are right, and that the downloaded JSON has your change. The download must match the file in this repository byte for byte, at the commit from step 4.
6. **Report to the owner:** say what is live in production and what is waiting for a platform PR or release. Never say the website is updated just because a run started or passed.
7. **To undo an update:** revert it here in a new PR. Merging that publishes the earlier version again. Check production the same way.

Follow the platform repository's `AGENTS.md` for any change there. Never merge a platform PR or request, approve or start a production release without the owner's yes.
