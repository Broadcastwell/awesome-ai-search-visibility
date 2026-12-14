# Contributing Guidelines

Thanks for helping make this list better. A few rules to keep the bar high.

## Inclusion Criteria

A resource belongs here if it meets **all** of:

1. **It resolves.** The URL loads and is the thing the entry describes. Beta is fine, vaporware is not.
2. **It's maintained.** Last meaningful commit, release or page update within the last 12 months, or clear ongoing commercial support. Papers and standards are exempt if they remain the canonical reference.
3. **It's specifically about AI search visibility.** That means getting a site found, read or cited by AI assistants and answer engines: crawler access, llms.txt and similar standards, agent-readable delivery, structured data, citation and brand-mention monitoring, AI referral analytics, testing, research, or official provider documentation. General SEO or general LLM resources belong on a different list.
4. **It's distinguishable.** Not just a thin wrapper over, or a rewrite of, something already listed.
5. **Primary sources first.** Prefer the provider's own documentation (OpenAI, Google, Anthropic, Perplexity, Microsoft) over third-party summaries of it.

## How to Submit

1. Fork this repo.
2. Add your entry to the appropriate section in `README.md`, keeping alphabetical order within each section.
3. Use this format:
   ```markdown
   - [Name](https://link) 🟢 🆓 — One sentence describing what it does and why it's notable.
   ```
4. Use the existing legend (🟢 open source, 💰 paid, 🆓 free tier, 🏠 self-hostable, ⭐ editor's pick). Only maintainers add ⭐.
5. Open a PR with a brief description of why the resource belongs and what you checked on the page.

## Style

- **One sentence** per entry. Be specific. Avoid marketing language ("revolutionary", "game-changing", "next-gen").
- Describe only what the linked page itself says. No invented features, prices, numbers or star counts.
- Lead with what it *is*, then what makes it *notable*.
- Link to the canonical homepage, documentation page or repository, not a blog post about it.
- No affiliate links and no UTM-tagged links. Strip tracking parameters.
- No duplicates across sections.
- Vendor-run resources are welcome if they are plainly labeled as such.

## What Will Get Rejected

- Tools or standards that haven't shipped a public version.
- Marketing landing pages with no working product.
- Claims that cannot be checked on the linked page, such as unsourced ranking-factor lists or guaranteed-citation promises.
- Pages that return errors, redirect to unrelated content, or sit behind a login with nothing public to verify.
- Self-promotion of inactive projects.
- Lists of resources (link those in "Related Lists" instead).
- Generic SEO or LLM material without an AI search visibility focus.

## Removal Policy

Entries may be removed if they:
- Return errors or redirect to unrelated content for more than a few weeks.
- Become abandoned (no activity for 18+ months).
- Get acquired and shut down.
- Change what they offer so the description no longer matches the page.

If you spot a stale entry, open an issue.

## Code of Conduct

Be respectful. Disagree on substance, not people. Maintainers reserve the right to close PRs and lock discussions that violate this.
