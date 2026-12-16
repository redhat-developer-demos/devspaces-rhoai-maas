# Codex in OpenShift Dev Spaces

Codex `0.174.0` requires OpenAI Responses at `/v1/responses` with streaming and tool calls. Check the [cluster prerequisites](../README.md#before-you-start) first.

## 1. Configure MaaS as an administrator

Run the following from the repository root. Stay in `codex/` for the remaining administrator commands.

```bash
cd codex
oc whoami --show-server
oc get configmap -n openshift-devspaces --ignore-not-found ai-tool-registry approved-codex-configuration
```

Save any existing ConfigMaps before editing. [ai-tool-registry.yaml](ai-tool-registry.yaml) preselects Codex and pins its injector by digest. **Merge with any existing registry** to avoid removing other agents.

Edit [approved-codex-configuration.yaml](approved-codex-configuration.yaml). Keep API keys out of both files.

- Set `base_url` to the MaaS API base URL, including `/v1`. Codex appends `/responses`.
- Replace `approved-model-id` and set `model_context_window` to the model's token limit.
- Keep `env_key = "MAAS_API_KEY"`. Dev Spaces supplies the key at startup.

The ConfigMap mounts at `/etc/codex/config.toml`, leaving `$HOME/.codex` writable. If you inject several tools, check available space on the `injected-tools` volume.

Preview the changes. Exit code 1 means differences were found.

```bash
oc diff -f approved-codex-configuration.yaml -f ai-tool-registry.yaml
```

If the changes look right, apply them.

```bash
oc apply -f approved-codex-configuration.yaml
oc apply -f ai-tool-registry.yaml
```

## 2. Verify inference as a developer

1. In OpenShift AI, go to **Gen AI studio > API keys** and [create a personal MaaS API key](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#create-user-api-key_maas-user).
2. In Dev Spaces, save it for **Codex** under **User Preferences > AI Providers Keys**.
3. Under **Create Workspace > Choose an AI Provider**, select **Codex**. Confirm **Key configured** and open a trusted repository in a new workspace.
4. In the tooling container's terminal, run the following from the project directory.

```bash
codex --version
codex exec "In one sentence, what does this project do?"
```

Expect version `0.174.0`. Compare the answer with the project README and confirm that MaaS recorded a request for the intended model.

## 3. Add the OpenShift AI MCP Gateway (optional)

As an administrator, check the [gateway prerequisites](../README.md#connect-the-mcp-gateway). In [approved-codex-configuration-mcp.yaml](approved-codex-configuration-mcp.yaml), replace `https://mcp-gateway.apps.example.com/mcp` with your scoped `MCPVirtualServer` URL.

This file **replaces the model ConfigMap**. Copy your MaaS settings into it before applying. Tool definitions use context, so the example increases `model_context_window` to 32,768 tokens. Stay within the model's actual limit.

The sample sets the top-level `mcp_oauth_callback_port` to `19876` for port forwarding. If automatic registration is unavailable, configure `[mcp_servers.rhoai-mcp.oauth]` with the registered `client_id`, `callback_url` and matching `callback_port`.

**If the gateway requires a static token**, add `bearer_token_env_var = "MCP_API_KEY"` under `[mcp_servers.rhoai-mcp]`. You can omit the callback port. Have each developer [create a personal Secret](../README.md#static-token) and skip OAuth sign-in.

Preview the MCP changes. Leave the registry unchanged.

```bash
oc diff -f approved-codex-configuration-mcp.yaml
```

If the changes look right, apply them.

```bash
oc apply -f approved-codex-configuration-mcp.yaml
```

### Sign in with OAuth from a new workspace

The browser runs locally and Codex listens inside the workspace pod. On your **local machine**, replace the namespace and pod name and keep this command running during sign-in.

```bash
oc port-forward -n YOUR_NAMESPACE pod/YOUR_WORKSPACE_POD 19876:19876
```

In the **workspace terminal**, run `codex mcp login rhoai-mcp`. Open the printed link in your local browser. The redirect to `http://127.0.0.1:19876/callback` travels through the forward. Stop the forward after login.

If your platform provides a callback route, you can instead set the top-level `mcp_oauth_callback_url` to its registered HTTPS callback URL.

### Verify either authentication method

Run `codex mcp list` in the workspace. Confirm that `rhoai-mcp` appears, then try an approved read-only tool.

## Clean up

To return to MaaS only, run `oc apply -f approved-codex-configuration.yaml` if you created the configuration for this demo.

For [full cleanup](../README.md#clean-up), restore saved ConfigMaps. Only run this command if **all** listed resources belong exclusively to the demo.

```bash
oc delete configmap -n openshift-devspaces --ignore-not-found ai-tool-registry approved-codex-configuration
```
