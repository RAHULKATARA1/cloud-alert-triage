# 1 · Problem statement and user persona

## Problem statement

Cloud security engineers spend most of the time on an alert gathering context, not deciding. An alert arrives as a rule name and a resource, and the engineer rebuilds what happened across the cloud console, audit logs, IAM and a ticketing tool.

Volume buries the alerts that matter. In Orca Security's 2022 survey of 800+ IT professionals, 59% received over 500 cloud security alerts a day, and 55% said their team had missed critical alerts ([Help Net Security](https://www.helpnetsecurity.com/2022/03/18/cloud-security-alert-fatigue/)). The decision itself often rests on thin evidence: engineers either over-react with disruptive production changes or miss a real attack, and the reasoning is rarely recorded.

**How might we** help a cloud security engineer decide quickly and correctly whether an alert is a real incident, and resolve it safely, without leaving Alert Triage?

## Why it matters for AccuKnox

AccuKnox's platform already collects cloud alerts and KubeArmor runtime alerts and forwards them to SIEM tools such as Splunk. Alert Triage is the step after collection: one place where an analyst decides whether an alert is real and closes it with approved, verified fixes. The scenario uses an AWS console login, but a KubeArmor alert would follow the same three screens: process, file and network events become the evidence, and applying or tightening a KubeArmor policy becomes the remediation step.

## User persona

**Priya Nair, Cloud Security Engineer (fictional)**

- **Who:** 4 years in security at a fintech SaaS company that runs production on AWS, with Azure and Google Cloud for some teams. She monitors cloud infrastructure, investigates alerts and takes a weekly on-call shift. She does not own most workloads, so fixes often need another team.
- **Goals:** spot critical threats quickly, understand why an alert fired, choose the right fix, and close with a record anyone can audit.
- **Pain points:** alert overload; context split across several cloud tools; slow manual investigation; unclear remediation steps; unclear ownership and status.
- **Main job to be done:** when a critical alert fires, I want to see why it fired and what evidence supports it, so I can decide in minutes whether it is real, and change production only with the right approval.
