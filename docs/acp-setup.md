# ACP Setup

Mistral Vibe can be used in text editors and IDEs that support [Agent Client Protocol](https://agentclientprotocol.com/overview/clients). Mistral Vibe includes the `vibe-acp` tool.
Once you have set up `vibe` with the API keys, you are ready to use `vibe-acp` in your editor. Below are the setup instructions for some editors that support ACP.

## Zed

For usage in Zed, we recommend using the [Mistral Vibe Zed ACP agent](https://zed.dev/acp/agent/mistral-vibe). Alternatively, you can set up a local install as follows:

1. Go to `~/.config/zed/settings.json` and, under the `agent_servers` JSON object, add the following key-value pair to invoke the `vibe-acp` command. Here is the snippet:

```json
{
   "agent_servers": {
      "Mistral Vibe": {
         "type": "custom",
         "command": "vibe-acp",
         "args": [],
         "env": {}
      }
   }
}
```

2. In the `Agent Panel` view, select the `Mistral Vibe` agent and start the conversation.

## JetBrains IDEs

For using Mistral Vibe in JetBrains IDEs, you'll need to have the [Jetbrains AI Assistant extension](https://plugins.jetbrains.com/plugin/22282-jetbrains-ai-assistant) installed

### Version 2025.3 or later

1. Open settings, then go to `Tools > AI Assistant > Agents`. Search for `Mistral Vibe`, click install

2. Open AI Assistant. You should be able to select Mistral Vibe from the agent selector (if you're not authenticated yet, you will be prompted to do so).

### Legacy method

1. Add the following snippet to your JetBrains IDE acp.json ([documentation](https://www.jetbrains.com/help/ai-assistant/acp.html)):

```json
{
  "agent_servers": {
    "Mistral Vibe": {
      "command": "vibe-acp",
    }
  }
}
```

1. In the AI Chat agent selector, select the new Mistral Vibe agent and start the conversation.

## Xcode

1. Find the absolute path to the `vibe-acp` executable:

```shell
command -v vibe-acp
```

2. In Xcode, open `Xcode > Settings > Intelligence`.

3. Under `Agents`, click `Add an Agent`.

4. Set the name to `Mistral Vibe` and the executable to the absolute path from step 1. Leave the interpreter, arguments, and environment variables empty.

5. Click `Add`, then select Mistral Vibe in the coding assistant's agent picker and start a conversation.

See [Apple's Xcode documentation](https://developer.apple.com/documentation/xcode/setting-up-coding-intelligence#Enable-agents) for more information about adding ACP agents.

## Neovim (using avante.nvim)

Add Mistral Vibe in the acp_providers section of your configuration

```lua
{
  acp_providers = {
    ["mistral-vibe"] = {
      command = "vibe-acp",
      env = {
         MISTRAL_API_KEY = os.getenv("MISTRAL_API_KEY"), -- necessary if you setup Mistral Vibe manually
      },
    }
  }
}
```

## Remote machines: delegated browser sign-in

`vibe-acp` can run on a remote machine (over SSH, in a container, on a VM)
while you sit at your own computer. In that setup the regular sign-in flow
opens the sign-in page in a browser on the machine running `vibe-acp`, which
you may not be able to reach. The `browser-auth-delegated` extension hands
the browser part back to your ACP client instead: the agent mints a
sign-in URL, the client opens it on your computer, and the agent picks the
credential up once you finish.

### Discovering the extension

The `initialize` response advertises the extension in its `_meta` whenever
the active provider supports browser sign-in:

```json
{
  "protocolVersion": 1,
  "_meta": { "browser-auth-delegated": true }
}
```

To receive the `browser-auth-delegated` auth method, opt in through the
`initialize` request's `clientCapabilities._meta`:

```json
{
  "protocolVersion": 1,
  "clientCapabilities": {
    "fs": { "readTextFile": true, "writeTextFile": true },
    "_meta": { "browser-auth-delegated": true }
  }
}
```

### Completing delegated sign-in

Once opted in, `authenticate` offers a `browser-auth-delegated` method with
a two-step flow:

1. Start the attempt. The response carries the URL to open on the user's
   machine and when the attempt expires:

   ```json
   {
     "method": "authenticate",
     "params": {
       "methodId": "browser-auth-delegated",
       "signInTarget": "mistral",
       "action": "start"
     }
   }
   ```

   ```json
   {
     "field_meta": {
       "browser-auth-delegated": {
         "attemptId": "b0d1c2c4-...",
         "expiresAt": "2027-01-01T12:00:00Z",
         "signInUrl": "https://console.mistral.ai/vibe/sign-in?attempt=..."
       }
     }
   }
   ```

2. Open `signInUrl` in a browser on the user's machine, then complete the
   attempt:

   ```json
   {
     "method": "authenticate",
     "params": {
       "methodId": "browser-auth-delegated",
       "action": "complete",
       "attemptId": "b0d1c2c4-..."
     }
   }
   ```

The completion response reports `"status": "completed"` in its
`browser-auth-delegated` meta. To sign in to a custom or self-hosted
deployment, pass `signInTarget: "custom"` with `domain` (and optionally
`apiBaseUrl`) instead of `signInTarget: "mistral"`.
