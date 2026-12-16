# OpenCode in OpenShift Dev Spaces

OpenCode `2.5.1` requires OpenAI-compatible Chat Completions at `/v1/chat/completions` with streaming and tool calls. Check the [cluster prerequisites](../README.md#before-you-start) first.

## 1. Configure MaaS as an administrator

Run the following from the repository root. Stay in `opencode/` for the remaining administrator commands.

```bash
cd opencode
oc whoami --show-server
oc get configmap -n openshift-devspaces --ignore-not-found ai-tool-registry approved-opencode-configuration
```

Save any existing ConfigMaps before editing. [ai-tool-registry.yaml](ai-tool-registry.yaml) preselects OpenCode and pins its injector by digest. **Merge with any existing registry** to avoid removing other agents.

Edit [approved-opencode-configuration.yaml](approved-opencode-configuration.yaml). Keep API keys out of both files.

- Set `baseURL` to the MaaS API base URL, including `/v1`.
- Replace **both** occurrences of `approved-model-id`. Keep the `maas/` prefix in `model`.
- Match `limit.context` and `limit.output` to the model. The sample uses 16,384 and 4,096 tokens.

Dev Spaces supplies the JSON through `OPENCODE_CONFIG_CONTENT` and the developer's key through `MAAS_API_KEY`.

Preview the changes. Exit code 1 means differences were found.

```bash
oc diff -f approved-opencode-configuration.yaml -f ai-tool-registry.yaml
```

If the changes look right, apply them.

```bash
oc apply -f approved-opencode-configuration.yaml
oc apply -f ai-tool-registry.yaml
```

## 2. Verify inference as a developer

1. In OpenShift AI, go to **Gen AI studio > API keys** and [create a personal MaaS API key](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#create-user-api-key_maas-user).
2. In Dev Spaces, save it for **OpenCode** under **User Preferences > AI Providers Keys**.
3. Under **Create Workspace > Choose an AI Provider**, select **OpenCode**. Confirm **Key configured** and open a trusted repository in a new workspace.
4. In the tooling container's terminal, run the following from the project directory.

```bash
opencode --version
opencode run "In one sentence, what does this project do?"
```

Expect version `2.5.1`. Compare the answer with the project README and confirm that MaaS recorded a request for the intended model.

## 3. Add the OpenShift AI MCP Gateway (optional)

As an administrator, check the [gateway prerequisites](../README.md#connect-the-mcp-gateway). In [approved-opencode-configuration-mcp.yaml](approved-opencode-configuration-mcp.yaml), replace `https://mcp-gateway.apps.example.com/mcp` with your scoped `MCPVirtualServer` URL.

This file **replaces the model ConfigMap**. Copy your MaaS settings into it before applying. Tool definitions use context, so the example increases `limit.context` to 32,768 tokens. Stay within the model's actual limit.

If dynamic client registration is disabled, add an `oauth` object under `rhoai-mcp` with `client_id`, `callback_port` and `redirect_uri`. For example, port `19876` must match `http://127.0.0.1:19876/callback`. If the gateway rejects the `2026-07-28` probe, add `"protocol": "legacy"` to `rhoai-mcp`.

**If the gateway requires a static token**, add `"oauth": false` and `"headers": { "Authorization": "Bearer {env:MCP_API_KEY}" }` inside `rhoai-mcp`. Have each developer [create a personal Secret](../README.md#static-token) and skip OAuth sign-in.

Preview the MCP changes. Leave the registry unchanged.

```bash
oc diff -f approved-opencode-configuration-mcp.yaml
```

If the changes look right, apply them.

```bash
oc apply -f approved-opencode-configuration-mcp.yaml
```

### Sign in with OAuth from a new workspace

Run `opencode mcp auth rhoai-mcp` and open the sign-in link locally. If the browser cannot load `http://127.0.0.1:<port>/callback?code=...`, copy the complete URL from the address bar into the OpenCode terminal prompt. The browser and workspace run on different machines.

### Verify either authentication method

Run `opencode mcp list` in the workspace. Confirm that `rhoai-mcp` appears, then try an approved read-only tool.

## Clean up

To return to MaaS only, run `oc apply -f approved-opencode-configuration.yaml` if you created the configuration for this demo.

For [full cleanup](../README.md#clean-up), restore saved ConfigMaps. Only run this command if **all** listed resources belong exclusively to the demo.

```bash
oc delete configmap -n openshift-devspaces --ignore-not-found ai-tool-registry approved-opencode-configuration
```
