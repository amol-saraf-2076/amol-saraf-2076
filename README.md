# Amol Saraf

**Cloud Analyst at HCLTech · AWS infrastructure & DevOps · Pune, India**

I support production AWS environments, investigate alerts with CloudWatch and Grafana, and write runbooks for incident recovery and maintenance. I use Terraform and Python to make infrastructure changes and operational checks repeatable.

[LinkedIn](https://www.linkedin.com/in/amol-saraf-35402b222) · [GitLab](https://gitlab.com/amol-saraf-2076)

## Project guide

Start with the [AWS private network module](https://github.com/amol-saraf-2076/terraform-aws-private-network) for infrastructure as code, or follow the [incident review](https://github.com/amol-saraf-2076/cloudops-incident-review) for a shift handover built from monitoring and deployment evidence. These are independent projects using sample data.

## Cloud operations portfolio

[CloudOps Toolkit](https://github.com/amol-saraf-2076/terraform-aws-cloudops-toolkit) connects cost reporting and incident triage in a runnable dashboard. Try the [Docker image](https://hub.docker.com/r/amolsaraf2076/cloudops-toolkit) or explore the [AWS budget module](https://registry.terraform.io/modules/amol-saraf-2076/cloudops-toolkit/aws/latest).

| Project | What you can test | Source |
| --- | --- | --- |
| AWS cost optimization | Rank weekly spend changes and export a cost review queue. | [GitHub](https://github.com/amol-saraf-2076/aws-cost-optimization-toolkit) · [GitLab](https://gitlab.com/amol-saraf-2076/aws-cost-optimization-toolkit) |
| Kubernetes deployment | Test failed readiness probes and recover with Helm rollback. | [GitHub](https://github.com/amol-saraf-2076/kubernetes-deployment-platform) · [GitLab](https://gitlab.com/amol-saraf-2076/kubernetes-deployment-platform) |
| AI incident analyzer | Generate a local shift handover with optional Claude analysis via Bedrock. | [GitHub](https://github.com/amol-saraf-2076/ai-incident-analyzer) · [GitLab](https://gitlab.com/amol-saraf-2076/ai-incident-analyzer) |
| DevSecOps release pipeline | Evaluate canary windows, scan containers and generate a CycloneDX SBOM. | [GitHub](https://github.com/amol-saraf-2076/devsecops-pipeline) · [GitLab](https://gitlab.com/amol-saraf-2076/devsecops-pipeline) |

## AWS infrastructure and operations

| Project | What it demonstrates |
| --- | --- |
| [Private VPC with Terraform](https://github.com/amol-saraf-2076/terraform-aws-private-network) | Route two private subnets to S3 through a gateway endpoint. |
| [CloudWatch alarm routing](https://github.com/amol-saraf-2076/aws-alarm-router) | Correlate a new alarm with its recovery event using a Python Lambda handler. |
| [Cost Explorer analysis](https://github.com/amol-saraf-2076/aws-cost-watch) | Compare weekly spend and flag new charges. |

## DevOps and reliability

| Project | What it demonstrates |
| --- | --- |
| [Kubernetes release lab](https://github.com/amol-saraf-2076/kubernetes-release-lab) | Trigger a failed readiness probe and roll back the rollout. |
| [Jenkins canary gate](https://github.com/amol-saraf-2076/jenkins-release-gate) | Block promotion when latency or error thresholds fail. |
| [Ansible Linux preflight](https://github.com/amol-saraf-2076/ansible-linux-preflight) | Check filesystem and memory headroom before maintenance. |
| [Prometheus SLO monitoring](https://github.com/amol-saraf-2076/slo-burn-monitor) | Compare short and long error budget windows. |
| [Backup restore verification](https://github.com/amol-saraf-2076/backup-restore-lab) | Verify recovered file contents against a reference manifest. |
| [Disaster recovery drills](https://github.com/amol-saraf-2076/dr-drill-scorecard) | Evaluate recovery time and data loss separately. |
| [Incident review](https://github.com/amol-saraf-2076/cloudops-incident-review) | Combine CloudWatch, API Gateway, Jenkins, SLO and recovery evidence in a shift handover. |
