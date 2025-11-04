# Infrastructure (Terraform) — placeholder

This folder will contain Terraform modules and environment configs for:
- VPC, subnets, networking
- Managed PostgreSQL
- Object storage (S3)
- Managed Kafka / event streaming
- Kubernetes cluster or managed container service
- CDN and WAF

Recommendations:
- Start with a small managed stack (AWS/GCP/Azure) to reduce ops burden.
- Use remote state (e.g., S3 + DynamoDB locking).
- Keep environment-specific variables out of source; reference secrets from Vault/KMS.