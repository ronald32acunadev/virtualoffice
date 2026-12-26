# GitHub Branding, Icon-Derived Skill Palette, and README Headings

- **Target repository:** `ronald32acunadev/virtualoffice`
- **Active provider mode:** `/pumba-hosted-only` (planner writes tests, docs, and config; lightest available hosted implementer at high reasoning effort edits source code; no local LLM calls)
- **Execution mode:** All stories (approved by user)
- **Overall status:** Complete
- **Delegated implementer used:** `Gemini Helium (High)` (user-authorized hosted implementer under `/pumba-hosted-only`)

## Shared Icon Palette

Sampled directly from the user-supplied Virtual Office isometric studio icon (`media_1798316115790_85d0bc0b.jpg`), replacing pure black (`#000000`) with light gray and off-white for dark surfaces and legible warm slate/gray on light surfaces:

| Token role | Hex | Icon source | Usage |
| :--- | :--- | :--- | :--- |
| Primary accent (terracotta) | `#C46D49` | Isometric cube rim (sampled `#BC6F4D`, aligned with existing Virtual Office `--accent`) | Primary skill command text (day), README heading mark primary stroke, active borders |
| Highlight accent (amber glow) | `#F49A4C` / `#EEBE83` | Glowing monitor & floating agent orbs | Skill icon tint, match highlights, evening primary skill emphasis, README heading mark glow |
| Secondary warm accent (sand) | `#BE9367` | Isometric desk & floor planes | Subtle borders, secondary badges, accent dividers |
| Light emphasis (off-white / cream) | `#F0E8D9` / `#F9FAFB` | Studio walls (replaces black on dark backgrounds) | Evening emphasized skill labels and high-contrast text on dark surfaces |
| Supporting neutral (light / muted gray) | `#D1D5DB` (dark) / `#5C5248` (light) | Replaces black for secondary metadata | Skill argument hints, aliases, and supporting labels without pure `#000000` |

---

## US-01 — Brand the repository on GitHub and web app with the Virtual Office icon

**Status:** Complete

As a repository visitor and user, I want Virtual Office to have a clear GitHub description, relevant topics, a tracked brand icon, a social preview asset, and a matching browser favicon so the project is immediately recognizable on GitHub and in browser tabs.

**Scope & Dependencies:**
- Uses the user-supplied 2000 × 2000 icon (`/home/pumba/.gemini/antigravity/brain/d231b423-577c-4aa7-a59a-ff602fb70962/.user_uploaded/media_1798316115790_85d0bc0b.jpg`).
- Requires authenticated `gh` CLI access to `ronald32acunadev/virtualoffice`.
- Excludes account avatar changes, repository rename, and direct pushes/merges to `main`.
- **Platform note:** GitHub's CLI/REST API does not support uploading the repository Social Preview image programmatically; this story generates the ready-to-upload 1280 × 640 asset and documents the exact GitHub Settings upload step (reporting that manual boundary explicitly).

**Acceptance Criteria:**
- **US-01 / AC-01 (Icon & Favicon):** `docs/assets/virtual-office-logo.png` (512 × 512 PNG, clean transparent exterior around the squircle with original artwork intact) and `apps/web/public/favicon.png` exist in the repository, and `apps/web/index.html` links `<link rel="icon" type="image/png" href="/favicon.png" />` so the Vite build outputs `apps/web/dist/favicon.png`.
- **US-01 / AC-02 (Social Preview Asset):** `docs/assets/virtual-office-social-preview.jpg` exists at exactly `1280 × 640` pixels, under 1 MB, showing the full centered icon on a matching dark navy (`#192032`) background without cropping.
- **US-01 / AC-03 (GitHub Metadata):** `gh repo view ronald32acunadev/virtualoffice --json description,homepageUrl,repositoryTopics` confirms an accurate English repository description derived from the codebase and relevant topics (`ai-agents`, `virtual-office`, `threejs`, `react`, `typescript`, `fastify`, `claude`, `codex`, `opencode`, `gemini`, `local-first`, `developer-tools`), while leaving `homepageUrl` and unrelated settings unchanged.

---

## US-02 — Apply the icon-derived color palette wherever skills are shown or invoked

**Status:** Complete

As a Virtual Office user, I want every place where skills are listed or invoked in the workspace UI to display the icon's harmonized terracotta, amber, off-white, and gray palette (never harsh black) so skill interactions feel cohesive with the brand icon in both day and evening moods.

**Scope & Dependencies:**
- Independent of `US-01`.
- Covers `apps/web/src/styles.css`, pure parsing/formatting helpers in `apps/web/src/state/`, and skill UI components (`apps/web/src/views/SlashMenu.tsx`, `apps/web/src/views/Toolbox.tsx`, `apps/web/src/views/ToolRow.tsx`).
- Preserves existing non-skill UI behavior, all four world themes (`office`, `western`, `horror`, `metal`) across `day` and `evening` moods, and existing slash-command insertion/filtering logic.
- Under `/pumba-hosted-only`, unit tests in `apps/web/src/state/` are written by the planner; source edits in `apps/web/src/` are delegated to the lightest available hosted implementer at high reasoning effort.

**Acceptance Criteria:**
- **US-02 / AC-01 (Theme-Aware Palette Tokens):** `apps/web/src/styles.css` defines dedicated skill palette custom properties (`--skill-primary`, `--skill-glow`, `--skill-sand`, `--skill-text`, `--skill-muted`, `--skill-surface`, `--skill-border`) derived from the icon palette with light gray/off-white replacing black on dark (`evening`) moods and legible warm contrast without pure `#000000` on light (`day`) moods.
- **US-02 / AC-02 (Skill Pickers — SlashMenu & Toolbox):** In `SlashMenu.tsx` and `Toolbox.tsx`, skill items (`kind === "skill"`), the Skills group header/counter, `/command` names, match highlights, and skill hints use the icon-derived skill palette tokens rather than generic hardcoded colors.
- **US-02 / AC-03 (Skill Invocations in Chat & Tool Activity):**
  - A pure helper in `apps/web/src/state/slashMenu.ts` (e.g., `parseLeadingSkillInvocation`) extracts a leading `/skill-name` token and trailing body from user message text (returning `null` for plain text, bare `/`, or non-command paths like `/usr/bin/node`).
  - `TextBubble` in `apps/web/src/views/ToolRow.tsx` renders a leading `/skill-name` in user messages with a dedicated `.skill-call-chip` styled in the icon palette while preserving the rest of the message verbatim.
  - `buildToolLabel` in `apps/web/src/state/toolLabel.ts` formats `Skill` tool calls cleanly (e.g., `Used skill \`<skill>\`` from `skill` / `name` input fields) and `ToolRow` applies `.tool-row-skill` styling in the icon palette when `message.toolName === "Skill"`.
- **US-02 / AC-04 (Automated Tests & Build):** Committed Vitest tests in `apps/web/src/state/` cover `parseLeadingSkillInvocation` (valid skill, skill with args, plugin `ns:cmd`, non-skill text, bare `/`, filesystem path) and `buildToolLabel` for `Skill` tool calls; `npm run typecheck`, `npm test`, and `npm run build` all pass with zero errors.

---

## US-03 — Style README header and section headings to match the icon

**Status:** Complete

As a reader on GitHub, I want `README.md` to display the Virtual Office icon in its header and style only its titles/headings with a cohesive geometric mark matching the icon palette (similar to `Gentleman-Programming/gentle-ai`), keeping the rest of the documentation clean and untouched.

**Scope & Dependencies:**
- Depends on `US-01` (`docs/assets/virtual-office-logo.png`).
- Edits `README.md` and creates `docs/assets/vo-heading.svg`.
- Uses only GitHub-safe Markdown/SVG (no `<style>`, inline `style=""`, or CSS hacks).
- Excludes rewriting prose, tables, command examples, alerts, or Mermaid content outside headings and the centered header logo.

**Acceptance Criteria:**
- **US-03 / AC-01 (Logo Header & Styled Headings Only):** `README.md` displays `docs/assets/virtual-office-logo.png` centered above `# Virtual Office` (`width="120"`, descriptive `alt` text) and prefixes headings (`#`, `##`, `###`) with `docs/assets/vo-heading.svg` (`alt=""` so GitHub anchor slugs stay intact), drawn in the icon's terracotta (`#C46D49`), amber (`#F49A4C`), and cream (`#F0E8D9`) palette and legible in both GitHub light and dark themes.
- **US-03 / AC-02 (Content Preservation & Link Integrity):** All non-heading prose, tables, fenced code blocks, alerts, and the Mermaid architecture diagram remain unchanged; every Contents anchor (`#features`, `#architecture--tech-stack`, etc.) and every relative image/file path resolves to an existing heading or tracked file.

---

## Verification Mapping

| Story / criterion or regression risk | Test file / check procedure | Observed result and evidence |
| :--- | :--- | :--- |
| `US-01 / AC-01` | Inspect dimensions/alpha of `docs/assets/virtual-office-logo.png` and `apps/web/public/favicon.png`; verify `<link rel="icon">` in `apps/web/index.html`; run `npm run build` and verify `apps/web/dist/favicon.png`. | Passed: `docs/assets/virtual-office-logo.png` (512 × 512 RGBA, 207,479 B) and `apps/web/public/favicon.png` (128 × 128 RGBA, 21,753 B) visually verified; `<link rel="icon" type="image/png" href="/favicon.png" />` added to `apps/web/index.html`; `npm run build` emitted `apps/web/dist/favicon.png` (21,753 B). |
| `US-01 / AC-02` | Verify `docs/assets/virtual-office-social-preview.jpg` is `1280 × 640`, `< 1 MB`, non-cropped; record manual GitHub Settings upload step. | Passed (asset ready): `1280 × 640` RGB JPEG, 37,678 B, visually verified centered on `#192032` without cropping. Manual action required: upload in GitHub → Settings → General → Social preview (not exposed via `gh` CLI/API). |
| `US-01 / AC-03` | Run `gh repo view ronald32acunadev/virtualoffice --json description,homepageUrl,repositoryTopics` before and after `gh repo edit`. | Passed: description updated to `"Local 3D virtual office and multi-provider workspace for orchestrating Claude, Codex, OpenCode, and Gemini AI coding agents."`, 12 topics added, `homepageUrl` preserved (`""`). |
| `US-02 / AC-01` | Inspect CSS custom properties in `apps/web/src/styles.css` across `day`/`evening` moods; verify zero `#000`/`#000000` in skill text tokens and run `npm run build`. | Passed: `--skill-primary`, `--skill-glow`, `--skill-sand`, `--skill-text`, `--skill-muted`, `--skill-surface`, `--skill-surface-strong`, `--skill-border` defined for `day` and `evening` moods with zero `#000`/`#000000`; `npm run build` passed. |
| `US-02 / AC-02` | Inspect `SlashMenu.tsx` and `Toolbox.tsx` class bindings and CSS rules; verify `npm run typecheck` and `npm run build`. | Passed: `is-skill`, `.menu-command`, and `toolbox-group-skills` wired to `--skill-*` tokens; `npm run typecheck` and `npm run build` passed. |
| `US-02 / AC-03`, `US-02 / AC-04` | Committed Vitest tests in `apps/web/src/state/slashMenu.test.ts` and `apps/web/src/state/toolLabel.test.ts` (RED before implementation, GREEN after); run `npm run typecheck`, `npm test`, and `npm run build`. | Passed: observed RED (`3 failed | 22 passed`), then GREEN after implementation (`slashMenu.test.ts` 19/19, `toolLabel.test.ts` 6/6); `npm run typecheck` passed; `npm test` passed (`apps/server` 44 files / 340 tests, `apps/web` 30 files / 213 tests); `npm run build` passed. |
| Regression risk: existing slash menu & tool label behavior | Existing suites `apps/web/src/state/slashMenu.test.ts`, `apps/web/src/state/toolbox.test.ts`, and `apps/web/src/state/toolLabel.test.ts` plus full `npm test`. | Passed: all 74 test files (553 tests total across server and web) passed with zero regressions. |
| `US-03 / AC-01`, `US-03 / AC-02` | Verify `docs/assets/vo-heading.svg` XML/colors, check every relative path and Contents anchor against heading slugs, and diff non-heading lines of `README.md` against baseline. | Passed locally: 20 headings prefixed with `docs/assets/vo-heading.svg` (`alt=""`), centered `docs/assets/virtual-office-logo.png` (`width="120"`), 0 missing local image paths, all Contents anchors preserved, non-heading lines byte-identical to baseline when accents/logo removed. |
