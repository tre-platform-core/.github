# Trusted Research Environment on AWS

## tre-platform-core

`tre-platform-core` is a template for a small, AWS-based Trusted Research Environment (TRE)
for working with sensitive research workloads in a controlled cloud
environment for research. It is the platform and documentation space for the environment:
the goal is to make account boundaries, access controls, data movement, and
operational procedures explicit and reproducible, using IaC to encode "everything as code".

In brief: tre-platform-core is the TRE infrastructure and governance service layer to create AWS infrastructure, like account setup etc., trough IaC. 

**User facing**, reusable github workflows or actions, for example to create docker images or infrastructure via terraform can be found in [Cloud Platform Core](https://github.com/cloud-platform-core/) - the platform interface. 

We split them to separate **platform foundations** from **shared delivery capabilities**:

• tre-platform-core owns the TRE’s AWS reality: Control Tower, accounts, OUs, IAM, guardrails, logging, encryption, data movement, and platform governance.
• cloud-platform-core owns reusable engineering automation: GitHub Actions, reusable workflows, Docker/ECR builds, Terraform pipelines, release checks, and deployment interfaces.

This separation gives us:

1. **Clear ownership**: infrastructure changes and CI/CD changes follow different review paths.
2. **Smaller blast radius**: changing a workflow does not modify the TRE foundation.
3. **WF Reuse**: cloud-platform workflows can serve other AWS environments, not only this TRE.
4. **Security boundaries**: AWS account and governance code stays separate from build/deployment automation.
5. **Different audiences**: platform operators manage tre-platform-core; application and infrastructure teams consume cloud-platform-core.
6. **Independent lifecycl**e: the TRE foundation can remain stable while workflows evolve frequently.

The dependency direction is intentionally one-way:

cloud-platform-core → **deploys into** → tre-platform-core-managed AWS environments

This project follows AWS guidance, mainly
[Building Trusted Research Environments on
AWS](https://aws.amazon.com/blogs/publicsector/building-trusted-research-environments-on-aws/),
and uses AWS Control Tower and Account Factory as the foundation. It is a
learning and engineering project, not a certified or audited service.

## What the TRE is used for

The TRE is intended to provide:

- **Isolated research workspaces:** separate AWS accounts and workload
  boundaries for projects or sensitivity tiers.
- **Controlled access:** IAM Identity Center, least-privilege permission sets,
  and separation between researchers, operators, and data stewards.
- **Controlled data movement:** approved staging and release paths instead of
  ad-hoc downloads, uploads, or unrestricted exports.
- **Reproducible platform operations:** infrastructure, workflows, and
  account configuration managed as code.
- **A safe place to test TRE controls:** policies, Airlock-style transfer
  workflows, CI/CD integrations, and operational procedures before they are
  considered for wider use.

The TRE is not intended to be a general-purpose cloud account, an unrestricted
development environment, or a substitute for an institution's research
governance, ethics review, data-sharing agreements, or information-security
approval.

## Where to look

- **Platform foundation:** Control Tower, Account Factory, organizational
  units, guardrails, identity, and account baselines.
- **Security and data movement:** logging, encryption, access boundaries, and
  reviewed ingress/egress workflows.
- **CPE workflows:** reusable GitHub Actions and workflows for building and
  deploying approved workloads into TRE accounts.
- **Documentation:** design decisions, handover notes, operating guidance,
  limitations, and known gaps.

## The approach

The foundation is an [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) landing zone. It gives a multi-account setup, central logging and baseline controls from day one. The aim is to line up with the Five Safes and SATRE.

### 1. Separate accounts for separate jobs
An AWS account is the strongest isolation boundary, so I keep governance and research apart:

- **Core / Security OU**: the Audit and Log Archive accounts, with central CloudTrail, Config and security monitoring.
- **Infrastructure / Shared Services OU**: networking, connectivity and identity tooling, if needed.
- **TRE / Workloads OUs**: one account per project or sensitivity tier, so a mistake or breach in one study stays contained.
- **Account Factory**: every new account is created through it, so it starts with the baseline guardrails.

### 2. Control how data moves
- Control Tower guardrails (preventive, detective and proactive) on the TRE OUs, such as region restrictions and encryption checks.
- Data enters and leaves only through approved paths, such as staging buckets and reviewed transfers. No open internet and no ad-hoc exports.
- Access goes through IAM Identity Center with least-privilege permission sets. Data stewards, operators and researchers are kept separate.

### 3. Don't break the landing zone
Some lessons from the AWS guidance:

- Don't manually change or delete Control Tower managed resources, including `AWSControlTowerExecution` and the Config recorders.
- Leave the baseline `FullAWSAccess` SCP alone. Don't block required Regions or STS with SCPs.
- Run one Control Tower action at a time where possible.
- After setup, confirm the SNS subscription emails in the Audit account so alerts aren't missed.

## Sources

- [Building Trusted Research Environments on AWS](https://aws.amazon.com/blogs/publicsector/building-trusted-research-environments-on-aws/)
- [AWS Control Tower: planning your deployment](https://docs.aws.amazon.com/controltower/latest/userguide/planning-your-deployment.html)
- [AWS Control Tower: guidance for managed resources](https://docs.aws.amazon.com/controltower/latest/userguide/getting-started-guidance.html)
- [Designing a Control Tower landing zone (Prescriptive Guidance)](https://docs.aws.amazon.com/prescriptive-guidance/latest/designing-control-tower-landing-zone/introduction.html)

## Status

Early days. The environment is being built incrementally and may be
reconfigured as the design is tested. Nothing here should be treated as
production-ready, certified, compliant, or suitable for real research data
without an explicit review and approval process.
