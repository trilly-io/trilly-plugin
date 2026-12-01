# Trilly for Grok Build

Map your work with your AI, then find, add and use AI skills checked by Trilly.

This plugin connects Grok Build to Trilly's hosted MCP server at `https://trilly.io/api/mcp`. It has no code of its own: just the server's address (`.mcp.json`, and `mcp.json` for Cursor), the plugin's details (`.grok-plugin/plugin.json`, and `.cursor-plugin/plugin.json` for Cursor) and a logo.

## What it does

- **Map your work.** Tell your AI what you do, and map one job of your role step by step. Trilly marks the steps a checked skill does, the ones a free prompt helps with, and the ones you keep. Trilly keeps nothing unless you say yes to saving your map.
- **Find a skill:** what it does, who made it, what it costs, how it does in real use and what it can touch.
- **Add a skill** that's free, or one you bought on trilly.io. Your AI loads the version Trilly checked when a task fits. Remove it any time.
- **Save your details once** (business name, spelling, brand), so every skill uses them.
- **Tell Trilly how a skill went**, only when you ask or agree.

Nothing is bought inside Grok Build. For a paid skill, your AI gives you a link to buy it on trilly.io.

## How to add it

1. Install **Trilly** from the Grok Build Marketplace.
   Or add the server yourself, in your MCP settings (`mcp.json`):

   ```json
   {
     "mcpServers": {
       "trilly": {
         "url": "https://trilly.io/api/mcp"
       }
     }
   }
   ```

2. Grok Build asks you to sign in. Log in to Trilly, or join free.
3. Trilly shows what Grok Build will be able to do. Press the yes button to link it.
4. Ask in everyday words, for example:
   - "What could AI do for my work? I'm a bookkeeper."
   - "Find me a skill on Trilly for chasing a late invoice."
   - "What skills do I have from Trilly?"

You need a free Trilly account. There's no API key to copy: Grok Build signs in with OAuth (authorisation code with PKCE, and dynamic client registration).

## Unlink

In Grok Build's MCP settings, or at https://trilly.io/settings/linked-ai. Unlinking there signs the app out straight away.

## Privacy

Trilly never receives your conversations with your AI, or your files.
Privacy policy: https://trilly.io/legal/privacy

## Support

Email support@trilly.io. Linking guide: https://trilly.io/help/linking-your-ai

## Licence

MIT. See [LICENSE](LICENSE). Made by Trilly AI, Melbourne, Australia.
