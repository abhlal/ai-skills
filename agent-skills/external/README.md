# External agent skills

Curated third-party resources, separated by upstream publisher. These are reference copies or a pinned upstream source link, not automatically installed or activated in GitHub Copilot or Foundry. Do not treat every skill as approved for use, and do not upload all these skills to a runtime agent.

| Provider | Selection | Source license | Status |
|---|---|---|---|
| [Anthropic](anthropic/) | Six Sales skills | Apache-2.0 | Source reviewed; Claude-oriented, adaptation needed |
| [Microsoft](microsoft/) | Official Azure Skills (Foundry focus) | MIT | Pinned upstream submodule; includes executable dependencies only upstream; not installed |
| [Panaversity](panaversity/) | Financials, Discovery, GTM | Apache-2.0 | Source reviewed, educational, not benchmarked |

For GitHub Copilot, copy a reviewed portable skill into your approved workspace's `.github/skills/<skill-name>/` when ready, along with necessary references and license, or install an official compatible plugin according to its own docs. For ChatGPT, a reviewed skill-only plugin needs correct packaging; not all Claude plugin capabilities transfer. Test on synthetic/public data before use. Do not send customer/work content or credentials through unapproved services. External upstream copyright and licenses remain with their respective owners. Original lab and future original skills are separate.
