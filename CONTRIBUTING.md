# Contributing to the Pet Clinic Desert Map

Thank you for helping us map clinic deserts and support pet donors! 

## 🍴 Code Contributions & Workflow

Because our project is public, outside developers cannot push code directly to this repository. To contribute code or fixes:

1. **Fork the Repository:** Create a copy of this repository on your personal GitHub account.
2. **Submit a Pull Request (PR):** Open a PR from your fork back to our main repository.
3. **Approve Workflow Runs:** If this is your first time contributing to this project, a maintainer must manually approve the GitHub Actions workflow before it runs.
4. **Complete the PR Checklist:** Your PR description **must** contain our completed checklist. An automated Bash script checks the text of your PR; if any mandatory developer items are unchecked, the build will fail and the PR cannot be merged.

## 📋 The Pull Request Checklist

When you open a PR, paste the following Markdown block into your description and check the items that apply to you by replacing `[ ]` with `[x]`. 

### Developer Verification (Required for Contributors)
- [ ] I have verified that all code changes run locally without errors.
- [ ] I have updated local mock/test data if my changes require new database fields.
- [ ] My code adheres to the project's formatting guidelines.

### Environment & Integration (Maintainers Only)
*The following steps require access to secure infrastructure and will be handled by the project maintainers during review:*
- [ ] Deploy to staging environment completed.
- [ ] Neon database migration executed and verified.
- [ ] Secrets and environment variables validated.