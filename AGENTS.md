# Linear

Members log customer requests from records and selected text, and see request counts on companies.
Workflows manage issues and react to issue changes through Linear's GraphQL API at
`https://api.linear.app/graphql`.

## Connections and project triggers

- Record actions, text selections and widgets act as the member. Workflows and their option
  pickers use the workspace connection. A user-scoped picker could offer a team the workflow
  cannot access.
- Project triggers register a webhook for the project's team. Keep the project ID check in
  each trigger or unrelated issues from the same team will start runs.
