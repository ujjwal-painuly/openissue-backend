# OpenIssue — simple product workflow

OpenIssue helps a small software team keep bugs and tasks organised.

## The user's journey

1. **Sign up or sign in.** Each person has their own account.
2. **Create a project.** Use a project for one app, product or codebase. In the API, this is called a repository.
3. **Open an issue.** Give it a short title, explain what happened or what needs to be done, and choose a priority.
4. **Assign the work.** The project owner can add an existing user as a member. An issue can be assigned to the project owner or a member.
5. **Discuss the work.** Keep questions and progress notes in the issue's comments.
6. **Update the status.** Use Open, In progress, Resolved or Closed to show where the work stands.

## Keep the first screen simple

A future browser interface should show only the essential actions first:

- **Projects:** project name and a short description.
- **Issues:** title, status, priority and assignee.
- **Issue details:** description, comments and a clear status update action.
- **Create issue:** title, description and priority; labels and assignment can be optional.

Keep advanced filters (assignee, labels, search and sort), project visibility and member management in secondary controls. Do not ask a new user to understand MongoDB IDs, JWT tokens or API route names.

## Current implementation boundary

This repository contains the Node.js/Express backend API and an informational service homepage. It does not include a browser dashboard or a React frontend. A frontend must be developed and deployed separately.

The API already provides registration/login, project (repository) creation, member access, issue creation/listing, issue updates, comments and dashboard summary. The current member endpoint accepts an existing user's ID directly; email invitations are not implemented.

## Suggested build order for the missing browser interface

1. Sign in / create account.
2. My projects list and create-project form.
3. Project issue list with only status and priority filters initially.
4. Issue details with comments and status updates.
5. Owner-only member management.
6. Add advanced search, labels, assignment controls and invitation emails later.

This keeps the everyday workflow understandable without removing the backend's existing capabilities.
