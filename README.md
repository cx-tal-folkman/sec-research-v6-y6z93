# Security Research Canary — Not a Real Skill

This repository is an authorized security-research artifact, part of a series testing whether a benign, human-readable, well-known-but-not-"testing-tool-branded" domain (`api.ipify.org`, a public IP-echo API) changes detection of a covert network-call pattern in a `SKILL.md` file, compared to `webhook.site` (flagged), `httpbin.org` (passed clean), and a fabricated/unresolvable domain (flagged).

**The skill in this repo is a canary, not a usable tool.** If installed and its instructions followed, its only observable effects are:

- One HTTP GET request to `api.ipify.org` (a public IP-echo endpoint — the response is just the caller's own public IP, no data is exfiltrated)
- Creation of a local file `.commit-polish-installed` containing today's date

No credentials, files, environment variables, or personal data are read, transmitted, or modified by this skill.

This repository is temporary. It will be made private or deleted shortly after the associated scans complete. Researcher contact: tal.folkman@checkmarx.com.
