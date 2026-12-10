# Government Cloud Watch

This checklist applies to new episodes across the Previously in series. It does not change or backfill published episodes.

## Before scripting

1. Check the relevant government or restricted-environment sources alongside commercial news. Record the coverage window, source link, published date, and whether each check succeeded. A source failure is an incomplete check, not “no changes.” Retry or corroborate through another official source. Verified commercial stories can still run without an unsupported government claim.
2. Include a short **Government Cloud Watch** only for a material, first-party-verified change: a rollout, preview or general availability, retirement, or other change that affects what a listener can do. Name the exact product or version, region, realm, offering or deployment type where documented. Keep preview and general availability distinct. Give one practical next step.
3. Commercial availability, government availability, compliance authorization, and a customer's eligibility are distinct. Verify each claim independently. Keep private tenants, client details, and project-specific impact-level discussion off air. When there is no verified material item, skip the segment. Use the same approved script for the audio and transcript, and link to the exact announcement in the episode notes.
4. Decide which show owns the story. A cloud show owns region and service rollout news; AI owns model lifecycle and availability; IaC owns tooling changes; Data Platforms owns data-engineering and governance changes. Cross-reference another episode when useful instead of repeating the full item.

## Transcript and narration

Keep official product names and version numerals in every transcript, title, and show note (for example, **PostgreSQL 19**). Expand them for pronunciation only in the speech input. Check the public transcript for speech-only spellings before publishing.

## One More Byte

For suitable new episodes, close with a short verified technology-history fact or an episode-relevant fact, then a brief playful line if it fits. Only say “on this day” when the anniversary matches the episode's clearly stated coverage date. Cite the fact in the show notes and include the same words in audio and transcript. Skip the segment after serious incidents or when there is no good fit. Do not alter already published episodes just to add the segment.

## What to check by show

| Show | Government coverage |
| --- | --- |
| Azure | Keep checking [Azure Government](https://learn.microsoft.com/en-us/azure/azure-government/) and the relevant service's government availability and release notes. |
| AWS | Check [AWS GovCloud (US) What's New](https://aws.amazon.com/govcloud-us/whats-new/) and [the GovCloud documentation history](https://docs.aws.amazon.com/govcloud-us/latest/UserGuide/history.html). Distinguish US-East and US-West; don't infer one from the other. |
| Google Cloud | Check [Assured Workloads release notes](https://docs.cloud.google.com/assured-workloads/docs/release-notes) and the release notes indexed under [Google Distributed Cloud air-gapped](https://docs.cloud.google.com/distributed-cloud/hosted/docs/latest/gdcag). These are different offerings; name the exact control package, platform, or edition. |
| Oracle Cloud | Check [OCI Government Cloud release notes](https://docs.oracle.com/en-us/iaas/releasenotes/services/govcloud/index.htm). Distinguish [US Government Cloud](https://docs.oracle.com/en-us/iaas/Content/gov-cloud/govfedramp.htm) from [US Defense Cloud](https://docs.oracle.com/en-us/iaas/Content/gov-cloud/govfeddod.htm). |
| AI | Check official government model and retirement tables for the vendor or managed platform at issue. Verify model version, region and deployment type, and don't equate an API or commercial catalog launch with a government rollout. |
| IaC | Check official provider, module, and tooling notes when a change affects government endpoints, partitions, authentication, deployments, or air-gapped CI/CD. A provider release alone is not proof of service availability. |
| Data Platforms | Check [Azure Databricks regional feature support](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support), [Microsoft Fabric US Government guidance](https://learn.microsoft.com/en-us/fabric/enterprise/us-government-community-cloud-medium), and [Snowflake region documentation](https://docs.snowflake.com/en/user-guide/intro-regions). Then verify feature-level availability in the exact government environment; a regional listing alone is not enough. |
| Microsoft Security | Check [Microsoft Threat Intelligence](https://www.microsoft.com/en-us/security/blog/topic/threat-intelligence/), [MSRC](https://msrc.microsoft.com/update-guide), and official release notes for [Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/whats-new), [Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/whats-new), [Entra](https://learn.microsoft.com/en-us/entra/fundamentals/whats-new), and [Purview](https://learn.microsoft.com/en-us/purview/whats-new). Give one defensive check; distinguish observed activity from a product vulnerability. Verify [government feature scope](https://learn.microsoft.com/en-us/azure/security/fundamentals/feature-availability) in the exact offering. Only use first-party public material; no attack reproduction, private incident details, or unsupported claims. |
| IBM | Weekly editorial model: check [IBM Cloud release notes](https://cloud.ibm.com/docs/overview/whats-new?topic=overview-whatsnew) and [IBM Newsroom](https://newsroom.ibm.com/). Cover public IBM Cloud and watsonx updates and material ecosystem changes; leave generic Terraform and Red Hat tooling changes to IaC. No internal employer or client material; no implied affiliation. |
| Microsoft 365 | Check the [Microsoft 365 Roadmap](https://www.microsoft.com/microsoft-365/roadmap), official app team release notes, and [Microsoft Partner Center announcements](https://learn.microsoft.com/partner-center/announcements/). Distinguish tenant eligibility, announcement, rollout, and effective dates; Microsoft Security owns defensive operational changes. |
