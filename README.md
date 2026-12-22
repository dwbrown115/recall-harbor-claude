# Recall Harbor for Claude

Find a decision in your Recall Harbor notes, check how many supplies you have left or save a new note in your own words. You can follow note links back to Harbor to verify what you found.

## Try it

Substitute names from your library. The third example saves a real note if your connection has permission to create notes.

- “Search my Recall Harbor notes for the Harbor Lights project. What launch date did we choose? Read the original note and cite it.”
- “Check my Workshop inventory in Recall Harbor. How many red folders are left?”
- “Save a new note in Recall Harbor titled ‘Supply order’ with the text ‘Order six blue folders on Friday.’”

## Connect your library

You need a Recall Harbor account. Free includes limited connected-app usage. [Plan & billing](https://recallharbor.app/signin?return_to=%2Flibrary%3Fbilling%3Dplans) shows your allowance.

1. Add the Recall Harbor plugin in Claude and choose **Connect**. For the connector alone, add a custom connector with the address below.
2. Sign in to Recall Harbor. Check the account, library and requested permissions before you approve. Reading notes, creating new notes and reading stock are separate permissions.
3. Enable Recall Harbor in your conversation. For a user-held library, keep a device online with the library unlocked and connected-app reads enabled. For a cloud-access library, Harbor can decrypt authorized reads even when your devices are offline.

The connector address is `https://claude.recallharbor.app/mcp`.

In Claude Code, run the following commands from the plugin folder. Open `/mcp` in the new session to sign in.

```sh
claude plugin validate --profile directory --strict .
claude --plugin-dir .
```

If a request fails, ask Claude to check your Recall Harbor connection. Check the permissions on the account you connected and the read settings on your device. See [Claude setup and troubleshooting](https://recallharbor.app/support#claude).

## What the connection shares

| Tool | What it does |
| --- | --- |
| `connection_status` | Checks granted permissions and whether your library can serve reads. |
| `search` | Sends search terms and any filters to Harbor. Claude receives matches, excerpts, note details, links and search coverage. |
| `fetch` | Sends a note ID to Harbor and returns the requested note text. |
| `inventory_stock` | Looks up current stock in the inventory you name, optionally for one item. Stock stays unchanged. |
| `publish_note` | Sends the title and text you explicitly ask to save. Harbor encrypts the new note for storage, labels it as coming from Claude and returns a receipt. Existing notes stay unchanged. |

The plugin contains a Markdown skill and a remote MCP connection. It installs no local server, hooks or background tasks. It does not import Claude conversations, memory, conversation summaries or files. For a save, supply the standalone text you want in your library.

Sign-in and consent use `recallharbor.app`. Harbor’s OAuth service at `ca-lattice-web.icysand-e15f37ff.centralus.azurecontainerapps.io` handles tokens. Tool requests go to `claude.recallharbor.app` over HTTPS.

To disconnect, revoke the Claude or Claude Code connection in [Connected apps](https://recallharbor.app/connect/apps). Saved notes remain in [your library](https://recallharbor.app/library). Disconnecting does not remove information already returned to Claude.

[Support](https://recallharbor.app/support#claude) · [Privacy](https://recallharbor.app/privacy) · [Terms](https://recallharbor.app/terms) · [Plugin license](LICENSE) · [Icon attribution](THIRD_PARTY_NOTICES.txt)
