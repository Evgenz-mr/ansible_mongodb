# MongoDB Ansible Automation Lab

A focused historical Ansible lab for MongoDB provisioning and configuration.

## Portfolio value

This repository demonstrates:

- database provisioning through Ansible
- inventory-driven configuration
- service/package automation
- operational configuration expressed as code
- repeatable syntax validation in CI

The original `mongodb.yml` is intentionally retained for historical context. Database and OS versions change quickly, so this playbook must be reviewed before reuse against a current MongoDB release.

## Validate

```bash
ansible-playbook -i inventory mongodb.yml --syntax-check
ansible-playbook -i inventory mongodb.yml --check
```

## Production evolution

For a production implementation, split the playbook into reusable roles, define supported MongoDB versions, use replica-set aware rolling changes, store credentials outside Git, add backup/restore verification and test idempotency in disposable environments.
