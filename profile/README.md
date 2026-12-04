# Mini demo TRE based on AWS 

## tre-platform-core

Private space for notes and setup for a small, personal, mini Trusted Research Environment (TRE).

I'm following AWS's own guidance, mainly [Building Trusted Research Environments on AWS](https://aws.amazon.com/blogs/publicsector/building-trusted-research-environments-on-aws/), and documenting what I do along the way. It's a learning project and a work in progress. It is not a certified or audited environment.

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

Early days. Nothing here should be treated as a production-ready or compliant setup.
