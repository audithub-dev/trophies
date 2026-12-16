# Repository conventions

This repository stores information about bugs, security advisories, and bounties discovered with the help of AuditHub tools.

- Group items by the AuditHub tool that found them. Give each item its own folder under the tool directory, for example `scout/<item>/README.md`.
- In each item's README, explain how the issue arises and what it allows at a high level. Link to the advisory for technical details when available.
- Add or update the item's row in the root `README.md` when adding or changing an item.
- Keep the README table's columns in this order: `Bug`, `Tool`, `Advisory/CVE`.
- In `Bug`, use a descriptive bug name linked to its subfolder with a relative Markdown link.
- In `Tool`, name the AuditHub tool used to find the bug.
- In `Advisory/CVE`, link to the relevant advisory or CVE. Use `Not available` if no link is available; do not invent identifiers or URLs.
