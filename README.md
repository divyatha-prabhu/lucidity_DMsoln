# AWS Multi-Account Disk Monitoring Scalable Solution

This project orchestrates the automated deployment of the New Relic Infrastructure Agent across EC2 instances in multiple AWS accounts using **Ansible** and **AWS Systems Manager (SSM)**.

It demonstrates a secure, scalable architecture where a Master Node in a management account pushes configuration playbooks to target instances using S3. New Relic agents are installed via playbooks for disk monitoring, Ansible Vault has been used to protect sensitive New Relic ingest keys.

## Architecture

The following diagram illustrates the multi-account command flow and data reporting path.

```mermaid
graph TD
    %% Define Styles
    classDef master fill:#ff9900,stroke:#232f3e,stroke-width:2px,color:white;
    classDef target fill:#1a7f37,stroke:#232f3e,stroke-width:2px,color:white;
    classDef bucket fill:#e25241,stroke:#232f3e,stroke-width:2px,color:white;
    classDef ssm fill:#8c4fff,stroke:#232f3e,stroke-width:2px,color:white;
    classDef nr fill:#006c75,stroke:#232f3e,stroke-width:2px,color:white;

    subgraph External["External Service"]
        NR[("New Relic Cloud")]:::nr
    end

    subgraph AcctA["AWS Account A (Management)"]
        direction TB
        MasterA("Master Node<br/>(Ansible + Vault)"):::master
        
        subgraph TargetsA["Target Group A"]
            TA1("Target A1"):::target
            TA2("Target A2"):::target
        end
        
        S3A[("S3 Bucket A<br/>(Playbook Source)")]:::bucket
        SSM_A[("AWS SSM API")]:::ssm
    end

    subgraph AcctB["AWS Account B (Target)"]
        direction TB
        subgraph TargetsB["Target Group B"]
            TB1("Target B1"):::target
            TB2("Target B2"):::target
        end
        
        S3B[("S3 Bucket B<br/>(Playbook Source)")]:::bucket
        SSM_B[("AWS SSM API")]:::ssm
    end

    %% Flows
    MasterA -- "1. Upload Playbook" --> S3A
    MasterA -- "1. Upload Playbook" --> S3B
    MasterA -- "2. Trigger Run Command" --> SSM_A
    MasterA -- "2. Assume Role & Trigger" --> SSM_B

    SSM_A -.-> TA1 & TA2
    SSM_B -.-> TB1 & TB2

    TA1 & TA2 -- "3. Download Playbook" --> S3A
    TB1 & TB2 -- "3. Download Playbook" --> S3B

    TA1 & TA2 & TB1 & TB2 -.-> |"4. Disk Metrics"| NR
