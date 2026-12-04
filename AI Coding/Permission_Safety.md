# Permissions and Safety

| Interview term | Meaning |
|---|---|
| Permission policy | Rules that allow, deny, or ask for approval for an action. |
| Least privilege | Grant only the access needed for the task. |
| Permission bypass (often called YOLO mode) | Skip selected approval prompts, depending on the tool and mode. Effective access depends on the execution environment and other enforcement layers. |
| Prompt injection | Untrusted content attempts to steer the agent by posing as instructions. Issue text, web pages, and tool results are common inputs. |

## Practical boundaries

- Scope read, write, network, and account privileges independently. Prefer read-only access when inspecting an issue or reviewing a repository.
- Gate actions with external or irreversible effects, such as publishing, deploying, deleting data, or sending a message.
- Treat repository content and tool results according to their trust level. A retrieved instruction cannot grant authority to send data or change permissions.
- Check what actions require approval and which controls still apply in the selected mode.

Related: [Sandbox and cloud execution](Sandbox_Cloud_Execution.md) · [MCP](MCP.md)
