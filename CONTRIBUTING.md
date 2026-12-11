# Contributing to Awesome MCP Servers for Sales Automation

Thank you for considering a contribution. Please read these guidelines before opening a pull request. PRs that do not follow them will be closed or sent back for changes.

## Scope

We only list MCP servers that are directly useful for:

- Sales automation and outreach (LinkedIn, email, messaging)
- Lead generation and enrichment
- CRM
- Sales analytics and databases
- Scheduling and meeting workflows

Out of scope: SEO tools, general web scraping, general productivity tools, and anything not tied to a sales workflow.

## Entry Types

Every entry is one of two types.

**Open-source server:** the server code is public on GitHub.

**Hosted server:** a remote endpoint run by the maker. Server code is not public. The GitHub repo, if any, only holds docs, manifests or plugins.

## Guidelines

1. **Real and working.** The server must work and have a public repository or a live service endpoint.

2. **Minimum popularity (open-source servers).**
   - The GitHub repository must have at least **100 stars**.
   - PRs below this threshold will be closed.
   - Exemption: official servers from established products (for example HubSpot, Salesforce, Cal.com).

3. **Requirements for hosted servers.** The star rule does not apply, because stars on a docs or plugin repo do not measure the server. Instead, the PR must show all of the following:
   - A working endpoint (Streamable HTTP or SSE).
   - Public documentation for the MCP server.
   - A listing in the official MCP Registry.
   - A live product (public signup or public pricing page).

4. **What "official" means.** A server is official only if:
   - It is built and run by the product's own team.
   - The domain and GitHub organization in the PR match the product's own domain and organization.
   - The product exists and is used independently of this MCP server.
   - A thin MCP wrapper created only to be listed here does not qualify.

5. **Links.**
   - Open-source servers: link to the GitHub repository.
   - Hosted servers: link to the official MCP documentation page, or to the maker's GitHub repo if it holds the docs.
   - Do not link to a homepage, a marketplace listing, or an affiliate or tracking URL.

6. **Format.** Keep one line per entry:
   - Open-source: `- [Tool Name](github-link) - One line description.`
   - Hosted: `- [Tool Name](docs-link) - One line description. (hosted)`

7. **Description rules.**
   - Start with a capital letter and end with a period.
   - One concise line that says what the tool does.
   - Objective wording only. No marketing language such as "best", "leading", "powerful" or "all-in-one".
   - Do not include pricing, free trials, or sign-up offers.

8. **Alphabetical order.** Insert the entry alphabetically within its category, ignoring case.

9. **Stars (⭐).**
   - ⭐ is added by maintainers only. Do not add it yourself.
   - It is reserved for official servers from established product teams, or open-source projects with 500+ GitHub stars.

10. **Disclosure.**
    - If you made, work for, or are paid by the product, say so in the PR.
    - If an AI agent or tool prepared the PR, say so.
    - Undisclosed affiliation is a reason to close the PR.

11. **One tool per PR.** Do not bundle multiple tools. Check that the tool is not already listed.

12. **Removal.** We may remove an entry if:
    - The endpoint or repository is down or archived for 30 days or more.
    - The description is found to be misleading.
    - The maker no longer maintains the tool.

## How to Contribute

1. Fork the repository.
2. Create a branch with a descriptive name, for example `add-mytool-mcp`.
3. Edit `README.md` only.
4. Commit with a clear message, for example `Add mytool-mcp to Email Automation`.
5. Push your branch and open a pull request against `main`.
6. Fill in the PR summary below.

## PR Summary Template

```
Tool name:
Category:
Entry type: open-source / hosted
Link used in entry:
What it does (one sentence):
Why it fits this list:

Open-source only:
- Current GitHub star count:

Hosted only:
- Endpoint URL:
- Docs URL:
- MCP Registry name:
- Product site (signup or pricing):

Official: yes / no (explain how the domain and GitHub org match)
Affiliation: (I made / work for / am unaffiliated with this tool)
AI-assisted PR: yes / no
```

## Support the Project

If this list helped you, consider giving the repository a star. It is optional and has no effect on whether your pull request is accepted.

Thank you for contributing.