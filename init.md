What FDEs run into on deployments
Customers rarely let you use your own cloud. Common constraints:

Their cloud account or VPC: no public internet access in or out, and a proxy for outbound traffic.
Approved model providers only: "we can use Bedrock but not the Anthropic API," or Azure OpenAI only, or a model hosted on their own servers.
Their identity provider: Okta or Azure AD, not your login system.
Air-gapped environments: government, defense and healthcare customers may have no internet at all. You arrive with container images and model weights on a drive.
Unreachable logs: when something breaks you can't SSH in. They have to send you diagnostics.
The project shows you've already dealt with all of this.

Pick the app first
FastFlightsMCP isn't a good candidate. It needs SearchApi over the internet, so an air-gapped install can't work. The app should be an internal tool that uses an LLM on the customer's own data. Two options:

A document Q&A or intake agent over internal files. This pairs well with idea #1: the real organization becomes your first deployment target.
A small agent with an MCP server connected to the customer's Postgres database.
Keep the app simple. The deployment work is what you're showing off.

Architecture

            ┌────────── one Helm chart, values file per target ──────────┐
            │  app (FastAPI)  │  vector DB (pgvector)  │  OTel collector  │
            └───────────┬──────────────────────────────────────────────────┘
       model provider set in config:  Anthropic API | Bedrock | Vertex | local vLLM/Ollama
       authentication set in config:  OIDC (Keycloak stands in for a customer's Okta/Azure AD)
       secrets set in config:         AWS SM | GCP SM | sealed secrets (offline)
Three deployment targets:

Managed cloud: GKE (you already know it) or EKS, set up with Terraform.
Private customer network: no public endpoints, private network access only, internal load balancer.
Air-gapped: k3s on a virtual machine with all outbound traffic blocked. Container images load from a bundled tarball or a private Harbor registry, and model weights are bundled with a local model. Run it on your laptop, so it costs nothing.
Two features that make the project stand out:

A preflight command that checks DNS, outbound access, storage, certificates and GPU before installing, and tells the customer exactly what's wrong. FDEs build these because every failed install is an awkward customer call.
A support-bundle command that collects logs, configuration and versions with secrets removed, so the customer can send it back to you. Few student projects think about this.
What to measure (for the bullets)
Time from nothing to a working install for each target, for example "under 15 minutes, one command."
Proof that the air-gapped install makes zero outbound connections, verified with egress logging or a network policy that denies all outbound traffic.
How many configuration mistakes preflight catches. Break things deliberately and count.
Answer quality and latency for the hosted model vs. the local model. This connects to the eval-harness idea.
Bullet shape: "Built a one-command deployment kit (Terraform + Helm) that installs an LLM document agent into GKE, private-VPC and fully air-gapped environments in <15 min, with configurable model provider (Anthropic/Bedrock/local vLLM), OIDC auth and redacted support bundles."

Phases
Week 1: the simple app plus the Helm chart, running locally on k3d with a local model through Ollama.
Week 2: air-gapped mode (bundled images and model, outbound traffic blocked) plus the preflight command.
Week 3: a GKE deployment with Terraform, switching between providers (Anthropic API or Vertex), and Keycloak login.
Week 4: OpenTelemetry dashboards, the support-bundle command, and a README written as a customer installation guide.