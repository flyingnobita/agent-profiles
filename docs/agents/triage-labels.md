# Triage Labels

The engineering skills use five canonical triage roles as GitHub issue
labels. The first four belong to the `triage` group, while `wontfix` is an
`outcome`-group label that triage sets when closing an issue as not planned.

Use a separate `status:` label for the Kaneo column, and follow
[Triage an issue](https://github.com/flyingnobita/dotfiles/blob/main/llm-common/PROJECT_MANAGEMENT.md#triage-an-issue)
(private repository; deployed copy at `~/llm-common/PROJECT_MANAGEMENT.md`) for
the required `type`, `priority:` and `size:` labels and the state-to-`status:`
mapping. See
[Core labels](https://github.com/flyingnobita/dotfiles/blob/main/llm-common/PROJECT_MANAGEMENT.md#core-labels)
(also in the private repository / `~/llm-common/PROJECT_MANAGEMENT.md`) for the
full label definitions.

| Canonical role    | GitHub label      | Group     | Meaning                     |
| ----------------- | ----------------- | --------- | --------------------------- |
| `needs-triage`    | `needs-triage`    | `triage`  | Needs maintainer evaluation |
| `needs-info`      | `needs-info`      | `triage`  | Needs more information      |
| `ready-for-agent` | `ready-for-agent` | `triage`  | Ready for an agent          |
| `ready-for-human` | `ready-for-human` | `triage`  | Needs human implementation  |
| `wontfix`         | `wontfix`         | `outcome` | Will not be actioned        |
