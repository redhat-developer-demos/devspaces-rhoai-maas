# OpenCode in OpenShift Dev Spaces with OpenShift AI Models-as-a-Service

Use these ConfigMaps to offer OpenCode 2.5.1 in the Dev Spaces dashboard, set a default model through Red Hat OpenShift AI Models-as-a-Service (MaaS), and optionally connect workspaces to the OpenShift AI MCP Gateway. Developers supply their own credentials. Project devfiles stay unchanged.

## Prerequisites

- A Red Hat OpenShift Dev Spaces 3.32 test cluster with the [AI tool registry](https://docs.redhat.com/en/documentation/red_hat_openshift_dev_spaces/3.32/extend-proc_configuring_ai_providers) (Technology Preview), the OpenShift CLI (`oc`), and permission to manage ConfigMaps in `openshift-devspaces`.
- OpenShift AI 3.5 or 3.6 with a MaaS subscription for the developer. You need the API base URL, model ID, and token limits. The gateway must be reachable from workspaces and support OpenAI-compatible Chat Completions, streaming, and tool calls.
- Linux AMD64 or ARM64 workers and a glibc-based tooling image such as UBI. If the cluster cannot pull from Quay, [mirror the injector](#optional-mirror) first.
- Optional, for governed enterprise tools: the OpenShift AI MCP Gateway (MCP Catalog and MCP Gateway are preview in OpenShift AI 3.5, and GA in OpenShift AI 3.6 with Red Hat Connectivity Link 1.5), reachable from workspaces with a trusted TLS CA.

## Configure Dev Spaces

Run the commands from the repository root. Confirm the target cluster and check for existing configuration.

```bash
oc whoami --show-server
oc get configmap -n openshift-devspaces --ignore-not-found \
  ai-tool-registry approved-opencode-configuration
```

If either ConfigMap already exists, save its original manifest before making changes. Applying the sample registry unchanged replaces the existing registry JSON.

1. In [ai-tool-registry.yaml](ai-tool-registry.yaml), review the OpenCode provider and tool entries. Merge them into your existing registry if you have one. The example preselects OpenCode through `defaultAiProviders` and pins the [OpenCode 2.5.1 injector](https://github.com/che-incubator/tools-injector/blob/main/dockerfiles/opencode/README.md) by digest.
2. In [approved-opencode-configuration.yaml](approved-opencode-configuration.yaml), replace `https://maas.apps.example.com/v1` with your API base URL. Replace both occurrences of `approved-model-id` and adjust the context and output limits. Keep `MAAS_API_KEY` as the variable name. Never put an API key in either file.
3. Review the changes. An exit code of 1 from `oc diff` means it found differences. Resolve any errors before continuing.

```bash
oc diff -f approved-opencode-configuration.yaml -f ai-tool-registry.yaml
```

Apply the model settings first, then register the agent.

```bash
oc apply -f approved-opencode-configuration.yaml
oc apply -f ai-tool-registry.yaml
oc get configmap -n openshift-devspaces ai-tool-registry approved-opencode-configuration
```

The example sets a default model. Configure model access in MaaS and review workspace network policies and agent approval settings separately.

## Verify a new workspace

1. In OpenShift AI, open **Gen AI studio > API keys** and [create a personal MaaS API key](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#create-user-api-key_maas-user).
2. In Dev Spaces, open **User Preferences > AI Providers Keys**, add a key for **OpenCode**, and save it.
3. Open **Create Workspace > Choose an AI Provider**. Select **OpenCode**, confirm **Key configured**, and open a trusted repository in a new workspace.
4. Run the following commands in the tooling container’s terminal.

```bash
opencode --version
opencode run "In one sentence, what does this project do?"
```

Expect version `2.5.1`. Compare the answer with the project README and confirm that MaaS recorded a request for the intended model.

## Optional: Add the OpenShift AI MCP Gateway

In OpenShift AI 3.5 and 3.6, `maas-default-gateway` routes model inference only. Model Context Protocol (MCP) servers deployed from **AI hub > MCP servers** are fronted by a separate **MCP Gateway** powered by Red Hat Connectivity Link (Kuadrant). Because the MCP Gateway enforces its own `AuthPolicy` (typically OAuth 2.0/2.1 JWTs issued by an OIDC identity provider such as Red Hat build of Keycloak), it does not accept a developer’s MaaS API key (`MAAS_API_KEY`).

After the MaaS-only baseline works, use [approved-opencode-configuration-mcp.yaml](approved-opencode-configuration-mcp.yaml) to add a remote OpenCode v2 `mcp.servers` entry over Streamable HTTP (OAuth enabled by default) without editing project devfiles. It shares the same `approved-opencode-configuration` ConfigMap name in `openshift-devspaces` so `oc apply` updates the ConfigMap in place, while [ai-tool-registry.yaml](ai-tool-registry.yaml) stays unchanged.

Before applying the updated ConfigMap, edit [approved-opencode-configuration-mcp.yaml](approved-opencode-configuration-mcp.yaml) and check these details:

1. **MaaS settings and context window:** Replace `https://maas.apps.example.com/v1`, both occurrences of `approved-model-id`, and the token limits. The MCP variant bumps `limit.context` to `32768` because MCP tool schemas consume prompt context—adjust it to match your model.
2. **Scope the toolset with `MCPVirtualServer`:** Replace `https://mcp-gateway.apps.example.com/mcp` with a scoped `MCPVirtualServer` endpoint (starting with one or two read-only catalog servers such as `openshift-mcp-server`) rather than exposing every MCP server on the cluster.
3. **Pre-registered OAuth clients (if DCR is disabled):** If your OIDC identity provider disables Dynamic Client Registration (DCR), add an `oauth` object under `rhoai-mcp` with `client_id`, `callback_port`, and `redirect_uri` (for example, `http://127.0.0.1:19876/callback`). No per-user client secret is required for a public PKCE client.
4. **Protocol fallback:** OpenCode 2.5.1 probes for the `2026-07-28` MCP protocol revision by default (`"protocol": "auto"`). If the gateway rejects the probe, add `"protocol": "legacy"` to the `rhoai-mcp` server entry.
5. **Network egress and TLS trust:** Confirm that workspace pods can reach the MCP Gateway route under your workspace network policies and trust its TLS CA.

Review the diff and apply the ConfigMap in place:

```bash
oc diff -f approved-opencode-configuration-mcp.yaml
oc apply -f approved-opencode-configuration-mcp.yaml
```

### Verify MCP Gateway authentication as a developer

With OAuth enabled on the MCP Gateway, developers need no extra Kubernetes Secret. In a new workspace terminal, run:

```bash
opencode mcp auth rhoai-mcp
opencode mcp list
```

After completing sign-in in your browser, the loopback redirect (`http://127.0.0.1:<port>/callback?code=...`) will not load because OpenCode runs inside the remote Dev Spaces pod. OpenCode 2.5.1 supports this remote-container flow: copy the full callback URL from your browser address bar and paste it into the OpenCode terminal prompt. OpenCode completes PKCE sign-in and refreshes tokens automatically.

### Static Bearer token alternative

Dev Spaces’ **AI Providers Keys** page maps a single environment variable (`MAAS_API_KEY`) per tool entry. If your MCP Gateway or MCP server requires a static Bearer token instead of OAuth, set `"oauth": false` and reference a separate environment variable in `approved-opencode-configuration-mcp.yaml`:

```json
"mcp": {
  "servers": {
    "rhoai-mcp": {
      "type": "remote",
      "url": "https://mcp-gateway.apps.example.com/mcp",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:MCP_API_KEY}"
      }
    }
  }
}
```

Each developer then creates an auto-mounted Secret in their personal `<user>-devspaces` namespace so project devfiles stay unchanged:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mcp-gateway-token
  namespace: <user>-devspaces
  labels:
    controller.devfile.io/mount-to-devworkspace: "true"
    controller.devfile.io/watch-secret: "true"
  annotations:
    controller.devfile.io/mount-as: env
    controller.devfile.io/mount-on-start: "true"
type: Opaque
stringData:
  MCP_API_KEY: "<token>"
```

## Clean up

Restore the original manifests for any ConfigMaps you changed. Only if you created **both** ConfigMaps exclusively for this demo, remove them with the following command.

```bash
oc delete configmap -n openshift-devspaces ai-tool-registry approved-opencode-configuration
```

Remove the demo key from Dev Spaces and revoke it in OpenShift AI if you created it for this test. If you created a personal `mcp-gateway-token` Secret for the static Bearer token alternative, delete it from your `<user>-devspaces` namespace as well.

## Optional mirror

Skip this step if your cluster can pull from Quay. Otherwise, set `DESTINATION` to your mirror repository, such as `registry.example.com/devspaces/opencode`. Copy all architectures and verify that the registry preserves the index digest.

```bash
SOURCE="quay.io/che-incubator/tools-injector/opencode@sha256:e4858f1e1abdf078fa3361d8b1a2f35b3fa815c0f6221ebcb7e39d5e79416e2a"
: "${DESTINATION:?Set the destination image repository}"
skopeo copy --all --preserve-digests "docker://$SOURCE" "docker://$DESTINATION:2.5.1"
index=$(mktemp)
skopeo inspect --raw "docker://$DESTINATION:2.5.1" > "$index"
test "$(skopeo manifest-digest "$index")" = "${SOURCE##*@}" || exit 1
rm -f "$index"
printf '%s:2.5.1@%s\n' "$DESTINATION" "${SOURCE##*@}"
```

Use the printed reference for `injectorImage` in the registry. Confirm that your cluster can pull it.
