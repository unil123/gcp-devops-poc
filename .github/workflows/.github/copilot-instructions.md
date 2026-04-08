# 🚀 Copilot Instructions – Terraform GCS Buckets (Multi-Env CI/CD)

## 🎯 Goal
Generate Terraform code and GitHub Actions workflows that follow this architecture:

- Multi-environment: test → stage → production
- Module-based Terraform design
- JSON-driven configuration via GitHub Secrets
- GCP authentication via Workload Identity Federation (WIF)
- CI pipeline for validation (fmt, tflint, validate, plan)

---

## 📁 Folder Structure

terraform/
  modules/
    gcs-buckets/
      main.tf
      variables.tf
      outputs.tf
      versions.tf

  gcs-buckets/
    env/
      test/
      stage/
      production/

.github/workflows/
  gcs-buckets-ci-validation.yml

---

## 🧩 Terraform Module Rules

- All reusable logic MUST go inside `modules/gcs-buckets`
- Module must accept:

```hcl
variable "buckets" {
  type = list(object({
    name        = string
    location    = string
    versioning  = optional(bool)
  }))
}
