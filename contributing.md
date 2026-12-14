# Contributing Guidelines

Thanks for helping make this list better. A few rules to keep the bar high.

## Inclusion Criteria

A server belongs here if it meets **all** of:

1. **It connects business software.** The server lets an AI assistant work with software that operators and teams already use (CRM, accounting, support, project management, documents, communication, e-commerce, marketing, HR, data). Developer tooling belongs on a different list.
2. **It ships.** The server is publicly available and documented. Beta is fine, with the status stated in the entry; announcements without a working server are not.
3. **It is official where possible.** Prefer servers published by the vendor itself and mark them 🏢. A community server is accepted only if the vendor has no published server and the repository shows activity within the last 12 months.
4. **It is usable by non-developers.** A hosted remote server, or a documented setup that an operator can follow, is preferred over code that must be built from source.
5. **It is distinguishable.** Not a thin wrapper over another entry already listed, and not a generic aggregator of other vendors' servers unless it is the vendor's own product.

## How to Submit

1. Fork this repo.
2. Add your entry to the appropriate section in `README.md`, keeping alphabetical order within each section.
3. Use this format:
   ```markdown
   - [Product MCP server](https://link) 🏢 ☁️ — One sentence describing what it connects to and what it does.
   ```
4. Use the existing legend (🏢 official, 🟢 open source, ☁️ hosted remote server, 🏠 runs locally, ⭐ editor's pick).
5. Add one line for the entry to `SOURCES.md`: the URL, the HTTP status you got, what you checked, and for GitHub repositories the last push date from `gh api repos/OWNER/REPO --jq .pushed_at`.
6. Open a PR with a brief description of why the server belongs.

## Style

- **One sentence** per entry. Describe only what the vendor page or README says. No claims you have not verified.
- Lead with what the server is, then what it covers. Neutral and factual; avoid marketing language ("revolutionary", "next-gen", "powerful").
- Link to the vendor's documentation page or the canonical GitHub repository, not a blog post, directory listing or aggregator.
- No affiliate, referral or tracking (UTM) links.
- State beta, preview or plan requirements when the source does.
- ⭐ is reserved for a handful of entries chosen by the maintainers; do not add it to your own submission.
- No duplicates across sections.

## What Will Get Rejected

- Servers that have not shipped or have no public documentation.
- Community servers where a vendor-published server exists.
- Archived repositories or projects with no activity in the last 12 months.
- Marketing pages with no working product, and listings of servers sold by third-party aggregators.
- Developer-only tooling (IDE helpers, code hosting, CI/CD).
- Lists of servers (link those in "Related Lists" instead).

## Removal Policy

Entries may be removed if they:
- Are archived or abandoned (no activity for 12+ months for community servers).
- Are replaced by a vendor-published server (community entries only).
- Are discontinued, or the page no longer loads.

If you spot a stale or incorrect entry, open an issue.

## Security

Connecting an assistant to business data carries risk. Do not submit servers that ask users to paste long-lived admin credentials into untrusted tools without saying so in the entry. Report suspected malicious servers by opening an issue.

## Code of Conduct

Be respectful. Disagree on substance, not people. Maintainers reserve the right to close PRs and lock discussions that violate this.
