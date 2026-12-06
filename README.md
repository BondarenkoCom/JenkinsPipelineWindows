# Windows CI automation with PowerShell

Historical PowerShell script for coordinating Windows-based test preparation with Jenkins and GitLab CI.

## What to inspect

[`Pipeline.ps1`](Pipeline.ps1) illustrates:

- branch and commit-based execution conditions;
- GitLab API queries for pipeline and job status;
- selecting jobs and checking upstream pipeline results;
- preparing test files in a Windows execution environment.

## Status and limitations

This script was written for a specific CI environment. It is not a portable Jenkins pipeline or a ready-to-run installer. Paths, credentials, job names and infrastructure assumptions must be reviewed and adapted before reuse. No current execution or compatibility guarantee is provided.

Use only in an authorized test environment. Keep credentials outside version control and review file-copy and other filesystem operations before running any automation.
