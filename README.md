# AI coding agents in OpenShift Dev Spaces

Connect a terminal agent to Red Hat OpenShift AI Models-as-a-Service (MaaS). Administrators configure the agent and default model. Developers supply their own keys in Dev Spaces. No project devfile changes are needed.

## Choose an agent

Check which API your gateway and model support, including streaming and tool calls. A gateway that only supports Chat Completions needs an adapter for Codex or Claude Code.

| Setup guide | Injector version | Required inference endpoint |
| --- | --- | --- |
| [OpenCode](opencode/README.md) | 2.5.1 | OpenAI Chat Completions `/v1/chat/completions` |
| [Codex](codex/README.md) | 0.174.0 | OpenAI Responses `/v1/responses` |
| [Claude Code](claude-code/README.md) | 2.1.339 | Anthropic Messages `/v1/messages` |

## Before you start

- Use a test cluster with OpenShift Dev Spaces 3.32 and the [AI tool registry](https://docs.redhat.com/en/documentation/red_hat_openshift_dev_spaces/3.32/extend-proc_configuring_ai_providers) (Technology Preview). Administrators need `oc` and permission to manage ConfigMaps in `openshift-devspaces`.
- Get the API base URL, model ID and token limits from your OpenShift AI 3.5 or 3.6 administrator. Developers need a MaaS subscription. Workspaces must be able to reach the endpoint and trust its TLS certificate.
- Use Linux AMD64 or ARM64 workers and a glibc-based tooling image such as UBI with a writable home directory. If the cluster cannot pull from Quay, [mirror the injector](#mirror-an-injector) first.

**All three examples share one registry.** Applying a second `ai-tool-registry.yaml` replaces the entire `registry.json`. For an existing registry, save the original and merge the new `providers` and `tools` entries into a copy. Keep only the agents you want preselected in `defaultAiProviders`. Use the merged file in the guide.

Workspace settings can affect other projects. Enforce model access in MaaS and review network policies and agent permissions separately. Keep credentials out of ConfigMaps and Git.

Follow one guide above and verify inference before adding tools. Run each `oc diff` separately and review its output before applying. Exit code 0 means no changes, 1 means differences, and higher values indicate errors.

## Connect the MCP Gateway

Skip this section if you only need model inference. The MCP Catalog and Gateway are in preview in OpenShift AI 3.5 and generally available in 3.6 with Red Hat Connectivity Link 1.5.

`maas-default-gateway` handles inference. The separate Model Context Protocol (MCP) Gateway fronts catalog servers from **AI hub > MCP servers**. It requires its own credentials and does not accept a MaaS API key.

1. Ask for the Streamable HTTP URL of an `MCPVirtualServer` scoped to one or two read-only servers. Confirm workspace egress and TLS CA trust for the gateway and sign-in service.
2. Follow the optional MCP section in your agent guide. Use OAuth unless the gateway requires a [static token](#static-token). If automatic client registration is disabled, ask for a public PKCE client and its registered redirect URI.
3. In a new workspace, check that `rhoai-mcp` appears and try a known read-only tool. Verify the result and check that only the expected tools are available.

## Static token

Only use this option if the MCP Gateway accepts a separate Bearer token. The administrator configures the agent to read `MCP_API_KEY` as shown in its guide. Each developer creates the following Secret in their own workspace namespace.

Replace both placeholders in a private file outside the repository. Run `oc apply -f mcp-gateway-token.yaml` from that file's directory, then remove the local copy. The Secret exposes the token to workspaces in that namespace on startup. Use only trusted workspaces.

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

Restore any ConfigMaps you changed from their saved manifests. Delete only resources you created for the demo. Each guide lists the relevant names. Remove the demo key from Dev Spaces and revoke it in OpenShift AI. If you used a static MCP token, revoke it and delete the `mcp-gateway-token` Secret in your workspace namespace.

## Mirror an injector

If Quay is unavailable to the cluster, run this on a machine with access to both registries and `skopeo`. Copy `injectorImage` and `tag` from the chosen agent's registry file. Set `DESTINATION` to the mirror repository without a tag.

```bash
(
  set -eu
  : "${SOURCE:?Set SOURCE to the full injectorImage value}"
  : "${VERSION:?Set VERSION to the tool tag}"
  : "${DESTINATION:?Set DESTINATION to the mirror repository}"
  digest=${SOURCE##*@}
  image="$DESTINATION:$VERSION"
  skopeo copy --all --preserve-digests "docker://${SOURCE%:*@*}@$digest" "docker://$image"
  index=$(mktemp)
  trap 'rm -f "$index"' EXIT
  skopeo inspect --raw "docker://$image" > "$index"
  test "$(skopeo manifest-digest "$index")" = "$digest"
  printf '%s@%s\n' "$image" "$digest"
)
```

Use the printed reference as `injectorImage` and confirm the cluster can pull it.
