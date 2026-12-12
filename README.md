# WorkRadar MVP

A responsive, front-end prototype for the WorkRadar team operations dashboard.

## Run locally
1. Unzip the project.
2. Open `index.html` in a modern browser. No build step, package install, API key, or backend is required.

## Included
- Dashboard with deterministic AI-style daily brief generated from seeded demo data
- Priority feed with priority/status/source filters and text filtering
- Item detail drawer with description, blocker context and activity history
- Universal search across seeded tasks and people
- Team workload view
- Assign, Mark Done and Snooze actions (local in-memory state)
- Responsive layout and empty search state

## Prototype limitations
- Slack, Jira, GitHub, Email and Figma are simulated source labels.
- The daily brief is a deterministic summary of the seeded mock dataset, not a live LLM response.
- Actions update in-memory browser state only; there is no external write-back or persistent database.
- Refreshing the page resets the demo data.

## Suggested demo flow
1. Start on Overview and explain the AI daily brief.
2. Open the payment webhook task to show blocker context.
3. Assign it to another teammate or mark another item done.
4. Snooze a lower-priority item.
5. Use Search to find “checkout” or a teammate.
6. Visit Team to show workload and blocker distribution.
