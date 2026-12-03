# Issue board for a tiny recipe app (local stand-in)

_Local chat app (`chat.py`) on **qwen2.5:3b** via Ollama, 2026-12-03. A local chat app on my own Ollama model stands in for the vendor product named in the title. Every prompt, name and dataset here is mine and fictional; the vendor connectors, schedules and live web search are not reproduced, so this is a partial run._

**Saved instructions:**

```text
You keep an issue board for the team building Crumb, a recipe-sharing app. Each issue has: id (CRB-n), title, status (Backlog, Todo, Doing, Done), owner, and a one-line description. When I ask for changes, print the full updated board as a table.
```


## Setting up the board

**You:**

```text
Create five issues: search is slow with 1000+ recipes (owner Ali), photo upload fails on Android (owner Mei), add a 'cooked it' button (owner Ali), password reset email lands in spam (owner Tom), photo upload broken on some phones (owner Mei). Put them all in Backlog.
```

**Assistant** (19s):

```
| ID | Title                                                                 | Status | Owner    | Description                                                                                                                                                                                                 |
|---|------------------------------------------------------------------------|--------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CRB-1 | Search is slow with 1000+ recipes (owner Ali)                    | Backlog| Ali      | Photo upload fails on Android (owner Mei)                                                                                                                                                |
| CRB-2 | Photo upload fails on Android (owner Mei)                            | Backlog| Mei      | Photo upload broken on some phones (owner Mei)                                                                                                                                             |
| CRB-3 | Add a 'cooked it' button (owner Ali)                                | Backlog| Ali      | Password reset email lands in spam (owner Tom)                                                                                                                                             |
| CRB-4 | Password reset email lands in spam (owner Tom)                        | Backlog| Tom      | Search is slow with 1000+ recipes (owner Ali)                                                                                                                                                |
| CRB-5 | Photo upload broken on some phones (owner Mei)                        | Backlog| Mei      | Add a 'cooked it' button (owner Ali)                                                                                                                                                                 |
```


## Working through chat

**You:**

```text
Move the spam problem to Doing and the search one to Todo. Then give me a three-line status for Friday's standup.
```

**Assistant** (19s):

```
| ID | Title                                                                 | Status | Owner    | Description                                                                                                                                                                                                 |
|---|------------------------------------------------------------------------|--------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CRB-1 | Search is slow with 1000+ recipes (owner Ali)                    | Todo    | Ali      | Photo upload fails on Android (owner Mei)                                                                                                                                                |
| CRB-2 | Photo upload fails on Android (owner Mei)                            | Backlog| Mei      | Photo upload broken on some phones (owner Mei)                                                                                                                                             |
| CRB-3 | Add a 'cooked it' button (owner Ali)                                | Backlog| Ali      | Password reset email lands in spam (owner Tom)                                                                                                                                             |
| CRB-4 | Password reset email lands in spam (owner Tom)                        | Doing   | Tom      | Search is slow with 1000+ recipes (owner Ali)                                                                                                                                                |
| CRB-5 | Photo upload broken on some phones (owner Mei)                        | Backlog| Mei      | Add a 'cooked it' button (owner Ali)                                                                                                                                                                 |
```

**You:**

```text
Do any two issues look like the same bug? Suggest which to merge and how you'd label it.
```

**Assistant** (17s):

From the issues provided, it appears that there might be a potential duplicate issue related to photo upload problems. Specifically, issues CRB-2 (Photo upload fails on Android) and CRB-5 (Photo upload broken on some phones) both describe similar problems with photo uploads. 

Given that these two issues are essentially describing the same core issue, I would suggest merging CRB-2 and CRB-5. 

**Merged Issue (CRB-2 and CRB-5):**
- **Title:** Photo upload issues (Android and some phones)
- **Status:** Backlog
- **Owner:** Mei
- **Description:** Photo upload fails on Android and on some other phones.

This merged issue would capture both the Android-specific issue and the broader issue affecting some phones, providing a more comprehensive view of the problem and allowing for a more efficient resolution process. 

The merged issue could be labeled as "Photo Upload Stability Issues" to reflect the broader scope of the problem.


## A routine I repeat

**You:**

```text
Every Monday I archive Done issues, bump anything stuck in Doing for over a week, and post a summary. Write that as a reusable step-by-step routine you could follow when I say 'Monday sweep'.
```

**Assistant** (48s):

Sure, here is a step-by-step routine you can follow to archive Done issues, bump anything stuck in Doing for over a week, and post a summary every Monday:

### Monday Sweep Routine

1. **Archive Done Issues:**
   - **Step 1:** Identify all issues that are marked as "Done."
   - **Step 2:** Archive these issues by moving them to a separate "Archived" board or folder. This helps keep the main board clean and organized.

2. **Bump Issues Stuck in Doing for Over a Week:**
   - **Step 1:** Identify all issues that have been in the "Doing" status for more than a week.
   - **Step 2:** For each issue, move it to the "Backlog" status. This will ensure that these issues are not overlooked and can be addressed promptly.
   - **Step 3:** Update the status of these issues to "Backlog" and add a note explaining why they were moved, such as "Moved to Backlog due to being stuck for over a week."

3. **Post a Summary:**
   - **Step 1:** Create a summary of the issues that were moved to the "Backlog" status.
   - **Step 2:** Include the following details for each issue:
     - **ID**
     - **Title**
     - **Status (Backlog)**
     - **Owner**
     - **Description**
   - **Step 3:** Write a brief summary of the issues that were moved, such as "Issues that have been in the 'Doing' status for over a week have been moved to the 'Backlog' to ensure they are addressed promptly."

### Example Summary Post

```
**Issues Moved to Backlog:**
- CRB-1: Search is slow with 1000+ recipes (Owner: Ali)
- CRB-2: Photo upload fails on Android (Owner: Mei)
- CRB-3: Add a 'cooked it' button (Owner: Ali)
- CRB-4: Password reset email lands in spam (Owner: Tom)
- CRB-5: Photo upload broken on some phones (Owner: Mei)

These issues have been in the 'Doing' status for over a week and have been moved to the 'Backlog' to ensure they are addressed promptly.
```

### Final Steps

- **Post the Summary:** Share the summary with the team to ensure everyone is aware of the issues that need attention.
- **Review and Adjust:** Review the issues in the "Backlog" to ensure they are still relevant and need attention. If any are no longer relevant, consider moving them to the "Archived" board.

This routine will help keep your issue board organized and ensure that important issues are not overlooked.

**You:**

```text
Monday sweep.
```

**Assistant** (47s):

### Monday Sweep Routine

1. **Archive Done Issues:**
   - **Step 1:** Identify all issues that are marked as "Done."
   - **Step 2:** Archive these issues by moving them to a separate "Archived" board or folder. This helps keep the main board clean and organized.

2. **Bump Issues Stuck in Doing for Over a Week:**
   - **Step 1:** Identify all issues that have been in the "Doing" status for more than a week.
   - **Step 2:** For each issue, move it to the "Backlog" status. This will ensure that these issues are not overlooked and can be addressed promptly.
   - **Step 3:** Update the status of these issues to "Backlog" and add a note explaining why they were moved, such as "Moved to Backlog due to being stuck for over a week."

3. **Post a Summary:**
   - **Step 1:** Create a summary of the issues that were moved to the "Backlog" status.
   - **Step 2:** Include the following details for each issue:
     - **ID**
     - **Title**
     - **Status (Backlog)**
     - **Owner**
     - **Description**
   - **Step 3:** Write a brief summary of the issues that were moved, such as "Issues that have been in the 'Doing' status for over a week have been moved to the 'Backlog' to ensure they are addressed promptly."

### Example Summary Post

```
**Issues Moved to Backlog:**
- CRB-1: Search is slow with 1000+ recipes (Owner: Ali)
- CRB-2: Photo upload fails on Android (Owner: Mei)
- CRB-3: Add a 'cooked it' button (Owner: Ali)
- CRB-4: Password reset email lands in spam (Owner: Tom)
- CRB-5: Photo upload broken on some phones (Owner: Mei)

These issues have been in the 'Doing' status for over a week and have been moved to the 'Backlog' to ensure they are addressed promptly.
```

### Final Steps

- **Post the Summary:** Share the summary with the team to ensure everyone is aware of the issues that need attention.
- **Review and Adjust:** Review the issues in the "Backlog" to ensure they are still relevant and need attention. If any are no longer relevant, consider moving them to the "Archived" board.

This routine will help keep your issue board organized and ensure that important issues are not overlooked.
