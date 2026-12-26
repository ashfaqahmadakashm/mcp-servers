# Install instructions for AI agents (Cline and similar)

These are **remote** MCP servers. There is nothing to download, build or run locally. Do not clone or execute any code. Only add the remote URLs below to the MCP settings of the client.

## Servers

1. Guest Posting Sites — `https://guest-posting-sites-mcp.ashfaqahmadakashm.workers.dev/mcp`
2. Yambroz Jobs — `https://yambroz-jobs-mcp.ashfaqahmadakashm.workers.dev/mcp`
3. Yambroz Free Tools — `https://yambroz-free-tools-mcp.ashfaqahmadakashm.workers.dev/mcp`

Transport: streamable HTTP. Authentication: none. API key: none. Environment variables: none.

## Cline (VS Code)

Edit `cline_mcp_settings.json` and add:

```json
{
  "mcpServers": {
    "guest-posting-sites": {
      "url": "https://guest-posting-sites-mcp.ashfaqahmadakashm.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    },
    "yambroz-jobs": {
      "url": "https://yambroz-jobs-mcp.ashfaqahmadakashm.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    },
    "yambroz-free-tools": {
      "url": "https://yambroz-free-tools-mcp.ashfaqahmadakashm.workers.dev/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

If your Cline version expects an explicit transport type, use `"type": "streamableHttp"` in each entry.

## Verify

After saving, reconnect the servers in Cline and check that tools appear:

- guest-posting-sites: `search_guest_posting_sites`, `guest_posting_sites_by_country`, `guest_sites_count`, `get_guest_site_details`
- yambroz-jobs: `search_jobs`, `latest_jobs`, `jobs_by_country`, `jobs_count`
- yambroz-free-tools: `list_free_tools`, `find_free_tool`

A quick manual check: open `https://guest-posting-sites-mcp.ashfaqahmadakashm.workers.dev/.well-known/mcp.json` — it returns the server card JSON.

## Notes for the installing agent

- All tools are read-only search. They return public data and links only.
- Live counts change; never hard-code a count from this file.
- Guest posting results separate free and paid sites and show quoted price plus quote date for paid sites.
