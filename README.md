# Yambroz MCP Servers

Three free, read-only remote MCP (Model Context Protocol) servers by **Ashfaq Ahmad (Yambroz)**. Public, no sign-up, no API key, no payment. Data is live — counts are never hard-coded.

![Yambroz logo](logo-400.png)

## 1. Guest Posting Sites — Yambroz

Find websites that accept guest posts / write-for-us submissions, by country and category. Free and paid sites are kept separate; paid sites show the quoted price and the date it was quoted.

- MCP endpoint: `https://guest-posting-sites-mcp.ashfaqahmadakashm.workers.dev/mcp`
- Website: https://guestposting-yambroz.pages.dev/
- Discovery card: https://guest-posting-sites-mcp.ashfaqahmadakashm.workers.dev/.well-known/mcp.json
- Tools: `search_guest_posting_sites`, `guest_posting_sites_by_country`, `guest_sites_count`, `get_guest_site_details`

## 2. Yambroz Jobs

Search real, currently approved jobs worldwide — government and private sector, from registered employers and official sources. Apply links go to the official posting.

- MCP endpoint: `https://yambroz-jobs-mcp.ashfaqahmadakashm.workers.dev/mcp`
- Website: https://yambroz.pages.dev/
- Discovery card: https://yambroz-jobs-mcp.ashfaqahmadakashm.workers.dev/.well-known/mcp.json
- Tools: `search_jobs`, `latest_jobs`, `jobs_by_country`, `jobs_count`

## 3. Yambroz Free Tools

31 free online tools with direct links: CV builder, poster generator, image compressor/resizer, QR code generator, salary, age, zakat, percentage, discount, loan, BMI, GPA and other calculators.

- MCP endpoint: `https://yambroz-free-tools-mcp.ashfaqahmadakashm.workers.dev/mcp`
- Website: https://yambroz.pages.dev/tools/
- Discovery card: https://yambroz-free-tools-mcp.ashfaqahmadakashm.workers.dev/.well-known/mcp.json
- Tools: `list_free_tools`, `find_free_tool`

## Install (any MCP client)

Add the remote server URL to your client's MCP settings. Example (streamable HTTP):

```json
{
  "mcpServers": {
    "guest-posting-sites": {
      "url": "https://guest-posting-sites-mcp.ashfaqahmadakashm.workers.dev/mcp"
    },
    "yambroz-jobs": {
      "url": "https://yambroz-jobs-mcp.ashfaqahmadakashm.workers.dev/mcp"
    },
    "yambroz-free-tools": {
      "url": "https://yambroz-free-tools-mcp.ashfaqahmadakashm.workers.dev/mcp"
    }
  }
}
```

Some clients use `httpUrl` instead of `url` for streamable HTTP (for example Gemini CLI). No headers, tokens or environment variables are needed.

## Gemini CLI

```bash
gemini extensions install https://github.com/ashfaqahmadakashm/mcp-servers
```

The `gemini-extension.json` manifest in this repository connects all three servers.

## Listings and proof

- Official MCP Registry: `io.github.ashfaqahmadakashm/guest-posting-sites`, `io.github.ashfaqahmadakashm/yambroz-jobs`, `io.github.ashfaqahmadakashm/yambroz-free-tools`
- Glama (ownership verified):
  - [![Guest Posting Sites MCP connector](https://glama.ai/mcp/connectors/dev.workers.ashfaqahmadakashm.guest-posting-sites-mcp/guest-posting-sites/badges/score.svg)](https://glama.ai/mcp/connectors/dev.workers.ashfaqahmadakashm.guest-posting-sites-mcp/guest-posting-sites)
  - [![Yambroz Jobs MCP connector](https://glama.ai/mcp/connectors/dev.workers.ashfaqahmadakashm.yambroz-jobs-mcp/yambroz-jobs/badges/score.svg)](https://glama.ai/mcp/connectors/dev.workers.ashfaqahmadakashm.yambroz-jobs-mcp/yambroz-jobs)
  - [![Yambroz Free Tools MCP connector](https://glama.ai/mcp/connectors/dev.workers.ashfaqahmadakashm.yambroz-free-tools-mcp/yambroz-free-tools/badges/score.svg)](https://glama.ai/mcp/connectors/dev.workers.ashfaqahmadakashm.yambroz-free-tools-mcp/yambroz-free-tools)
- Claude Code Marketplace: [Guest Posting Sites on Claude Code Marketplace](https://www.claudemarketplace.net/mcp/guest-posting-sites)
- Listings and integrations page: https://guestposting-yambroz.pages.dev/verified/

## Privacy and safety

Read-only search only. The servers do not accept payments, do not ask for passwords, and return only public website data with links back to the source pages.

Owner: Ashfaq Ahmad, Yambroz, Pakistan — ashfaqahmadakashm@gmail.com
