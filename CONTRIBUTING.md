# Contributing

Thanks for helping keep MCP users safe.

## What belongs in the feed

- Malicious MCP servers, meaning packages published or modified to cause harm.
- MCP server packages with **public** vulnerabilities, with a CVE or GHSA id
  or a vendor advisory.
- Malicious tool definitions, such as poisoning or shadowing, with a public
  write-up or a reproducible proof of concept.

Every entry needs at least one public `https` reference. Do not invent or
guess advisory ids. If a fact cannot be sourced, leave it out.

## How to report

1. Run `praesidio feed submit --server <name> --tool <tool>`, or open an issue
   with the **Threat report** template.
2. Add the public source, the affected package and versions, and why it is
   malicious or vulnerable.
3. Do not paste secrets, private tool outputs or internal hostnames.

Maintainers review the report and add an entry. Because the feed is signed,
pull requests that edit `feed/v1/feed.json` are re-signed by a maintainer
before merging.

## Responsible disclosure

For unpatched vulnerabilities in someone else's server, report privately to
the vendor first. Only submit here once the issue is public or fixed.
