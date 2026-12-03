Review the pull request in the trigger info above with the pr-review skill. Use its
`url`. Follow the skill exactly and post with its script. If the review started and
you cannot finish it, run the script's `fail` command before you stop, so the check
does not stay in progress; a skip or exit code 3 from the script is not a failure.
Last of all, whatever happened, run `paradev workspaces sleep "$SUPERSET_WORKSPACE_ID"`.
