# Upgrading `terraform-cloudflare-workers`

This module requires Terraform or OpenTofu `>= 1.8` and `cloudflare/cloudflare >= 5.28.0, < 6.0.0`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep the route, domain, namespace and entry keys stable to preserve resource addresses.

No release has required a migration so far. The upgrade and adoption steps have not been tested in a live Cloudflare account.

## Taking over existing resources

The Worker API is incompatible with the state of an existing `cloudflare_workers_script` wrapper.
Review [upload and rollout ownership](ARCHITECTURE.md#upload-and-rollout) before adopting an existing Worker.
Use `create_worker = false` to attach resources to an existing Worker by name.
Importing metadata does not import versions, domains, routes, or schedules.

### Adopt the Worker and its versions

To manage an existing Worker's metadata here, keep `create_worker = true` and match its configuration before importing.

```hcl
import {
  to = module.worker.cloudflare_worker.this[0]
  id = "ACCOUNT_ID/WORKER_ID"
}
```

Match all upload settings before adopting a version. Review the plan before changing traffic.
Use the [provider's version import](https://github.com/cloudflare/terraform-provider-cloudflare/blob/v5.28.0/docs/resources/worker_version.md)
format and check the import IDs against your installed provider. Under `module.worker`, import only the
resources this call will manage.

| Resource address                                 | Import ID with Cloudflare 5.28.0       |
| ------------------------------------------------ | -------------------------------------- |
| `cloudflare_worker_version.this[0]`              | `ACCOUNT_ID/WORKER_ID/VERSION_ID`      |
| `cloudflare_workers_deployment.this[0]`          | `ACCOUNT_ID/SCRIPT_NAME/DEPLOYMENT_ID` |
| `cloudflare_workers_route.this["<key>"]`         | `ZONE_ID/ROUTE_ID`                     |
| `cloudflare_workers_custom_domain.this["<key>"]` | `ACCOUNT_ID/DOMAIN_ID`                 |
| `cloudflare_workers_cron_trigger.this[0]`        | `ACCOUNT_ID/SCRIPT_NAME`               |

For a separate `module.kv` call, import `cloudflare_workers_kv_namespace.this["<key>"]` with
`ACCOUNT_ID/NAMESPACE_ID` before importing its `cloudflare_workers_kv.this["<key>"]` entries
with `ACCOUNT_ID/NAMESPACE_ID/KEY_NAME`. Check the namespace mode and jurisdiction.
Replacement can lose data. Never import one object into multiple active owners.

### Move resources already in state

For equivalent resources in the same state, put a `moved` block in the calling root.

```hcl
moved {
  from = cloudflare_workers_route.api
  to   = module.worker.cloudflare_workers_route.this["api"]
}
```

Do not move a legacy script directly to a different resource type. Stage metadata,
version, and deployment adoption using the installed provider's supported imports.
Before removing configuration, review references, cron triggers, Durable Object
state, KV data, and DNS consumers. Disabling creation plans destruction. Transfer ownership
first. Avoid force deletion while other Workers reference a service.

Stop if the plan unexpectedly replaces a version, redirects traffic or deletes a namespace.
