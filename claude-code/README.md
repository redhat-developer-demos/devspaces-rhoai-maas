# Claude Code in OpenShift Dev Spaces

Claude Code `2.1.339` requires Anthropic Messages at `/v1/messages` with streaming and tool calls. Check the [cluster prerequisites](../README.md#before-you-start) first.

## 1. Configure MaaS as an administrator

Run the following from the repository root. Stay in `claude-code/` for the remaining administrator commands.

```bash
cd claude-code
oc whoami --show-server
oc get configmap -n openshift-devspaces --ignore-not-found ai-tool-registry approved-claude-code-configuration approved-claude-code-mcp
```

Save any existing ConfigMaps before editing. [ai-tool-registry.yaml](ai-tool-registry.yaml) preselects Claude Code and pins its injector by digest. **Merge with any existing registry** to avoid removing other agents.

Edit [approved-claude-code-configuration.yaml](approved-claude-code-configuration.yaml). Keep API keys out of both files.

- Set `ANTHROPIC_BASE_URL` to the gateway URL **without** a trailing `/v1`. Claude Code appends `/v1/messages`.
- Set `ANTHROPIC_MODEL` to the model ID. The other two settings disable nonessential traffic and experimental beta features.

The registry maps the developer's key to `ANTHROPIC_AUTH_TOKEN` for Bearer authentication. If your gateway requires `x-api-key`, change `envVarName` in the registry to `ANTHROPIC_API_KEY`.

Preview the changes. Exit code 1 means differences were found.

```bash
oc diff -f approved-claude-code-configuration.yaml -f ai-tool-registry.yaml
```

If the changes look right, apply them.

```bash
oc apply -f approved-claude-code-configuration.yaml
oc apply -f ai-tool-registry.yaml
```

## 2. Verify inference as a developer

1. In OpenShift AI, go to **Gen AI studio > API keys** and [create a personal MaaS API key](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html/govern_llm_access_with_models-as-a-service/use-models-as-a-service_maas-deploy#create-user-api-key_maas-user).
2. In Dev Spaces, save it for **Claude Code** under **User Preferences > AI Providers Keys**.
3. Under **Create Workspace > Choose an AI Provider**, select **Claude Code**. Confirm **Key configured** and open a trusted repository in a new workspace.
4. In the tooling container's terminal, run the following from the project directory.

```bash
claude --version
claude -p "In one sentence, what does this project do?"
```

Expect version `2.1.339`. Compare the answer with the project README and confirm that MaaS recorded a request for the intended model.

## 3. Add the OpenShift AI MCP Gateway (optional)

As an administrator, check the [gateway prerequisites](../README.md#connect-the-mcp-gateway). In [approved-claude-code-mcp.yaml](approved-claude-code-mcp.yaml), replace `https://mcp-gateway.apps.example.com/mcp` with your scoped `MCPVirtualServer` URL.

**Check the impact first.** This separate ConfigMap mounts `/etc/claude-code/managed-mcp.json`. Claude Code then ignores user and project MCP servers. To allow developers to add servers, consider `managedMcpServers` in `managed-settings.json` instead.

If automatic registration is unavailable, add `"oauth": { "clientId": "your-client-id", "callbackPort": 19876 }` under `rhoai-mcp` and register `http://localhost:19876/callback`. If the gateway rejects the `2026-07-28` probe, add `MCP_PROTOCOL_NEGOTIATION: "legacy"` to the model ConfigMap's `data` and reapply it.

**If the gateway requires a static token**, add `"headers": { "Authorization": "Bearer ${MCP_API_KEY}" }` inside `rhoai-mcp`. Have each developer [create a personal Secret](../README.md#static-token) and skip OAuth sign-in.

Preview the MCP changes. Leave the registry unchanged.

```bash
oc diff -f approved-claude-code-mcp.yaml
```

If the changes look right, apply them.

```bash
oc apply -f approved-claude-code-mcp.yaml
```

### Sign in with OAuth from a new workspace

Run `claude mcp login rhoai-mcp --no-browser` and open the printed link locally. If the browser cannot load `http://localhost:<port>/callback?code=...`, paste the complete URL from the address bar into the Claude Code terminal prompt.

### Verify either authentication method

Run `claude mcp list` in the workspace. Confirm that `rhoai-mcp` appears, then try an approved read-only tool.

## Clean up

To return to MaaS only, run `oc delete configmap -n openshift-devspaces approved-claude-code-mcp` if you created the configuration for this demo.

For [full cleanup](../README.md#clean-up), restore saved ConfigMaps. Only run this command if **all** listed resources belong exclusively to the demo.

```bash
oc delete configmap -n openshift-devspaces --ignore-not-found ai-tool-registry approved-claude-code-configuration approved-claude-code-mcp
```
