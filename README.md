# Backrooms.local | Hybrid Cloud Identity and Access Management Lab

## Project Overview

This project expands my existing Backrooms.local home lab into a hybrid, multicloud identity and access management (IAM) environment by integrating on-premises Active Directory with Microsoft Entra ID, Microsoft Azure and Amazon Web Services (AWS).

Building upon my previous Small Office Infrastructure and Backup Linux File Server projects, I designed and implemented a centralized identity environment that supports synchronized identities, federated authentication, multifactor authentication, role-based access control, employee lifecycle management, delegated administration and identity governance.

Rather than configuring cloud services in isolation, I simulated the operational responsibilities of an IT department within a fictional organization. Employee accounts, departmental responsibilities, internal email communications, research databases and business documents were used to establish realistic business requirements for granting, modifying, revoking and reviewing access.

The project was completed using free-tier cloud services wherever possible. Licensing limitations encountered throughout the implementation were documented, along with alternative solutions.

**Project Status:** Completed

**Implementation Period:** November–December 2026

> Disclaimer: Backrooms.local is a fictional organization created for educational and technical demonstration purposes. All employee identities, research observations, missing-person records, business documents and internal communications are fictional lab data.

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Technologies and Tools](#technologies-and-tools)
- [Infrastructure Architecture](#infrastructure-architecture)
- [Organizational Structure](#organizational-structure)
- [Part 1 – Connect: Hybrid Identity Integration](#part-1--connect-hybrid-identity-integration)
- [Part 2 – Security Foundations and AWS Federation](#part-2--security-foundations-and-aws-federation)
- [Part 3 – Extend: Cloud Resource Access](#part-3--extend-cloud-resource-access)
- [Part 4 – Single Sign-On and Access Validation](#part-4--single-sign-on-and-access-validation)
- [Part 5 – Operate: Identity Lifecycle Management](#part-5--operate-identity-lifecycle-management)
- [Part 6 – Prove: Administration and Identity Governance](#part-6--prove-administration-and-identity-governance)
- [Final Access Review](#final-access-review)
- [Troubleshooting and Lessons Learned](#troubleshooting-and-lessons-learned)
- [Licensing Limitations and Future Improvements](#licensing-limitations-and-future-improvements)
- [Project Documentation](#project-documentation)
- [Skills Demonstrated](#skills-demonstrated)
- [Project Conclusion](#project-conclusion)

---

## Project Objectives

The primary objectives of this project were to:

- Establish a hybrid identity environment using on-premises Active Directory and Microsoft Entra ID.
- Synchronize employee identities and security groups between on-premises and cloud environments.
- Implement password hash synchronization.
- Configure Microsoft Authenticator and passkey authentication.
- Federate Microsoft Entra ID with AWS IAM Identity Center.
- Implement SAML-based single sign-on and SCIM user provisioning.
- Configure least-privilege AWS permission sets.
- Implement group-based Azure role-based access control.
- Restrict access to cloud resources according to departmental responsibilities.
- Validate both authorized and unauthorized access from employee accounts.
- Simulate employee onboarding, departmental transfers and offboarding.
- Implement delegated help desk administration.
- Configure and validate account lockout and password recovery procedures.
- Review authentication activity and effective permissions.
- Maintain formal change management and access review documentation.

---

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft Hyper-V | Virtualized on-premises infrastructure |
| Windows Server 2022 | Domain controller and directory services |
| Active Directory Domain Services | Centralized on-premises identity management |
| Active Directory Users and Computers | User, group and organizational unit administration |
| Group Policy | Domain account security policies |
| Microsoft Entra ID | Cloud identity and authentication |
| Microsoft Entra Connect Sync | Hybrid identity and password hash synchronization |
| Microsoft Authenticator | Multifactor authentication |
| Passkeys / FIDO2 | Passwordless authentication |
| SAML 2.0 | Federated authentication and single sign-on |
| SCIM | Cross-platform identity provisioning |
| AWS IAM | AWS administrative identity and permissions |
| AWS IAM Identity Center | Federated employee access to AWS |
| AWS Organizations | AWS account management and permission set assignments |
| Amazon DynamoDB | Departmental research databases |
| AWS Budgets | Cloud cost monitoring |
| AWS Cost Anomaly Detection | Unexpected spending monitoring |
| Microsoft Azure | Cloud infrastructure and resource management |
| Azure Blob Storage | Departmental business document storage |
| Azure RBAC | Group-based resource authorization |
| Ubuntu | Domain-integrated Linux file server |
| Winbind | Active Directory identity integration on Linux |
| Linux File Permissions and ACLs | Departmental file access enforcement |
| hMailServer | Internal organizational email services |
| Mozilla Thunderbird | Employee email communication |
| Microsoft Entra Sign-in Logs | Authentication monitoring and troubleshooting |

---

## Infrastructure Architecture

The existing Backrooms.local infrastructure served as the foundation for the hybrid cloud environment.

The on-premises environment was hosted through Microsoft Hyper-V and consisted of five virtual machines.

| Virtual Machine | Function |
|---|---|
| Domain Controller | Active Directory, DNS, DHCP, Group Policy and Entra Connect Sync |
| IT Department | Domain-joined IT workstation |
| Main Office | Domain-joined business workstation |
| Linux File Server | Domain-integrated departmental file storage |
| Mail Server | Internal organizational email services |

The existing domain-integrated physical TrueNAS system formed part of the broader Backrooms.local infrastructure. This project's lifecycle and file access validation focused on the Ubuntu file server established during the previous project.

Microsoft Entra ID extended the on-premises identity environment into the cloud, while AWS IAM Identity Center provided federated employee access to AWS resources.

Azure Blob Storage served as cloud-based document storage for the Main Office.

Amazon DynamoDB served as cloud-based research and restricted project data storage for the IT Department.

<p align="center">
  <img src="Diagrams/01-hybrid-identity-architecture.png" width="950" alt="Backrooms.local hybrid cloud identity architecture">
</p>

<p align="center">
  <em>Figure: Hybrid cloud architecture integrating Active Directory, Microsoft Entra ID, AWS, Azure and on-premises infrastructure.</em>
</p>

### Identity Architecture

The identity architecture follows a centralized approach:

1. Employee identities are administered primarily through on-premises Active Directory.
2. Microsoft Entra Connect Sync synchronizes scoped identities and security groups to Microsoft Entra ID.
3. Password hash synchronization supports cloud authentication using synchronized credentials.
4. Microsoft Entra ID provides cloud authentication and registered strong authentication methods.
5. AWS IAM Identity Center trusts Microsoft Entra ID through SAML federation.
6. SCIM provisions assigned identities into AWS IAM Identity Center.
7. AWS permission sets determine authorized AWS resource operations.
8. Azure RBAC uses synchronized security groups to authorize access to Azure resources.
9. The Linux file server uses Active Directory identities and security groups to enforce departmental file access.

Authentication, identity provisioning and resource authorization are treated as separate components of the overall identity architecture.

---

## Organizational Structure

Backrooms.local initially consisted of eight fictional employees divided between two departments.

### IT Department

| Employee | Responsibilities |
|---|---|
| Ivan Beck | IT administration and classified research |
| Anthony Dawkins | Management and classified research |
| Marvin Leigh | IT support and anomaly research |
| Peter Tench | IT support and anomaly research |

### Main Office

| Employee | Responsibilities |
|---|---|
| Clark | Management and human resources |
| Mary Kline | Human resources |
| Kat Taylor | Main Office operations |
| Bobby Franklin | Main Office operations |

The organizational structure evolved during the identity lifecycle management phase, when Peter was offboarded, Mary transferred into IT and Priya Nair joined the organization.

### Active Directory Security Groups

| Security Group | Purpose |
|---|---|
| SG-Public-RW | Shared public file access |
| SG-ITDept-RW | IT Department file access |
| SG-MainOffice-RW | Main Office resource access |
| SG-HRManagement-RW | Restricted human resources and management access |
| Main Office End Users | Main Office user classification and policy targeting |

The security groups established during the previous infrastructure projects were reused to maintain consistency between on-premises and cloud permissions.

---

## Part 1 – Connect: Hybrid Identity Integration

The first phase established connectivity between the existing on-premises Active Directory environment and Microsoft Entra ID.

### Dedicated Cloud Identity Environment

I created a dedicated Microsoft Entra tenant for the lab to separate fictional organizational identities from personal accounts and unrelated resources.

Administrative identities were established for cloud administration, synchronization and emergency access.

An emergency break-glass administrator account was also created to provide an alternative administrative access path.

### Azure Cost Management

Before deploying cloud resources, I configured a $5 Azure budget with spending alerts to monitor consumption.

This established a cost management baseline for the project.

<p align="center">
  <img src="Screenshots/IMG_5159.png" width="950" alt="Azure budget configuration">
</p>

<p align="center">
  <em>Figure: Azure budget configuration established before deploying cloud resources.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_5160.png" width="950" alt="Azure cost monitoring">
</p>

<p align="center">
  <em>Figure: Azure cost monitoring showing no accumulated resource charges at the time of capture.</em>
</p>

### Active Directory Preparation

Because the internal Active Directory domain uses the Backrooms.local namespace, I configured an alternate user principal name (UPN) suffix suitable for the Entra tenant.

All eight existing employee accounts were updated to use the alternate UPN suffix for cloud-compatible authentication.

The original internal Active Directory domain remained unchanged.

### Microsoft Entra Connect Sync

Microsoft Entra Connect Sync was installed on the existing Windows Server domain controller.

The synchronization configuration included:

- Password hash synchronization.
- Organizational unit filtering.
- Synchronization of the IT Department and Main Office OUs.
- Synchronization of employee identities.
- Synchronization of departmental security groups.

During installation, I encountered an authentication and application registration issue involving error AADSTS700016.

I resolved the issue by reinstalling and configuring Entra Connect using an administrative identity belonging to the dedicated lab tenant.

<p align="center">
  <img src="Screenshots/IMG_5161.png" width="950" alt="Microsoft Entra Connect Sync configuration">
</p>

<p align="center">
  <em>Figure: Microsoft Entra Connect Sync installation and configuration.</em>
</p>

### Identity Synchronization Validation

Following synchronization, I verified that all eight original employee identities appeared in Microsoft Entra ID.

The tenant contained eleven user identities at that stage, consisting of eight synchronized employee accounts and three cloud-only administrative accounts.

<p align="center">
  <img src="Screenshots/IMG_5162.png" width="950" alt="Synchronized Microsoft Entra user identities">
</p>

<p align="center">
  <em>Figure: Synchronized employee identities and cloud-only administrative accounts in Microsoft Entra ID.</em>
</p>

I also confirmed that the five existing Active Directory security groups synchronized successfully.

<p align="center">
  <img src="Screenshots/IMG_5163.png" width="950" alt="Synchronized Active Directory security groups">
</p>

<p align="center">
  <em>Figure: On-premises security groups synchronized to Microsoft Entra ID.</em>
</p>

To validate authentication from an employee perspective, I signed in using Ivan's synchronized identity and accessed the Microsoft My Apps portal.

<p align="center">
  <img src="Screenshots/IMG_5164.png" width="950" alt="Employee authentication through Microsoft My Apps">
</p>

<p align="center">
  <em>Figure: Successful cloud authentication using Ivan's synchronized identity.</em>
</p>

Microsoft Authenticator was also configured for administrative authentication.

<p align="center">
  <img src="Screenshots/IMG_5165.png" width="950" alt="Administrative multifactor authentication">
</p>

<p align="center">
  <em>Figure: Microsoft Authenticator configuration for the synchronization administrative account.</em>
</p>

<p align="center">
  <img src="Diagrams/02-directory-synchronization.png" width="950" alt="Active Directory and Microsoft Entra synchronization">
</p>

<p align="center">
  <em>Figure: Directory synchronization and password hash synchronization between Active Directory and Microsoft Entra ID.</em>
</p>

### Phase Outcome

- Dedicated Microsoft Entra tenant established.
- Eight employee identities synchronized.
- Five security groups synchronized.
- Cloud-only administrative identities established.
- Password hash synchronization implemented.
- Employee cloud authentication validated.

---

## Part 2 – Security Foundations and AWS Federation

The second phase focused on strengthening authentication and extending the hybrid identity environment into AWS.

### Multifactor and Passwordless Authentication

Microsoft Authenticator and passkey authentication were registered for all eight original employee accounts and two administrative accounts.

This provided strong authentication capabilities without requiring separate AWS credentials for each federated employee.

<p align="center">
  <img src="Screenshots/IMG_4905.png" width="950" alt="Microsoft Entra authentication methods">
</p>

<p align="center">
  <em>Figure: Registered authentication methods for Ivan's employee identity.</em>
</p>

### AWS Account Security

I created a dedicated AWS account for the Backrooms.local environment.

The AWS root account was secured with multifactor authentication and reserved for tasks requiring root access.

A separate IAM administrative identity named backrooms-admin was created for routine administrative operations.

### AWS Cost Management

To help remain within the lab's financial constraints, I configured:

- AWS budget monitoring.
- Spending alerts.
- Available spending safeguards.
- AWS Cost Anomaly Detection.
- Email notifications for unexpected spending.

<p align="center">
  <img src="Screenshots/IMG_4906.png" width="950" alt="AWS budget configuration">
</p>

<p align="center">
  <em>Figure: AWS budget monitoring configured for the lab environment.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4907.png" width="950" alt="AWS cost anomaly detection">
</p>

<p align="center">
  <em>Figure: AWS Cost Anomaly Detection configured to monitor unexpected spending.</em>
</p>

### AWS Administrative Identity

The backrooms-admin IAM user was assigned the AdministratorAccess managed policy for lab administration and secured with passkey-based MFA.

Employee access was handled separately through AWS IAM Identity Center and restricted permission sets.

<p align="center">
  <img src="Screenshots/IMG_4908.png" width="950" alt="Dedicated AWS IAM administrative account">
</p>

<p align="center">
  <em>Figure: Dedicated AWS administrative identity used instead of the root account for routine administration.</em>
</p>

### AWS IAM Identity Center

AWS IAM Identity Center was enabled in the US East (N. Virginia) region.

Microsoft Entra ID was configured as the external identity provider.

The integration established two separate capabilities:

| Integration | Function |
|---|---|
| SAML Federation | Authentication and single sign-on |
| SCIM Provisioning | Creation and lifecycle synchronization of assigned AWS identities |

An enterprise application was configured in Microsoft Entra ID to support the integration.

The four original IT Department employees were assigned to the AWS enterprise application:

- Ivan Beck
- Anthony Dawkins
- Marvin Leigh
- Peter Tench

<p align="center">
  <img src="Screenshots/IMG_4909.png" width="950" alt="AWS enterprise application assignments">
</p>

<p align="center">
  <em>Figure: IT Department employee assignments to the AWS enterprise application.</em>
</p>

### User Provisioning

SCIM provisioning was configured and tested to provision the assigned employee identities into AWS IAM Identity Center.

The four employee identities appeared in AWS alongside an existing manually created lab identity.

<p align="center">
  <img src="Screenshots/IMG_4910.png" width="950" alt="Microsoft Entra and AWS provisioned identities">
</p>

<p align="center">
  <em>Figure: Provisioned employee identities in Microsoft Entra ID and AWS IAM Identity Center.</em>
</p>

<p align="center">
  <img src="Diagrams/03-aws-federation-and-provisioning.png" width="950" alt="AWS federation and SCIM provisioning">
</p>

<p align="center">
  <em>Figure: SAML authentication and SCIM identity provisioning between Microsoft Entra ID and AWS IAM Identity Center.</em>
</p>

### Licensing Limitation

I created a Microsoft Entra security group named Backrooms Research Team with the intention of using group-based access assignment.

However, group-based assignment to the AWS enterprise application required additional Entra licensing that was not available in the free-tier environment.

To remain within the project constraints, I used individual enterprise application assignments and individually assigned AWS permission sets.

This design preserved least-privilege access while documenting an opportunity for future automation.

### Phase Outcome

- Strong authentication methods registered.
- Dedicated AWS account secured.
- AWS administrative identity established.
- Cloud cost monitoring configured.
- SAML federation established.
- SCIM provisioning successfully tested.
- Four employee identities provisioned into AWS.

---

## Part 3 – Extend: Cloud Resource Access

After establishing hybrid identities and AWS federation, I deployed cloud resources and configured authorization according to employee responsibilities.

### Business Requirements

The two departments required different cloud resources.

| Department | Cloud Platform | Resource Purpose |
|---|---|---|
| IT Department | AWS | Anomaly research and restricted project databases |
| Main Office | Azure | Finance, operations and human resources document storage |

Access was restricted according to business requirements rather than granting broad administrative permissions.

### AWS DynamoDB Databases

Two DynamoDB tables were created to support fictional research operations.

| Table | Partition Key | Purpose |
|---|---|---|
| Backrooms-Anomalies | Anomoly-ID | Research observations and anomaly tracking |
| Project-Lost | Person-ID | Restricted missing-person research records |

Both tables were configured in the US East (N. Virginia) region with:

- Standard table class.
- On-demand capacity.
- String partition keys.
- No sort key.

The Anomoly-ID partition key reflects the exact spelling used in the lab implementation.

<p align="center">
  <img src="Screenshots/IMG_4911.png" width="950" alt="Amazon DynamoDB research tables">
</p>

<p align="center">
  <em>Figure: Initial DynamoDB table configuration for research and restricted project data.</em>
</p>

### AWS Permission Set Design

Multi-account permissions were enabled in AWS IAM Identity Center.

I created two custom permission sets:

- Backrooms-Anomaly-Research-Group
- Project-Lost-CLASSIFIED

Each permission set used a manually written inline IAM policy restricting database operations to its designated DynamoDB table.

The following actions were initially allowed:

| IAM Action | Purpose |
|---|---|
| dynamodb:GetItem | Retrieve an individual record |
| dynamodb:Query | Retrieve matching records |
| dynamodb:Scan | Read table records |
| dynamodb:DescribeTable | View table information |
| dynamodb:PutItem | Create records |
| dynamodb:UpdateItem | Modify records |

The policies did not grant unrestricted DynamoDB administration or record deletion permissions.

### Anomaly Research Permission Set

The Backrooms-Anomaly-Research-Group permission set authorized the IT research team to access the Backrooms-Anomalies table.

<p align="center">
  <img src="Screenshots/IMG_4912.png" width="950" alt="Anomaly research DynamoDB inline IAM policy">
</p>

<p align="center">
  <em>Figure: Resource-scoped inline IAM policy for the anomaly research table.</em>
</p>

### Project Lost Permission Set

The Project-Lost-CLASSIFIED permission set authorized access to the restricted Project-Lost table.

Only Ivan and Anthony were assigned this permission set.

<p align="center">
  <img src="Screenshots/IMG_4913.png" width="950" alt="Restricted Project Lost DynamoDB inline IAM policy">
</p>

<p align="center">
  <em>Figure: Separate resource-scoped inline IAM policy for the classified Project-Lost table.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4914.png" width="950" alt="AWS IAM Identity Center custom permission sets">
</p>

<p align="center">
  <em>Figure: Both custom permission sets created in AWS IAM Identity Center.</em>
</p>

### Initial AWS Access Assignments

| Employee | Anomaly Research | Project Lost |
|---|---|---|
| Ivan Beck | Allowed | Allowed |
| Anthony Dawkins | Allowed | Allowed |
| Marvin Leigh | Allowed | Not assigned |
| Peter Tench | Allowed | Not assigned |
| Clark | Not assigned | Not assigned |
| Mary Kline | Not assigned | Not assigned |
| Kat Taylor | Not assigned | Not assigned |
| Bobby Franklin | Not assigned | Not assigned |

<p align="center">
  <img src="Screenshots/IMG_4915.png" width="950" alt="AWS account permission set assignments">
</p>

<p align="center">
  <em>Figure: Individual employee permission set assignments based on research responsibilities.</em>
</p>

<p align="center">
  <img src="Diagrams/04-aws-permission-model.png" width="950" alt="AWS permission set access model">
</p>

<p align="center">
  <em>Figure: AWS permission set assignments and table-specific authorization, including the final lifecycle state.</em>
</p>

### Azure Blob Storage Deployment

To support the Main Office, I created a dedicated Azure resource group named Backrooms-RG.

A storage account named backroomsmainoffice was configured with:

| Setting | Configuration |
|---|---|
| Performance | Standard |
| Redundancy | Locally redundant storage (LRS) |
| Access Tier | Hot |
| Anonymous Blob Access | Disabled |
| Secure Transfer | Required |
| Shared Key Access | Disabled |

Three private Blob Storage containers were created:

| Container | Purpose |
|---|---|
| finances | Financial documentation |
| operations | Operational documentation |
| hr-management | Restricted HR and management documentation |

The storage account was designed to mirror the departmental access model established within the existing on-premises infrastructure.

### Azure Role-Based Access Control

Rather than assigning permissions individually to Main Office employees, I reused synchronized Active Directory security groups.

| Security Group | Azure Role | Scope |
|---|---|---|
| SG-MainOffice-RW | Storage Blob Data Contributor | finances container |
| SG-MainOffice-RW | Storage Blob Data Contributor | operations container |
| SG-HRManagement-RW | Storage Blob Data Contributor | hr-management container |
| SG-MainOffice-RW | Reader | Storage account |
| SG-HRManagement-RW | Reader | Storage account |

The Reader assignments were added after testing revealed that users could not discover the storage account through the Azure portal without appropriate management-plane visibility.

The Reader role provided storage account visibility without independently granting access to blob contents.

Data access remained governed by container-scoped Storage Blob Data Contributor assignments.

<p align="center">
  <img src="Screenshots/IMG_4916.png" width="950" alt="Azure HR container role assignments">
</p>

<p align="center">
  <em>Figure: Container-scoped Azure RBAC assignment for the synchronized HR and management security group.</em>
</p>

### Azure Storage Validation

I signed in using Clark's employee identity and uploaded nine fictional business documents, with three documents placed in each container.

Microsoft Entra authentication was used instead of storage account access keys.

<p align="center">
  <img src="Screenshots/IMG_4917.png" width="950" alt="Azure Blob Storage HR documents">
</p>

<p align="center">
  <em>Figure: Fictional HR documents accessed through Microsoft Entra authentication.</em>
</p>

<p align="center">
  <img src="Diagrams/05-azure-group-based-rbac.png" width="950" alt="Azure group-based role-based access control">
</p>

<p align="center">
  <em>Figure: Group-based Azure authorization using synchronized Active Directory security groups and container-scoped role assignments.</em>
</p>

### Phase Outcome

- Two AWS DynamoDB tables deployed.
- Two custom AWS permission sets implemented.
- Restricted research access separated from general research access.
- Azure resource group and storage account deployed.
- Three private Blob Storage containers configured.
- Group-based Azure RBAC implemented.
- Azure storage access validated using an employee identity.

---

## Part 4 – Single Sign-On and Access Validation

Configuring permissions is one thing. Proving they work as intended is another.

This phase shifted from administrative configuration to employee-level authentication and authorization testing.

### Federated Employee Authentication

I signed in using Marvin's Microsoft Entra identity and passkey authentication.

Following authentication, I accessed the AWS access portal through AWS IAM Identity Center.

Marvin was presented with his assigned Backrooms-Anomaly-Research-Group permission set.

The Project-Lost-CLASSIFIED permission set was not assigned to his account.

<p align="center">
  <img src="Screenshots/IMG_4918.png" width="950" alt="Marvin federated AWS access portal">
</p>

<p align="center">
  <em>Figure: Successful federated AWS access showing Marvin's assigned research permission set.</em>
</p>

### Least-Privilege Validation

After accessing the AWS Management Console as Marvin, I observed access-denied responses for cost management functionality.

Security-related administrative services were also restricted during testing.

These results were consistent with the limited responsibilities assigned to the research employee.

<p align="center">
  <img src="Screenshots/IMG_4919.png" width="950" alt="AWS administrative access denied">
</p>

<p align="center">
  <em>Figure: Restricted AWS employee session displaying denied access to cost and billing information.</em>
</p>

### DynamoDB Permission Troubleshooting

During employee-level testing, I discovered that the original inline IAM policies did not include the permission necessary to list DynamoDB tables through the AWS console.

The original policies allowed table-specific operations but omitted dynamodb:ListTables.

I added a separate policy statement to both permission sets allowing:

    dynamodb:ListTables

With the resource scope:

    *

ListTables requires a broader resource scope because it operates on the table listing rather than an individual table.

The existing read and write operations remained scoped to their designated tables.

Both permission sets were reprovisioned after the policy changes.

This resolved the console usability issue without granting broad access to table contents.

A separate table naming mismatch was also identified for Project-Lost. Because the table was empty, I recreated it using the exact resource name required by the permission set policy.

<p align="center">
  <img src="Screenshots/IMG_4920.png" width="950" alt="Authorized DynamoDB table access">
</p>

<p align="center">
  <em>Figure: DynamoDB console access following the permission set corrections.</em>
</p>

### Research Database Validation

Using Marvin's employee identity, I populated Backrooms-Anomalies with six fictional research observations.

The records included:

- Anomaly identifiers.
- Observation dates.
- Research categories.
- Locations.
- Descriptions.
- Reporting personnel.

The records ranged from ANM-001 through ANM-006.

<p align="center">
  <img src="Screenshots/IMG_4921.png" width="950" alt="Anomaly research database records">
</p>

<p align="center">
  <em>Figure: Six fictional research observations populated through an authorized employee account.</em>
</p>

### Restricted Database Validation

Using Ivan's employee identity and the Project-Lost-CLASSIFIED permission set, I populated Project-Lost with four fictional missing-person records.

Marvin's access to Project-Lost table details was denied during testing, while Ivan successfully accessed and populated the table.

<p align="center">
  <img src="Screenshots/IMG_4922.png" width="950" alt="Restricted Project Lost database records">
</p>

<p align="center">
  <em>Figure: Four fictional Project-Lost records entered using an authorized identity.</em>
</p>

### Fictional Business Context

To illustrate the business requirements behind the research databases, I used the existing internal mail server to simulate communication between Anthony and Ivan.

Anthony reported that the organization needed a centralized method of tracking unusual observations and managing sensitive information regarding fictional missing personnel.

Ivan responded by establishing two separate research functions, with Project Lost restricted to authorized personnel.

<p align="center">
  <img src="Screenshots/IMG_4925.png" width="950" alt="Internal research requirements email">
</p>

<p align="center">
  <em>Figure: Fictional internal communication establishing business requirements for research data storage.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4926.png" width="950" alt="Internal Project Lost authorization email">
</p>

<p align="center">
  <em>Figure: Fictional management response establishing the restricted Project Lost research initiative.</em>
</p>

### Phase Outcome

- Microsoft Entra passkey authentication validated.
- AWS federated single sign-on validated.
- Missing DynamoDB console permissions identified and corrected.
- Resource naming inconsistency resolved.
- Authorized DynamoDB operations successfully tested.
- Unauthorized resource access validated.
- Six anomaly records and four restricted project records created.

---

## Part 5 – Operate: Identity Lifecycle Management

Employees join, change roles and leave organizations. Their access should evolve alongside them.

This phase simulated joiner, mover and leaver (JML) scenarios across the hybrid cloud environment.

The scenarios involved:

- On-premises Active Directory.
- Microsoft Entra ID.
- AWS IAM Identity Center.
- Azure Blob Storage.
- The Ubuntu file server.
- Internal email services.

### Lifecycle Scenario

Following an unsuccessful search for Peter after a fictional Backrooms expedition, management initiated his offboarding.

Mary was transferred from the Main Office into IT and research to assume Peter's responsibilities.

Her former human resources responsibilities were subsequently assigned to a new employee, Priya Nair.

<p align="center">
  <img src="Diagrams/06-identity-lifecycle.png" width="950" alt="Joiner mover leaver identity lifecycle">
</p>

<p align="center">
  <em>Figure: Employee lifecycle scenarios showing identity creation, departmental transfer and access revocation across the hybrid environment.</em>
</p>

### Internal Business Communications

I used the existing internal email infrastructure to establish fictional business authorization and context for the lifecycle changes.

<p align="center">
  <img src="Screenshots/IMG_4927.png" width="950" alt="Peter offboarding and Mary departmental transfer communication">
</p>

<p align="center">
  <em>Figure: Fictional management communication authorizing Peter's offboarding and Mary's transfer to IT and research.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4928.png" width="950" alt="Priya Nair employee onboarding communication">
</p>

<p align="center">
  <em>Figure: Fictional internal announcement introducing Priya Nair as the new Main Office employee.</em>
</p>

### Leaver – Employee Offboarding

**Employee:** Peter Tench

**Objective:** Revoke employee access while preserving organizational data.

Peter's Active Directory account was disabled, and a delta synchronization was initiated through Microsoft Entra Connect.

<p align="center">
  <img src="Screenshots/IMG_4929.png" width="950" alt="Peter Active Directory account disabled">
</p>

<p align="center">
  <em>Figure: Peter's on-premises Active Directory account successfully disabled.</em>
</p>

I attempted to authenticate using Peter's Microsoft Entra identity to validate the loss of cloud sign-in access.

The passkey authentication attempt failed.

<p align="center">
  <img src="Screenshots/IMG_4930.png" width="950" alt="Peter failed cloud authentication">
</p>

<p align="center">
  <em>Figure: Failed Microsoft Entra authentication following Peter's account deactivation.</em>
</p>

I independently verified that Peter's synchronized Microsoft Entra account reflected the disabled account status.

<p align="center">
  <img src="Screenshots/IMG_4931.png" width="950" alt="Peter disabled Microsoft Entra account">
</p>

<p align="center">
  <em>Figure: Microsoft Entra ID reflecting Peter's disabled account status.</em>
</p>

SCIM provisioning subsequently propagated the account deactivation to AWS IAM Identity Center.

Peter's Backrooms-Anomaly-Research-Group permission set assignment was also removed.

<p align="center">
  <img src="Screenshots/IMG_4932.png" width="950" alt="Peter disabled AWS IAM Identity Center account">
</p>

<p align="center">
  <em>Figure: AWS IAM Identity Center confirming the disabled status of Peter's SCIM-provisioned identity.</em>
</p>

As part of the fictional project storyline, Peter was added to the restricted Project-Lost database by Ivan.

<p align="center">
  <img src="Screenshots/IMG_4933.png" width="950" alt="Peter added to Project Lost database">
</p>

<p align="center">
  <em>Figure: Peter's fictional missing-person record added to the restricted database as PL-005.</em>
</p>

#### Offboarding Actions

- Disabled the Active Directory account.
- Synchronized the account status to Microsoft Entra ID.
- Confirmed failed cloud authentication.
- Confirmed AWS IAM Identity Center account deactivation.
- Removed the AWS permission set assignment.
- Verified denied Linux authentication.
- Changed the mailbox password to prevent continued employee access.
- Configured mail forwarding to Ivan.
- Preserved original email messages and employee records.

### Mover – Departmental Transfer

**Employee:** Mary Kline

**Objective:** Remove obsolete permissions and grant permissions required by the new role.

Mary was transferred from the Main Office organizational unit into the IT Department organizational unit.

Her Active Directory security group memberships were updated.

| Security Group | Action |
|---|---|
| Main Office End Users | Removed |
| SG-MainOffice-RW | Removed |
| SG-HRManagement-RW | Removed |
| SG-ITDept-RW | Added |
| SG-Public-RW | Retained |
| Domain Users | Retained |

<p align="center">
  <img src="Screenshots/IMG_4934.png" width="950" alt="Mary updated Active Directory group memberships">
</p>

<p align="center">
  <em>Figure: Mary's updated Active Directory group memberships and placement within the IT Department organizational unit.</em>
</p>

Following synchronization, Mary was assigned to the AWS enterprise application and provisioned into AWS IAM Identity Center.

The Backrooms-Anomaly-Research-Group permission set was assigned to her account.

She was not assigned the Project-Lost-CLASSIFIED permission set.

<p align="center">
  <img src="Screenshots/IMG_4935.png" width="950" alt="Mary AWS research permission set">
</p>

<p align="center">
  <em>Figure: Mary's federated AWS access portal reflecting her newly assigned research permission set.</em>
</p>

Employee-level testing confirmed that Mary could access the anomaly research table but was denied access to Project-Lost.

I also verified that the Azure storage account was no longer visible through her employee session following removal from the Main Office security groups.

Testing of Linux file permissions further confirmed that her HR directory access had been removed and IT Department access had been granted.

### Joiner – Employee Onboarding

**Employee:** Priya Nair

**Objective:** Provision a new employee with access appropriate to her responsibilities.

Priya's account was created in the Main Office organizational unit.

The following Active Directory group memberships were assigned:

- Domain Users
- Main Office End Users
- SG-MainOffice-RW
- SG-HRManagement-RW
- SG-Public-RW

<p align="center">
  <img src="Screenshots/IMG_4936.png" width="950" alt="Priya Active Directory account and security groups">
</p>

<p align="center">
  <em>Figure: Priya's newly created Active Directory identity and departmental security group memberships.</em>
</p>

After synchronization, I confirmed that Priya's identity and assigned departmental groups appeared in Microsoft Entra ID.

Microsoft Authenticator and passkey authentication were registered for her cloud identity.

Because her job responsibilities did not require AWS research access, no AWS permission set was assigned.

### Mailbox Administration

A mailbox was created for Priya using hMailServer.

The mailbox was configured within Mozilla Thunderbird on the Main Office workstation.

<p align="center">
  <img src="Screenshots/IMG_4937.png" width="950" alt="Priya hMailServer mailbox creation">
</p>

<p align="center">
  <em>Figure: Newly provisioned mailbox for Priya within the existing internal mail infrastructure.</em>
</p>

For Peter's offboarding, mail forwarding was configured to redirect incoming messages to Ivan while retaining the original messages.

Peter's mailbox password was changed separately to secure access while preserving business communications.

<p align="center">
  <img src="Screenshots/IMG_4938.png" width="950" alt="Peter mailbox forwarding configuration">
</p>

<p align="center">
  <em>Figure: Mail forwarding configured for Peter's former mailbox with original message retention enabled.</em>
</p>

To validate Priya's mailbox, I simulated a two-way email exchange between Priya and Clark.

<p align="center">
  <img src="Screenshots/IMG_4939.png" width="950" alt="Priya inbound and outbound email validation">
</p>

<p align="center">
  <em>Figure: Successful inbound and outbound email communication between the newly onboarded employee and Clark.</em>
</p>

### Cloud Security Group Validation

I reviewed the synchronized SG-MainOffice-RW security group to verify that Priya had inherited the appropriate group membership and that Mary was no longer included.

<p align="center">
  <img src="Screenshots/IMG_4940.png" width="950" alt="Updated synchronized Main Office security group">
</p>

<p align="center">
  <em>Figure: Updated Microsoft Entra group membership reflecting Priya's onboarding and Mary's departmental transfer.</em>
</p>

### Azure Resource Access Validation

I signed in using Priya's employee identity and verified access to all three business containers:

- finances
- operations
- hr-management

These permissions were inherited through synchronized security groups rather than individual Azure role assignments.

<p align="center">
  <img src="Screenshots/IMG_4941.png" width="950" alt="Priya Azure Blob Storage access">
</p>

<p align="center">
  <em>Figure: Azure storage account and private containers accessible through the new employee's group-based role assignments.</em>
</p>

### Linux File Server Access Validation

The existing Ubuntu file server was used to verify that the lifecycle changes also affected on-premises resources.

After refreshing Winbind, I tested authentication and directory access using Mary, Priya and Peter's domain accounts.

The following results were observed:

| Employee | Human Resources Directory | IT Department Directory | Authentication |
|---|---|---|---|
| Mary Kline | Denied | Allowed | Successful |
| Priya Nair | Allowed | Denied | Successful |
| Peter Tench | No effective access | No effective access | Failed |

During testing, I initially attempted directory operations while still authenticated as the local Linux account. I used whoami to confirm the active identity and then switched into the appropriate domain user sessions.

This ensured that the subsequent permission tests reflected employee-level access rather than the local administrative account.

<p align="center">
  <img src="Screenshots/IMG_4942.png" width="950" alt="Linux file server joiner mover leaver validation">
</p>

<p align="center">
  <em>Figure: Linux authentication and directory listing tests validating Mary's transferred access, Priya's newly granted access and Peter's disabled identity.</em>
</p>

### Additional Workstation Troubleshooting

During the lifecycle simulation, Clark encountered an issue connecting to the Main Office virtual machine through Hyper-V Enhanced Session Mode.

I resolved the issue by adding the appropriate Main Office security group to the virtual machine's local Remote Desktop Users group.

This restored the required workstation access for the simulated business workflow.

### Lifecycle Validation Summary

| Control | Peter – Leaver | Mary – Mover | Priya – Joiner |
|---|---|---|---|
| Active Directory | Disabled | Updated | Created |
| Microsoft Entra ID | Disabled | Synchronized | Provisioned |
| AWS IAM Identity Center | Disabled | Provisioned | Not required |
| Anomaly Research | Revoked | Granted | Not assigned |
| Project Lost | No access | Denied | Not assigned |
| Azure Blob Storage | No assignment | Previous access removed | Granted through groups |
| Linux HR Directory | No effective access | Denied | Allowed |
| Linux IT Directory | No effective access | Allowed | Denied |
| Internal Mail | Secured and forwarded | Existing mailbox retained | Created and tested |

### Phase Outcome

- Employee offboarding validated across multiple systems.
- Departmental transfer completed without retaining previous departmental access.
- New employee successfully onboarded.
- Group-based Azure permissions inherited by a new employee.
- AWS access reassigned according to business responsibilities.
- Linux file access validated through employee sessions.
- Internal email provisioning and continuity addressed.

---

## Part 6 – Prove: Administration and Identity Governance

The final phase focused on delegated administration, account security, authentication monitoring, identity governance and documented evidence.

### Delegated Help Desk Administration

As part of Mary's new IT responsibilities, I assigned her the built-in Helpdesk Administrator role in Microsoft Entra ID.

The objective was to provide an appropriate administrative role for help desk activities without granting Global Administrator privileges.

<p align="center">
  <img src="Screenshots/IMG_4944.png" width="950" alt="Microsoft Entra Helpdesk Administrator delegation">
</p>

<p align="center">
  <em>Figure: Mary assigned the built-in Microsoft Entra Helpdesk Administrator role.</em>
</p>

### Password Reset Licensing Limitation

I signed in using Mary's identity and attempted to perform a cloud-based password reset for Priya.

The operation was blocked because the synchronized identity environment did not have password writeback configured under the available licensing.

Rather than expanding administrative permissions unnecessarily, I documented the limitation and performed the password reset through on-premises Active Directory.

Password hash synchronization was then used to propagate the updated credential information to Microsoft Entra ID.

<p align="center">
  <img src="Diagrams/07-helpdesk-password-recovery.png" width="950" alt="Delegated help desk and password recovery workflow">
</p>

<p align="center">
  <em>Figure: Delegated help desk administration, password writeback limitation and on-premises password recovery workflow.</em>
</p>

### Account Lockout Policy

To strengthen on-premises account security, I configured an account lockout policy through the Default Domain Policy.

| Policy | Configuration |
|---|---|
| Account Lockout Threshold | 7 invalid password attempts |
| Account Lockout Duration | 30 minutes |

Group Policy was refreshed using gpupdate.

I then simulated repeated incorrect password attempts against Priya's account using the Main Office workstation.

After seven invalid attempts, the account was successfully locked.

<p align="center">
  <img src="Screenshots/IMG_4945.png" width="950" alt="Windows domain account lockout validation">
</p>

<p align="center">
  <em>Figure: Windows sign-in denied following the configured domain account lockout threshold.</em>
</p>

### Account Recovery

Using Active Directory Users and Computers, I:

1. Identified the locked employee account.
2. Unlocked the account.
3. Issued a temporary password.
4. Required a password change at the next logon.
5. Validated successful employee authentication and password replacement.
6. Verified that the updated credential information synchronized to Microsoft Entra ID.

No temporary or permanent passwords were recorded in the project documentation.

<p align="center">
  <img src="Screenshots/IMG_4946.png" width="950" alt="Active Directory account unlock and password change requirement">
</p>

<p align="center">
  <em>Figure: Priya's account recovery configuration requiring a password change at the next logon.</em>
</p>

<p align="center">
  <img src="Screenshots/IMG_4947.png" width="950" alt="Successful Active Directory password reset">
</p>

<p align="center">
  <em>Figure: Confirmation that Priya's password was successfully reset through Active Directory.</em>
</p>

### Authentication Monitoring

I reviewed Microsoft Entra sign-in logs to validate authentication behavior and examine successful and failed sign-in events.

Peter's failed passkey authentication event was identified with error code 500344.

The event indicated that the account was not found for the FIDO sign-in flow.

Combined with the independently verified disabled account status in Active Directory, Microsoft Entra ID and AWS IAM Identity Center, this provided supporting evidence for the offboarding validation.

<p align="center">
  <img src="Screenshots/IMG_4948.png" width="950" alt="Microsoft Entra failed authentication event">
</p>

<p align="center">
  <em>Figure: Failed FIDO authentication recorded in Microsoft Entra sign-in logs following the offboarding scenario.</em>
</p>

I also reviewed a successful sign-in event where the multifactor authentication requirement was satisfied.

The event indicated that the MFA requirement had been satisfied through an existing token claim.

<p align="center">
  <img src="Screenshots/IMG_4949.png" width="950" alt="Microsoft Entra successful MFA authentication event">
</p>

<p align="center">
  <em>Figure: Successful authentication event showing a satisfied multifactor authentication requirement.</em>
</p>

### Identity Governance

I conducted a manual access review across the hybrid environment to compare expected employee permissions with actual observed assignments and access validation results.

The review encompassed:

- Active Directory security group memberships.
- Employee account status.
- AWS permission set assignments.
- Azure role assignments.
- Microsoft Entra administrative roles.
- Linux departmental file access.
- Restricted research data authorization.

<p align="center">
  <img src="Diagrams/08-access-validation-and-governance.png" width="950" alt="Hybrid identity governance and access validation">
</p>

<p align="center">
  <em>Figure: Access validation and governance process across on-premises identities, cloud authentication, resource authorization and supporting documentation.</em>
</p>

### Phase Outcome

- Delegated Entra help desk administration implemented.
- Password writeback limitation identified and documented.
- On-premises account lockout policy configured.
- Account lockout successfully simulated.
- Account recovery and temporary password procedures validated.
- Password synchronization following recovery validated.
- Authentication logs reviewed.
- Final manual access review completed.
- Change management documentation finalized.

---

## Final Access Review

Following the completion of the identity lifecycle scenarios, the organization contained eight active employee identities and one retained disabled employee identity.

### Final Organizational Structure

| Employee | Department | Account Status |
|---|---|---|
| Ivan Beck | IT Department | Active |
| Anthony Dawkins | IT Department | Active |
| Marvin Leigh | IT Department | Active |
| Mary Kline | IT Department | Active |
| Clark | Main Office | Active |
| Kat Taylor | Main Office | Active |
| Bobby Franklin | Main Office | Active |
| Priya Nair | Main Office | Active |
| Peter Tench | Former IT Department | Disabled |

### Final AWS Access Matrix

| Employee | Backrooms-Anomalies | Project-Lost |
|---|---|---|
| Ivan Beck | Allowed | Allowed |
| Anthony Dawkins | Allowed | Allowed |
| Marvin Leigh | Allowed | Not assigned |
| Mary Kline | Allowed | Not assigned |
| Clark | Not assigned | Not assigned |
| Kat Taylor | Not assigned | Not assigned |
| Bobby Franklin | Not assigned | Not assigned |
| Priya Nair | Not assigned | Not assigned |
| Peter Tench | Revoked | No access |

### Final Azure Access Matrix

| Employee | Finances | Operations | HR Management |
|---|---|---|---|
| Clark | Allowed | Allowed | Allowed |
| Priya Nair | Allowed | Allowed | Allowed |
| Kat Taylor | Allowed | Allowed | Not assigned |
| Bobby Franklin | Allowed | Allowed | Not assigned |
| Ivan Beck | Not assigned | Not assigned | Not assigned |
| Anthony Dawkins | Not assigned | Not assigned | Not assigned |
| Marvin Leigh | Not assigned | Not assigned | Not assigned |
| Mary Kline | Revoked | Revoked | Revoked |
| Peter Tench | No access | No access | No access |

Mary's Microsoft Entra Helpdesk Administrator role is a directory administrative role and is separate from Azure resource access permissions.

### Final Linux File Access Matrix

| Employee | Public | IT Department | Main Office General | HR / Management |
|---|---|---|---|---|
| Ivan Beck | Allowed | Allowed | Restricted | Restricted |
| Anthony Dawkins | Allowed | Allowed | Restricted | Restricted |
| Marvin Leigh | Allowed | Allowed | Restricted | Restricted |
| Mary Kline | Allowed | Allowed | Restricted | Restricted |
| Clark | Allowed | Restricted | Allowed | Allowed |
| Kat Taylor | Allowed | Restricted | Allowed | Restricted |
| Bobby Franklin | Allowed | Restricted | Allowed | Restricted |
| Priya Nair | Allowed | Restricted | Allowed | Allowed |
| Peter Tench | No effective access | No effective access | No effective access | No effective access |

The matrix represents the intended departmental authorization model and final access review. Representative positive and negative access tests were performed during the lifecycle scenarios.

### Access Review Findings

The review found that the documented effective permissions aligned with employee responsibilities.

The review also identified that Peter's disabled Active Directory account retained memberships in:

- SG-ITDept-RW
- SG-Public-RW

Although the tested disabled account could no longer authenticate, retaining these memberships represents a potential governance concern if the account were subsequently re-enabled.

Removal of obsolete group memberships was identified as a future cleanup opportunity.

The disabled account itself was retained to preserve the organizational identity record.

---

## Troubleshooting and Lessons Learned

Several issues encountered throughout the project provided practical experience with hybrid identity administration and cloud authorization.

| Issue | Resolution | Lesson Learned |
|---|---|---|
| Entra Connect installation authentication failure | Reinstalled and configured using the dedicated tenant's administrative identity | Verify tenant context and identity configuration during hybrid integration |
| Entra group-based enterprise application assignment unavailable | Used individual AWS enterprise application and permission set assignments | Licensing affects identity architecture and automation capabilities |
| Azure storage account not visible to authorized employees | Added storage account-scoped Reader assignments | Management-plane visibility and data-plane authorization are separate |
| DynamoDB tables unavailable through the AWS console | Added ListTables and reprovisioned the permission sets | Least-privilege policies must account for necessary interface operations |
| Project-Lost resource name mismatch | Recreated the empty table using the correct resource name | Resource identifiers must match IAM policy definitions |
| Main Office Enhanced Session connection issue | Added the appropriate security group to Remote Desktop Users | Infrastructure access may depend on separate local permissions |
| Linux file access initially tested under the wrong identity | Confirmed the active identity with whoami and switched into employee sessions | Always verify the security context used during permission testing |
| Updated Linux identity information required validation | Refreshed Winbind and initiated new domain user sessions | Directory changes and cached identity information can affect access testing |
| Cloud password reset blocked | Completed the recovery through Active Directory and synchronized the updated password hash | Password writeback and password hash synchronization serve different purposes |
| Residual group memberships remained on a disabled account | Documented the finding in the final access review | Offboarding should address both account status and obsolete entitlements |

### Key Lessons

- Authentication and authorization are separate security processes.
- Identity provisioning and federated authentication serve different purposes.
- Group-based access management reduces repetitive administration.
- Synchronization and provisioning do not necessarily occur simultaneously across systems.
- Both successful access and denied access should be tested.
- Least-privilege access should support legitimate business workflows without granting unnecessary administrative capability.
- Disabling an identity is an important offboarding control, but entitlement cleanup and session management also require consideration.
- Licensing and cost limitations influence implementation decisions.
- Administrative changes should be documented along with their business justifications and rollback procedures.

---

## Licensing Limitations and Future Improvements

This project was designed around the capabilities available within the lab's free-tier cloud environment.

Where additional licensing was required, I documented the limitation and selected alternative methods that preserved the intended functionality.

| Limitation | Implemented Alternative | Potential Future Improvement |
|---|---|---|
| Group-based Entra enterprise application assignment unavailable | Individual user assignments | Group-based enterprise application provisioning |
| Password writeback unavailable | On-premises Active Directory password resets with password hash synchronization | Licensed password writeback integration |
| Advanced governance capabilities unavailable | Manual access review | Automated access reviews and governance workflows |
| No automated employee lifecycle workflow | Manually managed joiner, mover and leaver procedures | Automated identity lifecycle orchestration |
| Persistent group memberships on disabled account | Disabled account and documented residual entitlements | Formal entitlement cleanup during offboarding |

Additional future improvements could include:

- Conditional Access policies with appropriate licensing.
- Privileged Identity Management for administrative identities.
- Dedicated administrative accounts for delegated administrators.
- More granular administrative role scoping.
- Automated access certification and periodic entitlement reviews.
- Formal session and token revocation validation during offboarding.
- AWS workload separation into dedicated member accounts.
- Expanded AWS CloudTrail and centralized security logging.
- Automated provisioning and deprovisioning workflows.
- PowerShell and Microsoft Graph automation.
- Formalized incident response procedures.
- Additional positive and negative resource-operation testing.

These improvements are outside the completed project scope and represent potential directions for future lab development.

---

## Project Documentation

Formal documentation was maintained throughout the project to provide traceability, business justification and supporting technical evidence.

### Change Management Log

The project change log contains 54 documented entries covering the implementation lifecycle.

Each entry includes:

- Date.
- Implementation stage.
- Affected system.
- Configuration change.
- Affected accounts or resources.
- Business or technical justification.
- Rollback procedure.
- Implementation status.

All entries were documented and approved by me as part of the simulated lab change management process.

[View Backrooms.local Change Log – December 2026](Diagrams/Backrooms.local%20Change%20Log%20Dec%202026.pdf)

### Final Access Review

The final access review documents expected and actual employee permissions across the hybrid identity environment.

It includes employee account status, security groups, AWS permissions, Azure permissions and Linux file access.

The retained disabled employee account and its residual security group memberships are also documented.

[View Backrooms.local Access Review – December 2026](Diagrams/Backrooms.local%20Access%20Review%20Dec%202026.pdf)

### Supplementary Architecture and Workflow Diagrams

| Diagram | Description |
|---|---|
| [Hybrid Identity Architecture](Diagrams/01-hybrid-identity-architecture.png) | Complete on-premises and multicloud identity environment |
| [Directory Synchronization](Diagrams/02-directory-synchronization.png) | Active Directory and Microsoft Entra identity synchronization |
| [AWS Federation and Provisioning](Diagrams/03-aws-federation-and-provisioning.png) | SAML federation and SCIM provisioning |
| [AWS Permission Model](Diagrams/04-aws-permission-model.png) | Research permission sets and resource authorization |
| [Azure Group-Based RBAC](Diagrams/05-azure-group-based-rbac.png) | Synchronized security groups and Azure storage permissions |
| [Identity Lifecycle](Diagrams/06-identity-lifecycle.png) | Joiner, mover and leaver workflows |
| [Help Desk and Password Recovery](Diagrams/07-helpdesk-password-recovery.png) | Delegated administration and password recovery |
| [Access Validation and Governance](Diagrams/08-access-validation-and-governance.png) | Cross-platform access testing and governance |

### Documentation Summary

| Supporting Material | Quantity |
|---|---|
| Implementation Phases | 6 |
| Supporting Screenshots | 49 |
| Architecture and Workflow Diagrams | 8 |
| Documented Change Log Entries | 54 |
| Identity Lifecycle Scenarios | 3 |
| Supporting PDF Documents | 2 |
| Final Active Employee Identities | 8 |
| Final Disabled Employee Identities | 1 |
| DynamoDB Tables | 2 |
| Business Blob Storage Containers | 3 |

---

## Skills Demonstrated

### Identity and Access Management

- Hybrid identity architecture.
- Active Directory administration.
- Microsoft Entra ID administration.
- Directory synchronization.
- Password hash synchronization.
- Federated identity management.
- SAML single sign-on.
- SCIM identity provisioning.
- Multifactor authentication.
- Passwordless authentication.
- Role-based access control.
- Least-privilege authorization.

### AWS Administration

- AWS IAM administration.
- AWS account security.
- AWS IAM Identity Center.
- AWS Organizations account assignments.
- Custom permission set creation.
- Inline IAM policy development.
- Resource-level authorization.
- Amazon DynamoDB deployment.
- Permission set reprovisioning.
- AWS cost monitoring.

### Microsoft Azure Administration

- Azure resource group administration.
- Storage account deployment.
- Azure Blob Storage container administration.
- Azure RBAC configuration.
- Management-plane and data-plane permission separation.
- Group-based cloud resource authorization.
- Microsoft Entra-integrated storage authentication.
- Storage account security configuration.
- Azure cost monitoring.

### IT Operations and Help Desk

- Employee onboarding.
- Departmental access transfers.
- Employee offboarding.
- Account provisioning and deactivation.
- Security group administration.
- Delegated help desk administration.
- Account lockout troubleshooting.
- Password resets and account recovery.
- Group Policy configuration.
- Mailbox provisioning.
- Email forwarding and business continuity.
- Cross-platform authentication troubleshooting.

### Linux Administration

- Active Directory-integrated Linux authentication.
- Winbind identity integration.
- Domain user session validation.
- Security group membership verification.
- Departmental file access validation.
- Permission troubleshooting.

### Security and Governance

- Positive and negative access testing.
- Authentication monitoring.
- Sign-in log analysis.
- Manual access reviews.
- Entitlement review.
- Identification of residual access risks.
- Security control validation.
- Change management.
- Business justification documentation.
- Rollback planning.
- Technical architecture documentation.

---

## Project Conclusion

The Backrooms.local Hybrid Cloud Identity and Access Management Lab successfully expanded my existing on-premises infrastructure into a centralized hybrid cloud identity environment.

Throughout this project, I integrated Active Directory with Microsoft Entra ID, established federated AWS authentication, implemented resource-specific permission sets, configured group-based Azure authorization and validated employee access across cloud and on-premises systems.

The project moved beyond initial infrastructure configuration by simulating practical organizational responsibilities, including employee onboarding, departmental transfers, offboarding, delegated help desk administration, account recovery and identity governance.

The implementation also provided hands-on experience with troubleshooting authentication issues, resolving authorization gaps, adapting to licensing limitations and documenting technical changes.

Rather than treating the cloud platforms as independent environments, this project demonstrated how centralized identities can support consistent access management across multiple systems while maintaining separate authorization controls appropriate to each platform.

The completed project incorporates six implementation phases, 49 supporting screenshots, eight supplementary diagrams, a 54-entry change log and a final documented access review.

This officially concludes the Backrooms.local Hybrid Cloud Identity and Access Management Lab.

---

<p align="center">
  <a href="https://github.com/whoami-tylerjackson01/Backup-Linux-File-Server/blob/main/README.md">← Previous Project: Backup Linux File Server</a>
  &nbsp; | &nbsp;
  <a href="https://github.com/whoami-tylerjackson01/whoami-tylerjackson01/blob/main/README.md">Return to Main Portfolio</a>
</p>
