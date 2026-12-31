# Project Pulse implementation plan

## Goal

Create a small static dashboard that helps contributors see active projects, owners, current status, recent activity, and priority/risk at a glance. The interface should be polished, responsive, accessible, and backed by local JSON data. The **Run Project Pulse Dashboard** VS Code launch configuration must start an HTTP server rooted at `app/` and open `index.html`, rather than showing a directory listing.

## File assignments

| File | Owner | Scope |
| --- | --- | --- |
| `app/index.html` | Coder | Create the semantic page titled **Project Pulse**, link `styles.css`, load `project-data.json`, and render each project as a `.project-card`. Show name, owner, status, `recentActivity`, and priority. Include meaningful headings/labels and loading, empty, and data-load-error feedback. |
| `app/styles.css` | Designer | Create the visual system and responsive layout for the dashboard and cards. Include `.dashboard` and `.project-card` hooks, clear status/priority treatments, readable spacing and contrast, rounded cards (`border-radius`) and subtle depth (`box-shadow`); account for narrow screens and keyboard/focus visibility. Coordinate selectors with the Coder before implementation. |
| `app/project-data.json` | Coder | Supply a top-level `projects` array with multiple representative entries. Each entry has `name`, `owner`, `status`, `recentActivity`, and `priority`; use concise, contributor-friendly content and consistent status/priority values. |
| `.vscode/launch.json` | Coder | Add strict JSON for **Run Project Pulse Dashboard**. Launch `python3 -m http.server 5500` with working directory `${workspaceFolder}/app`; configure `serverReadyAction` to open `http://localhost:%s/index.html` when the server is ready. |

## Responsibilities

- **Designer:** Define the information hierarchy, card layout, responsive behavior, accessible color/contrast and focus states, status/priority visual language, and the CSS selectors needed by the page. Own only `app/styles.css`; agree on the `.dashboard` and `.project-card` hooks before work proceeds.
- **Coder:** Implement the HTML/data integration, representative JSON content, and VS Code launch configuration within the listed file assignments. Match the agreed design hooks, handle data loading and its failure/empty states, and validate the integration.
- **Orchestrator:** Keep file ownership explicit, communicate the shared HTML/CSS hooks and data contract, then verify the integrated deliverable against this plan. Do not assign overlapping edits without sequencing them.

## Ordered phases and dependencies

1. **Confirm the contract.** Use the brief as the source of truth: static app, exact field names, `.dashboard`/`.project-card` hooks, title, server command, working directory, and launch URL. Designer and Coder confirm the markup/style hooks and data shape before parallel implementation.
2. **Build in parallel after the contract is fixed.**
   - Designer creates `app/styles.css`.
   - Coder creates `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`.
   - These scopes do not overlap. The index and data can be developed together because their JSON schema is specified above; the stylesheet can be developed alongside them because the required shared class hooks are agreed in Phase 1. The launch file is independent of the UI and data.
3. **Integrate and validate sequentially.** Coder/Orchestrator check that the HTML consumes the agreed JSON fields, applies the Designer's selectors, and can be opened using the launch configuration. Fix integration issues in the owning file, then repeat the checks.

## Dependencies, risks, and edge cases

- The page depends on the data contract (`projects` and the five required fields); keep property names identical in JSON and rendering code.
- Fetching `project-data.json` should be tested over HTTP. Opening `index.html` directly as `file://` may block JSON fetches, so use the provided server launch configuration for the expected experience.
- Handle missing/empty project lists and failed JSON requests with visible, understandable feedback rather than an empty or broken dashboard.
- Keep status and priority legible without relying on color alone; retain semantic labels and sufficient contrast at mobile widths.
- The launch configuration depends on the Python 3 executable and a free port 5500. If the port is occupied or Python is unavailable, report the launch limitation and adjust only with an explicit, coordinated alternative.
- No framework, package manager, build step, or external data service is present or required; keep the deliverable static and dependency-free.

## Validation expectations

1. Confirm all four assigned files exist and `app/index.html` has the exact title **Project Pulse**, references `styles.css` and `project-data.json`, and renders each entry using `.project-card` with status, `recentActivity`, and priority visible.
2. Parse both JSON files with `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`; verify the data has a top-level `projects` array and every project has all five required fields. Confirm the launch name, `python3 -m http.server 5500`, `cwd` rooted at `${workspaceFolder}/app`, and URL ending in `/index.html`.
3. Inspect `app/styles.css` for `.dashboard`, `.project-card`, `border-radius`, `box-shadow`, responsive rules, visible focus treatment, and readable status/priority cues.
4. Start **Run Project Pulse Dashboard** in VS Code. Confirm the browser opens `http://localhost:5500/index.html`, displays the Project Pulse UI and multiple project cards (not a directory listing), and verify at a narrow viewport. Stop the preview server after checking.
5. Exercise the empty/error presentation by temporarily testing empty or unavailable data during development, then restore the representative JSON. Recheck the ordinary populated state afterward.
6. The repository's Step 2 workflow checks this plan's required references and terms; the Step 3 workflow checks app file existence, required content, both JSON parses, and launch-name/target phrases. Treat those automated checks as a baseline; the browser/launch check above is also required because phrase checks cannot prove that the app actually opens and renders.

## Open questions

- None blocking implementation. Project names and example statuses/priorities can be chosen as representative sample data because the brief does not prescribe specific projects.
