# CST8919 – DevOps Security and Compliance
## Assignment 2 – Cloud Service Alternatives Report

**Student:** Nikolai Semko  
**Date:** August 14 2025  
**Course:** CST8919 - DevOps Security and Compliance  

---

## Executive Summary

This report provides a comprehensive comparison of security and compliance services across three major cloud platforms: Microsoft Azure, Amazon Web Services (AWS), and Google Cloud Platform (GCP). The analysis focuses on five critical service categories used throughout the CST8919 course, examining their features, security capabilities, pricing models, and DevSecOps integration potential.

---

## Quick Reference Comparison Table

| Service Category | Azure | AWS | GCP |
|-----------------|--------|-----|-----|
| **Identity & Access Management** | Azure Active Directory (Entra ID) | AWS IAM + AWS SSO (IAM Identity Center) | Cloud Identity + Cloud IAM |
| **Monitoring & Logging** | Azure Monitor + Log Analytics | CloudWatch + CloudWatch Logs | Cloud Monitoring + Cloud Logging |
| **Policy & Governance** | Azure Policy | AWS Config + Service Control Policies | Organization Policy Service + Cloud Asset Inventory |
| **Cloud Security Posture** | Microsoft Defender for Cloud | AWS Security Hub + GuardDuty | Security Command Center |
| **SIEM/SOAR** | Microsoft Sentinel | Amazon Security Lake + AWS Detective | Chronicle Security Operations |

---

## Detailed Service Comparisons

### 1. Identity and Access Management (IAM)

#### Azure Active Directory (Entra ID)
**Overview:** Comprehensive cloud-based identity and access management service providing single sign-on, multi-factor authentication, and identity governance.

**Core Features:**
- Single Sign-On (SSO) to thousands of apps
- Multi-Factor Authentication (MFA)
- Conditional Access policies
- B2B and B2C identity management
- Privileged Identity Management (PIM)
- Identity Protection with risk-based policies

**Security & Compliance:**
- SOC 2 Type II certified
- ISO 27001, 27018 compliant
- FedRAMP High authorized
- HIPAA/HITECH capable
- GDPR compliant

**Pricing Model:**
- Free tier: Up to 50,000 authentications/month
- P1: $6/user/month
- P2: $9/user/month
- Pay-as-you-go for external identities

**DevSecOps Integration:**
- REST APIs and Microsoft Graph API
- PowerShell and Azure CLI support
- Integration with Azure DevOps
- Terraform and ARM template support

#### AWS IAM + AWS SSO (IAM Identity Center)
**Overview:** AWS IAM provides fine-grained access control to AWS resources, while AWS SSO offers centralized access management for multiple AWS accounts and business applications.

**Core Features:**
- Fine-grained permissions with IAM policies
- Temporary security credentials with STS
- Federated access management
- MFA support
- Cross-account role assumption
- Permission boundaries

**Security & Compliance:**
- SOC 1/2/3 compliant
- PCI DSS Level 1
- ISO 27001, 27017, 27018
- FedRAMP compliant
- HIPAA eligible

**Pricing Model:**
- IAM: Free service
- AWS SSO: Free for AWS accounts
- $3/user/month for external applications
- MFA hardware tokens: ~$20/device

**DevSecOps Integration:**
- AWS SDK support across languages
- CloudFormation and CDK support
- Integration with AWS CodePipeline
- Terraform provider available

#### Google Cloud Identity + Cloud IAM
**Overview:** Cloud Identity provides identity services and endpoint management, while Cloud IAM offers access control for GCP resources.

**Core Features:**
- Unified identity across Google services
- Context-aware access controls
- BeyondCorp zero-trust implementation
- Device management capabilities
- Custom roles and permissions
- Workload identity federation

**Security & Compliance:**
- SOC 2/3 certified
- ISO 27001, 27017, 27018
- FedRAMP Moderate
- HIPAA compliant
- PCI DSS certified

**Pricing Model:**
- Free edition: Basic features
- Premium: $6/user/month
- Cloud IAM: Free service
- Context-aware access: Additional charges apply

**DevSecOps Integration:**
- REST APIs and client libraries
- gcloud CLI tool
- Terraform support
- Integration with Cloud Build

---

### 2. Monitoring and Logging

#### Azure Monitor + Log Analytics
**Overview:** Comprehensive monitoring solution collecting and analyzing telemetry from cloud and on-premises environments.

**Core Features:**
- Metrics and logs collection
- Application Insights for APM
- Custom queries with KQL
- Automated alerts and actions
- Workbooks for visualization
- Container insights

**Security & Compliance:**
- Data encryption at rest and in transit
- RBAC for access control
- Audit logs for all operations
- Data residency options
- ISO 27001 certified

**Pricing Model:**
- Pay-per-GB ingested (~$2.30/GB)
- First 5GB/month free
- Data retention: 31 days free, then charged
- Alert rules: $0.10/rule/month

**DevSecOps Integration:**
- Azure DevOps integration
- REST APIs and SDKs
- Logic Apps and Power Automate
- Grafana support

#### AWS CloudWatch + CloudWatch Logs
**Overview:** Monitoring and observability service for AWS resources and applications.

**Core Features:**
- Metrics collection and storage
- Log aggregation and analysis
- CloudWatch Insights for queries
- Alarms and automated actions
- Dashboards and visualizations
- Application and container insights

**Security & Compliance:**
- Encryption with AWS KMS
- IAM integration for access control
- CloudTrail for audit logging
- VPC endpoints for private access
- Compliance with major standards

**Pricing Model:**
- Basic monitoring: Free
- Detailed monitoring: $0.30/alarm/month
- Logs: $0.50/GB ingested
- Storage: $0.03/GB/month
- Insights queries: $0.005/GB scanned

**DevSecOps Integration:**
- AWS SDK support
- CloudFormation templates
- Integration with CodePipeline
- Third-party tool support (Datadog, New Relic)

#### Google Cloud Monitoring + Cloud Logging
**Overview:** Integrated monitoring, logging, and diagnostics suite for GCP and hybrid environments.

**Core Features:**
- Metrics, logs, and traces collection
- Custom dashboards
- SLO monitoring
- Error reporting
- Uptime checks
- Integration with Cloud Trace and Profiler

**Security & Compliance:**
- Customer-managed encryption keys
- VPC Service Controls
- Access Transparency logs
- Data Loss Prevention API integration
- Compliance certifications

**Pricing Model:**
- First 50GB logs/month free
- $0.50/GB for additional ingestion
- Metrics: $0.258/1000 time series
- Alerting policies: Free

**DevSecOps Integration:**
- Cloud Build integration
- Terraform support
- REST APIs and client libraries
- OpenTelemetry support

---

### 3. Policy and Governance

#### Azure Policy
**Overview:** Service that enables creation, assignment, and management of policies to enforce organizational standards.

**Core Features:**
- Policy definitions and initiatives
- Compliance assessment
- Automatic remediation
- Exemptions management
- Built-in policy library
- Custom policy creation with JSON

**Security & Compliance:**
- Regulatory compliance initiatives (ISO 27001, PCI DSS, HIPAA)
- Azure Security Benchmark
- CIS benchmarks
- Real-time compliance tracking

**Pricing Model:**
- Free for policy definitions and assignments
- $5/month per 10,000 resources for guest configuration

**DevSecOps Integration:**
- Azure DevOps pipelines
- ARM and Bicep templates
- PowerShell and Azure CLI
- Policy as Code workflows

#### AWS Config + Service Control Policies (SCPs)
**Overview:** AWS Config tracks resource configurations while SCPs provide organization-wide guardrails.

**Core Features:**
- Configuration history tracking
- Compliance rules evaluation
- Auto-remediation capabilities
- Multi-account governance with SCPs
- Conformance packs
- Advanced queries

**Security & Compliance:**
- PCI DSS, HIPAA compliance packs
- CIS AWS Foundations Benchmark
- AWS Well-Architected Framework
- SOC compliance

**Pricing Model:**
- Config: $0.003/configuration item recorded
- $0.001/rule evaluation
- Conformance packs: $0.001/evaluation

**DevSecOps Integration:**
- CloudFormation support
- AWS Systems Manager integration
- Lambda functions for custom rules
- Config rules as code

#### Google Organization Policy Service + Cloud Asset Inventory
**Overview:** Centralized control over organization's cloud resources with policy constraints and asset tracking.

**Core Features:**
- Organization-wide constraints
- Resource hierarchy inheritance
- Boolean and list constraints
- Custom constraints (Preview)
- Real-time asset inventory
- Change history tracking

**Security & Compliance:**
- Security best practices enforcement
- Compliance constraint templates
- Integration with Security Command Center
- Audit logging with Cloud Audit Logs

**Pricing Model:**
- Organization policies: Free
- Cloud Asset Inventory: Free for standard features
- Premium features: Usage-based pricing

**DevSecOps Integration:**
- Terraform support
- gcloud CLI commands
- REST APIs
- Policy Library for policy as code

---

### 4. Cloud Security Posture Management (CSPM)

#### Microsoft Defender for Cloud
**Overview:** Unified security management system strengthening security posture across hybrid and multi-cloud workloads.

**Core Features:**
- Secure Score assessment
- Security recommendations
- Regulatory compliance dashboard
- Cloud workload protection (CWPP)
- Container security
- DevOps security insights

**Security & Compliance:**
- Built-in regulatory standards (ISO, PCI DSS, SOC)
- Azure Security Benchmark
- Custom security initiatives
- Continuous compliance monitoring

**Pricing Model:**
- Free tier: Basic CSPM features
- Defender plans: $15/server/month
- Container: $2/vCore/month
- Storage: $10/storage account/month

**DevSecOps Integration:**
- GitHub Advanced Security integration
- Azure DevOps integration
- REST APIs
- Logic Apps automation

#### AWS Security Hub + Amazon GuardDuty
**Overview:** Security Hub provides comprehensive security view while GuardDuty offers threat detection.

**Core Features:**
- Centralized security findings
- Automated compliance checks
- Security standards evaluation
- Threat detection with ML
- Integration with 30+ AWS services
- Custom insights

**Security & Compliance:**
- AWS Foundational Security Best Practices
- CIS AWS Foundations Benchmark
- PCI DSS compliance
- NIST Cybersecurity Framework

**Pricing Model:**
- Security Hub: $0.001/security check
- First 10,000 checks/month free
- GuardDuty: $4.00/million CloudTrail events
- VPC Flow Logs: $1.00/GB analyzed

**DevSecOps Integration:**
- EventBridge for automation
- Lambda integration
- CloudFormation support
- Third-party SIEM integration

#### Google Security Command Center
**Overview:** Centralized vulnerability and threat reporting service for GCP resources.

**Core Features:**
- Asset discovery and inventory
- Vulnerability scanning
- Threat detection
- Security Health Analytics
- Web Security Scanner
- Container threat detection

**Security & Compliance:**
- CIS GCP Foundations Benchmark
- PCI DSS mappings
- ISO 27001 alignment
- NIST CSF mappings

**Pricing Model:**
- Standard tier: Free (limited features)
- Premium tier: $0.0011/asset/hour
- Additional charges for scanning

**DevSecOps Integration:**
- Cloud Build integration
- Pub/Sub for event streaming
- REST APIs
- BigQuery export for analysis

---

### 5. SIEM/SOAR Solutions

#### Microsoft Sentinel
**Overview:** Cloud-native SIEM and SOAR solution providing intelligent security analytics.

**Core Features:**
- Data connectors (100+ sources)
- Advanced analytics with ML
- Automated playbooks
- Investigation graph
- Threat hunting with KQL
- Workbooks for visualization

**Security & Compliance:**
- SOC 2 Type II
- ISO 27001
- HIPAA compliant
- FedRAMP High

**Pricing Model:**
- Pay-as-you-go: $2.46/GB ingested
- Commitment tiers: 100GB/day starting at $123/day
- Playbook executions: $0.002/action

**DevSecOps Integration:**
- Logic Apps automation
- Azure DevOps integration
- REST APIs
- Terraform support

#### Amazon Security Lake + AWS Detective
**Overview:** Security Lake centralizes security data while Detective analyzes and visualizes security findings.

**Core Features:**
- Open Cybersecurity Schema Framework (OCSF)
- Automated data lifecycle management
- Multi-account data aggregation
- Graph-based investigation
- ML-powered anomaly detection
- Finding groups and summaries

**Security & Compliance:**
- AWS compliance programs
- Data residency controls
- Encryption at rest and in transit
- Fine-grained access controls

**Pricing Model:**
- Security Lake: $0.025/GB ingested
- Storage: S3 pricing applies
- Detective: $2.00/GB processed
- First 30 days free trial

**DevSecOps Integration:**
- EventBridge integration
- Lambda functions
- CloudFormation support
- Partner integrations

#### Chronicle Security Operations (formerly Chronicle SIEM)
**Overview:** Google's cloud-native security analytics platform built on Google infrastructure.

**Core Features:**
- Unlimited data retention (1 year)
- Sub-second search across petabytes
- YARA-L detection language
- SOAR capabilities
- Threat intelligence integration
- Context-aware detections

**Security & Compliance:**
- SOC 2 Type II
- ISO 27001
- FedRAMP Moderate
- GDPR compliant

**Pricing Model:**
- Ingestion-based pricing
- Starts at ~$30,000/year
- Volume discounts available
- Includes 1-year retention

**DevSecOps Integration:**
- REST APIs
- Python SDK
- Webhook integrations
- Third-party orchestration tools

---

## Key Findings and Recommendations

### 1. Feature Parity
All three cloud providers offer comparable services across the five categories analyzed. While naming conventions and implementation details differ, core functionality remains similar, enabling organizations to achieve similar security and compliance outcomes regardless of platform choice.

### 2. Pricing Considerations
- **Most Cost-Effective for Small Scale:** AWS generally offers more generous free tiers
- **Best for Predictable Workloads:** Azure's commitment tiers provide significant discounts
- **Best for Large-Scale Data:** GCP's pricing model often favors high-volume scenarios

### 3. DevSecOps Integration
- **Azure:** Strongest integration with Microsoft ecosystem (GitHub, Azure DevOps)
- **AWS:** Most mature Infrastructure as Code support with CloudFormation and CDK
- **GCP:** Best Kubernetes and container-native integrations

### 4. Compliance and Certifications
All three providers maintain similar compliance certifications, though specific implementations vary:
- Azure tends to lead in government and healthcare compliance
- AWS offers the broadest range of compliance programs
- GCP excels in data privacy and GDPR compliance

### 5. Multi-Cloud Strategy Considerations
Organizations adopting multi-cloud strategies should consider:
- Using cloud-agnostic tools (Terraform, Kubernetes) for consistency
- Implementing centralized SIEM solutions that support all platforms
- Standardizing on open formats (OCSF, OpenTelemetry) where possible
- Developing platform-specific expertise for optimization

---

## Conclusion

The comparison reveals that while Azure, AWS, and GCP offer different approaches to security and compliance services, they provide functionally equivalent capabilities. The choice between platforms should be driven by:

1. **Existing ecosystem investments** - Organizations already using Microsoft 365 may find Azure more integrated
2. **Specific compliance requirements** - Certain industries may find one platform's certifications more suitable
3. **Cost optimization needs** - Pricing models vary significantly based on usage patterns
4. **Technical expertise** - Teams' familiarity with specific platforms should influence decisions
5. **Geographic requirements** - Data residency and regional availability differ

For DevSecOps practitioners, the key is understanding these equivalencies to maintain security and compliance standards across any cloud platform. The skills learned with Azure services in this course translate well to AWS and GCP, requiring mainly syntax and terminology adjustments rather than conceptual changes.

---

## References

- [Azure Documentation](https://docs.microsoft.com/azure)
- [AWS Documentation](https://docs.aws.amazon.com)
- [Google Cloud Documentation](https://cloud.google.com/docs)
- [Cloud Security Alliance - Security Guidance](https://cloudsecurityalliance.org)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [Gartner Cloud Platform Comparison](https://www.gartner.com) *(Subscription Required)*

---

## Appendix: Acronyms and Abbreviations

- **APM:** Application Performance Monitoring
- **CSPM:** Cloud Security Posture Management
- **CWPP:** Cloud Workload Protection Platform
- **IAM:** Identity and Access Management
- **KQL:** Kusto Query Language
- **MFA:** Multi-Factor Authentication
- **OCSF:** Open Cybersecurity Schema Framework
- **RBAC:** Role-Based Access Control
- **SIEM:** Security Information and Event Management
- **SOAR:** Security Orchestration, Automation, and Response
- **SSO:** Single Sign-On
- **STS:** Security Token Service

---
