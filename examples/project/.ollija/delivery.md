# Delivering a change

Read the plan's owner-selected target, route and editable Delivery Exceptions.
An on-request target leaves delivery to a separate owner request. For an
authorized release, use the host, worktree, checks, remote, environments and
branches in [the project contract](project.yaml).

1. Verify the plan with `ollija annotate-plan PLAN --check`. Run the project
   checks and record the candidate commit and results.
2. For a staged route, check whether staging is occupied. Use the selected
   branch or exact-commit transport, then verify the deployed revision and
   required behavior. A staging target ends there.
3. For an authorized production target, deliver the verified revision by the
   selected route. Direct delivery goes to production. Confirm the live
   revision and required activation.
4. If cleanup is authorized, remove only the registered, clean, unlocked
   canonical worktree at the verified production revision. Preserve branches.
