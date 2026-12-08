<p align="center"><img src="https://raw.githubusercontent.com/send21io/send21io/main/assets/social-1280x640.png" alt="send21" width="640"></p>

# send21 MCP

[![send21 MCP server](https://mcprush.com/badge/send21-mcp/card.svg)](https://mcprush.com/to/send21-mcp?ref=badge)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/send21io/mcp)

Remote [Model Context Protocol](https://modelcontextprotocol.io/) server for [send21](https://send21.io/): crypto pay links and API for people and AI agents.

send21 prepares payment instructions for BTC (on-chain and Lightning), USDC, USDT, EURC, SOL and ETH. The payer signs and sends it from their own wallet. send21 never holds keys, never signs, and never broadcasts.

**Live endpoint (Streamable HTTP):** https://send21.io/mcp (API key), https://send21.io/mcp/oauth (OAuth sign-in)  
**Descriptor:** https://send21.io/.well-known/mcp.json  
**Agent docs:** https://send21.io/llms.txt  
**OpenAPI:** https://send21.io/swagger/v1/swagger.json  
**Site:** https://send21.io

## Connect

Point an MCP client at the remote server:

```json
{
  "mcpServers": {
    "send21": {
      "url": "https://send21.io/mcp",
      "transport": "streamable-http",
      "headers": {
        "Authorization": "Bearer s21_YOUR_API_KEY"
      }
    }
  }
}
```

Auth: API key or OAuth sign-in.

- **API key:** create scoped keys at https://send21.io/api-keys (`s21_…`) and send them as above.
- **OAuth sign-in:** use `https://send21.io/mcp/oauth` with no headers; see [Sign in instead of an API key](#sign-in-instead-of-an-api-key) below.
- Scopes such as `drafts:write`, `drafts:read`, `webhooks:manage` **cannot move funds**.
- `tools/list` and `get_fee_schedule` work without authentication.

## Sign in instead of an API key

Clients that support MCP sign-in (OAuth) can connect to `https://send21.io/mcp/oauth` with no key and no headers. The client opens send21 in your browser; you sign in, see what the app asks for, and approve. A connected app only ever uses receiving addresses you approved. It is listed under [API keys](https://send21.io/api-keys) as a connected app, where Disconnect ends it at once, and a connection nobody uses for 90 days ends by itself.

**Claude Code**

```bash
claude mcp add --transport http send21 https://send21.io/mcp/oauth
# then run /mcp in Claude Code and choose send21 to sign in
# (or, from your shell: claude mcp login send21)
```

**Cursor** (`.cursor/mcp.json` in your project, or `~/.cursor/mcp.json` for all projects)

```json
{
  "mcpServers": {
    "send21": {
      "url": "https://send21.io/mcp/oauth"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "send21": {
      "type": "http",
      "url": "https://send21.io/mcp/oauth"
    }
  }
}
```

**Any MCP client that supports OAuth:** add `https://send21.io/mcp/oauth` as a remote (Streamable HTTP) MCP server with no headers, then sign in when the client asks.

Prefer an API key? It still works: use `https://send21.io/mcp` with `Authorization: Bearer s21_...`, a scoped key you create at https://send21.io/api-keys in your account. `tools/list` and `get_fee_schedule` work without either. Details: https://send21.io/docs/mcp

## What the tools do

14 tools (see live `tools/list`): create_draft, get_draft, get_draft_status, list_draft_quotes, get_transaction_template, submit_lightning_proof, create_payment_request, get_payment_request, list_address_book, propose_receiving_address, get_account_status, create_account, get_rate, get_fee_schedule. Signing and broadcast stay in the user’s wallet.

**Paying a draft or pay link.** send21 adds a small random tail to every on-chain amount (under one cent on tokens, SOL and ETH, and at most 999 satoshis on Bitcoin: 50 USDC becomes for example 50.004317 USDC). Pay the amount shown, never a rounded amount; `amountTailBaseUnits` says how much was added and it is part of `amountSats`. Solana drafts, and USDC, USDT and EURC drafts on Ethereum, Base, Arbitrum and Polygon, also return a `paymentReference`. An agent that pays itself sends `amountSats` exactly, with `paymentReference.calldata` as the transaction data to `tokenAddress` on EVM chains, or the reference added to the transfer on Solana, signed and sent from its operator's own wallet. A transfer without the reference counts by its exact amount only if it lands 15 seconds or more after the payment was created. If a different amount arrives on a draft with a reference and the transfer does not carry it, the receiver cannot accept it (`accept-received` answers 409 and `amountMismatch.acceptBlocked` says why) and can decline it with `reject-received`; the MCP prompt `handle_amount_mismatch` explains it. A 429 means try later (at most 100 payments an hour to one receiving address). Why the amount has odd last digits: https://send21.io/docs/currencies#why-odd-amount

**Agents onboard themselves; humans approve where the money lands.** An agent proposes a receiving address (`propose_receiving_address`) and the owner approves it after signing in, with a passkey or an authenticator code; no API key can approve an address, and any other address is refused (`422 address_not_approved`). An agent without a key can sign its owner up (`create_account`), but it cannot create anything until the owner takes the account over from an emailed link (`403 owner_not_confirmed` until then). Details: https://send21.io/docs/mcp

## Brand

send21: crypto pay links and API for people and AI agents.  
Contact: info@send21.io

## License

MIT
