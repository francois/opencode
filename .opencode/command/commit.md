---
description: jj describe + new and push
model: opencode/kimi-k2.5
subtask: true
---

commit and push

Set the change description with `jj describe` before creating a new change.

- For short messages: `jj describe -m "message"`
- For long text:
  ```
  cat <<'EOF' | jj describe --stdin
  <message>
  EOF
  ```

Then run `jj new` to create a new change. After `jj new`, `jj st` should report an empty working-copy change.
To verify the previous change was recorded correctly, use `jj show --summary @-`.

make sure it includes a prefix like
docs:
tui:
core:
ci:
ignore:
wip:

For anything in the packages/web use the docs: prefix.

prefer to explain WHY something was done from an end user perspective instead of
WHAT was done.

do not do generic messages like "improved agent experience" be very specific
about what user facing changes were made

if there are conflicts DO NOT FIX THEM. notify me and I will fix them

## JJ STATUS

!`jj st`

## JJ DIFF

!`jj diff`

## JJ LOG

!`jj log -r ::@`

## JJ SHOW SUMMARY @-

!`jj show --summary @-`
