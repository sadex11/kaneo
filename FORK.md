# Fork notice

Personal fork of [usekaneo/kaneo](https://github.com/usekaneo/kaneo), based on **v2.50.0**.
Not intended for upstream: the maintainers closed the cross-project relation request
([#1752](https://github.com/usekaneo/kaneo/issues/1752), not planned; earlier attempt
[#1784](https://github.com/usekaneo/kaneo/pull/1784) was not merged).

## Changes

### Link tasks from other projects in the relation picker

The API already accepts task relations across projects of the same workspace, but the
web UI picker (`apps/web/src/components/task/task-relations.tsx`) only listed tasks of
the current project.

- Picker keeps the current-project list and adds a second group, **Tasks in other projects**.
- That group is fed by the existing workspace search (`useGlobalSearch`, `type: "tasks"`,
  debounced 250 ms, limit 20), so it appears once something is typed. Ticket ids such as
  `AL-1` work too.
- Rows show their own project slug (for example `AL-1`). Current-project hits, the task
  itself and already-linked tasks are excluded from that group.
- New i18n key `tasks:relations.tasksInOtherProjects`: real text in `i18n/en-US.json`,
  English placeholder in the other locales (required by `i18n:check`).

Limits: no other-project results before typing; status icons for other-project rows use
the default icons, not that project's custom ones.

Checked with `tsc --noEmit`, `vp check`, `pnpm run i18n:check`, the `src/components/task`
tests, and manually in the UI.

## Building

Same as upstream, from the repo root: `docker build -f Dockerfile.kaneo -t kaneo-local .`
