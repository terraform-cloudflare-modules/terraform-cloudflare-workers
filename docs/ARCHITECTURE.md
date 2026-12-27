# `terraform-cloudflare-workers` Architecture

One call manages one Worker in one account. Its name ties together metadata, code, traffic allocation
and schedules. Routes and custom domains have their own map keys. A separate [KV call](../modules/kv/README.md)
manages namespaces and entries by stable keys so several Workers can share them.

## Coverage

This section describes what the module owns, and the generated [root](SCHEMA.md) and
[KV](../modules/kv/docs/SCHEMA.md) reports list the provider fields.

### Managed resources

| Resource                           | Where | Purpose                                                                        |
| ---------------------------------- | ----- | ------------------------------------------------------------------------------ |
| `cloudflare_worker`                | Root  | Manage Worker identity, metadata, observability and preview access.            |
| `cloudflare_worker_version`        | Root  | Upload code and assets with bindings, runtime settings and migration metadata. |
| `cloudflare_workers_deployment`    | Root  | Divide traffic between uploaded or existing versions.                          |
| `cloudflare_workers_route`         | Root  | Attach a zone pattern to the Worker or exclude it from routing.                |
| `cloudflare_workers_custom_domain` | Root  | Connect a hostname in an existing zone to the Worker.                          |
| `cloudflare_workers_cron_trigger`  | Root  | Manage the complete list of scheduled triggers.                                |
| `cloudflare_workers_kv_namespace`  | KV    | Create a shared namespace with its own storage mode.                           |
| `cloudflare_workers_kv`            | KV    | Manage individual configuration entries in a new or existing namespace.        |

### Left out

- The legacy `cloudflare_workers_script` combines responsibilities that the [recommended model][legacy] separates.
  Legacy service-worker syntax and dispatch-script uploads need a separate adoption path.
- The Worker already controls its subdomain settings. Adding `cloudflare_workers_script_subdomain` would duplicate ownership.
  Registration of the account's workers.dev subdomain is shared across Workers.
- A Workers for Platforms dispatch namespace needs its own tenant and script lifecycle.
  Dispatch bindings can use an existing namespace without creating `cloudflare_workers_for_platforms_dispatch_namespace`.
- Workflow bindings refer to existing workflows. Provisioning `cloudflare_workflow` and operating runs require independent ownership.
- Durable Object bindings, retries, exports and migration metadata travel with a version.
  The provider has no standalone namespace resource for Durable Objects. Application owners manage runtime data and transfers between applications.
- Container class attachments describe how code uses a container. The provider has no container application resource.
  Build images and push them to a registry outside Terraform.
- R2 buckets, D1 databases, Queues and their consumers, and Hyperdrive connections can serve several Workers.
  Bindings reference resources owned by those products.
- AI, Vectorize, Analytics Engine, Pipelines, Images, Browser and Secrets Store have their own lifecycles.
  Use existing resources where the provider supports a binding.
- Pages has a separate deployment model for projects and domains.
- DNS zones and records belong to the DNS module. Worker routes need existing DNS and proxy settings.
- Gateway, Access, Tunnel, VPC connectivity and Zero Trust policies need separate configuration.
  A binding supplies an identifier and cannot establish connectivity or enforce policy.
- Supply built artifacts. Package installation, bundling, code builds and Wrangler commands belong to the build process.
- Applications own event consumption and bulk KV synchronization. Terraform tracks only explicitly declared entries.

## Upload and rollout

Worker metadata, uploads and traffic can have different owners. A deployment pipeline can coexist with
Terraform if only one owner writes each setting. A version is immutable, so the module creates the replacement
before removing the previous version resource. Routes, domains and schedules wait for the configured upload and deployment.

Give each route, custom domain and complete cron schedule list one owner.
Account-scoped resources share the Worker's account. Routes take the Worker name unless the caller requests
a bypass, which leaves the script unset. The module returns the complete provider objects.

## References

- [Worker resource](https://github.com/cloudflare/terraform-provider-cloudflare/blob/v5.28.0/docs/resources/worker.md)
- [Version resource](https://github.com/cloudflare/terraform-provider-cloudflare/blob/v5.28.0/docs/resources/worker_version.md)
- [Deployment resource](https://github.com/cloudflare/terraform-provider-cloudflare/blob/v5.28.0/docs/resources/workers_deployment.md)
- [Version schema and replacement behavior](https://github.com/cloudflare/terraform-provider-cloudflare/blob/v5.28.0/internal/services/worker_version/schema.go)

<!-- Third-party -->

[legacy]: https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/resources/workers_script
