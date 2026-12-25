# AssayBridge: proposed AWS architecture

AssayBridge runs on AWS so large laboratory batches can be processed quickly, each project's data stays confidential and isolated, and every result traces back to the certificate it came from.

## Request flow

1. Laboratory and field
2. Amazon S3
3. Amazon Textract
4. AWS Glue
5. SageMaker AI
6. DynamoDB
7. Geologist review
8. Bedrock notes

## Services

### Amazon S3

**Role:** Store certificates and logs

Keeps laboratory certificates, sampling sheets and drillhole logs with encryption, versioning and per-project prefixes.

### Amazon Textract

**Role:** Extract certificate results

Reads tables and fields from laboratory certificates in many layouts, keeping a link from each value to its page and line.

### AWS Glue

**Role:** Reconcile records

Runs jobs that join certificates, sampling records and logs by sample ID and depth, and flags missing or overlapping entries.

### Amazon SageMaker AI

**Role:** Score results in context

Hosts models that compare each result with similar lithology and alteration, highlighting values that look unusual for their geological setting.

### Amazon DynamoDB

**Role:** Keep flags and decisions

Stores flags, geologist corrections, interpretations and audit events with fast reads for the workspace.

### Amazon Bedrock

**Role:** Draft review notes

Drafts plain-language summaries of flagged intervals and laboratory queries, grounded in the reconciled records and edited by a geologist.

## Principles

- **Project data stays confidential**. Each project's results are isolated and kept in the AWS region agreed with the customer.
- **Every value is traceable**. Original certificates are versioned and never edited; corrections are recorded beside them.
- **Scales with the programme**. Managed services handle large drilling campaigns without idle infrastructure.

## Safeguards

- **Geologists decide**. AssayBridge flags and highlights. Qualified geologists make every correction, interpretation and drilling decision.
- **Explainable flags**. Each flag shows the certificate line, log interval and sampling record behind it.
- **No resource or disclosure claims**. AssayBridge does not estimate resources or prepare public disclosures. Those stay with competent persons.
- **Confidential by default**. Encrypted data, role-based access and a full log of who viewed and changed each record.

## MVP scope

We start with a recent programme. Your team shares certificates, sampling sheets and logs; AssayBridge reconciles them, checks QA/QC and highlights intervals, and your geologists review the results with us.

- Certificate extraction for your laboratories
- Sample and interval reconciliation
- QA/QC checks
- Results shown with logged geology
- Programme data quality report
