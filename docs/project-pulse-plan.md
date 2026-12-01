# Project Pulse implementation plan

## Goal

Build a small static dashboard for Mona's team that shows project names, owners, statuses, recent activity, priorities, and contributor-friendly summaries in polished, accessible cards. The dashboard must run from VS Code and open the frontend rather than a directory listing.

## File assignments

| File | Owner | Responsibility |
| --- | --- | --- |
| `app/index.html` | Coder | Create semantic dashboard markup and render project cards from the JSON data. |
| `app/styles.css` | Designer | Implement the visual design, responsive layout, and accessible styling. |
| `app/project-data.json` | Coder | Supply a top-level `projects` array with realistic sample data. |
| `.vscode/launch.json` | Coder | Configure the runnable dashboard preview as strict JSON. |

The Orchestrator coordinates the phases, assigns explicit file scopes, and reviews the integrated result. The Planner provides the plan and identifies dependencies and risks. Designer owns visual hierarchy, interaction flow, accessibility, and the shared markup/CSS contract. Coder implements the dashboard behavior, data, and launch configuration, then reports validation results.

## Implementation phases

1. **Agree on the contract.** Designer specifies the dashboard layout, card structure, status and priority treatments, responsive behavior, and class names, including `.dashboard` and `.project-card`. Agree on the JSON shape: each project has `name`, `owner`, `status`, `recentActivity`, and `priority`, plus a short `summary`.
2. **Build independent files.**
   - Designer creates `app/styles.css` with a responsive card layout, clear typography, status badges, priority treatment, rounded corners, and shadows. Status must be communicated by text as well as color.
   - Coder creates `app/project-data.json` with multiple projects and the agreed fields.
   - Coder creates `.vscode/launch.json` with a configuration named `Run Project Pulse Dashboard`, `cwd` set to `${workspaceFolder}/app`, and the command `python3 -m http.server 5500`. Add a `serverReadyAction` that opens `http://localhost:%s/index.html`. Verify the chosen launch type supports this action in the Codespace.
3. **Implement the page.** Coder creates `app/index.html` with the exact title `Project Pulse`, links `styles.css`, and fetches `project-data.json`. Render one `project-card` per project, showing all required fields and the summary. Use semantic HTML and insert data as text rather than HTML. Show clear loading, empty, and error states, including a helpful message if the data cannot be loaded.
4. **Review and integrate.** Designer reviews the completed page for accessibility, visual consistency, and responsiveness; Coder addresses behavior, data, or launch issues. The Orchestrator coordinates any fixes without overlapping file ownership and checks the integrated result.

## Dependencies and parallel work

- The class and data contracts come first: the stylesheet and page must agree on class names, and the page must understand the JSON fields.
- After the contract is agreed, Designer can work on `app/styles.css` in parallel with Coder's work on `app/project-data.json` and `.vscode/launch.json`; these scopes do not overlap. The launch configuration can also be prepared earlier.
- Coder builds `app/index.html` after the design and data contracts are agreed. Integration and visual review follow the page implementation. Any edits to the same file must be sequential.

## Validation expectations

- Parse both JSON files with `python3 -m json.tool`; verify each project contains the required fields and a useful summary.
- Serve `app/` over HTTP and verify that `/index.html`, `styles.css`, and `project-data.json` load successfully; confirm the page renders each project's actual data.
- In VS Code, run **Run Project Pulse Dashboard** and verify that the browser opens `index.html`, not a directory listing. Stop the preview afterward.
- Check a narrow viewport and a wider screen, readable contrast, semantic headings, visible keyboard focus, and status text that does not rely on color alone.
- Exercise empty data, a failed fetch, and malformed or incomplete data; the user should see an understandable state rather than a blank or misleading dashboard.
- Confirm `.dashboard`, `.project-card`, `border-radius`, and `box-shadow` are present in the stylesheet and that the page references the required stylesheet and data file.
- Report results and remaining risks to the Orchestrator; the learner controls staging, committing, and pushing.

## Risks

- Opening the HTML directly may prevent the JSON fetch; use the HTTP preview and surface a helpful error.
- Port 5500 may already be in use; stop the conflicting preview before retrying.
- The launch type and server-ready detection must be verified in the target Codespace rather than assumed to work.
