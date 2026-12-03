Review the pull request in the trigger info above with the pr-review skill. Use its
`url`. Follow the skill exactly and post with its script. If you cannot finish the
review for any reason, run the script's `fail` command before you stop, so the check
does not stay in progress. Last of all, whatever happened, run
`paradev workspaces sleep "$SUPERSET_WORKSPACE_ID"`.
