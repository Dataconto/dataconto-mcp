# Dataconto MCP server

See which AI companies and data buyers take a company's business records or private source code, with each program's published terms and the date they were checked.

See which AI companies and data buyers take a company's business records (email, chat, support tickets, documents, CRM and databases) or private source code, including from companies that are closing or have closed. Check which programs' published criteria a company or codebase meets, run micro1's, Telegraph's and Grepped's own payout estimators side by side, price code at Pangea's published per-token rates, and find the last day to export from tools like Slack, Google Workspace and HubSpot after the account ends. Every figure is the program's or vendor's own, with the date it was checked. Each result links to its page on dataconto.com.

The server is read-only and needs no account. It records which tool was called and whether it worked, never what you sent ([privacy](https://dataconto.com/privacy#ai-assistants)).

## Connect

Server URL (Streamable HTTP, no authentication):

```
https://dataconto.com/mcp
```

**Gemini CLI**

```
gemini extensions install https://github.com/Dataconto/dataconto-mcp
```

**Claude:** Settings, Connectors, Add custom connector, then paste the server URL.

**Cursor, VS Code and other MCP clients**

```json
{
  "mcpServers": {
    "dataconto": {
      "url": "https://dataconto.com/mcp"
    }
  }
}
```

**ChatGPT:** [add the app](https://chatgpt.com/plugins/plugin_asdk_app_6af2d3a354048191a40e4f8303cdb7a7).

## Tools

| Tool | What it does |
|---|---|
| `list_buyers` | Programs that pay owners for company records or private code, with who qualifies, the published payout range or rates and the countries they name |
| `get_buyer` | One program's current terms, each quoted from its page with the date read |
| `get_market_facts` | Dated, sourced facts across programs: payout ranges, per-token rates, fees, payment timing and eligibility, with history kept |
| `fit_check` | Which programs' published criteria a company's records or a codebase meet, criterion by criterion |
| `estimate` | What micro1's, Telegraph's and Grepped's own public estimators give for a company's records |
| `code_value` | Prices private code at Pangea's published per-token rates, counted the way pre.dev's public script counts |
| `rights_check` | Whether a company's records are ready to license: who can sign, contracts, personal data and IP |
| `get_tool_terms` | What a business tool's own terms say about customer data, AI training and export |
| `deletion_clock` | The last day to export from each business tool once the account ends, by plan |

All tools are read-only.

## Data and license

Data from [Dataconto's open buyer database](https://dataconto.com/open-data), licensed under CC BY 4.0, DOI [10.5281/zenodo.24154454](https://doi.org/10.5281/zenodo.24154454). Docs: [dataconto.com/open-data](https://dataconto.com/open-data#mcp). Privacy: [dataconto.com/privacy](https://dataconto.com/privacy#ai-assistants). The code in this repository is MIT licensed.
