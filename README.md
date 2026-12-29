# Biznesa Dati MCP server

Latvian company data for Claude, ChatGPT and other AI apps, from [biznesadati.lv](https://biznesadati.lv).

**Server address:** `https://biznesadati.lv/mcp` (remote, Streamable HTTP, OAuth sign-in)

This repository holds the documentation and registry metadata. The server is hosted by us, so there is nothing to install.

## Connect

You need a free [biznesadati.lv account](https://biznesadati.lv/ienakt). The app opens our sign-in page the first time you connect.

**Claude (web and desktop):** Settings → Connectors → Add custom connector → paste the address.

**Claude Code:**

```bash
claude mcp add --transport http biznesadati https://biznesadati.lv/mcp
```

Then run `/mcp` and sign in.

**ChatGPT and other apps:** see the [setup guide](https://biznesadati.lv/mcp?lang=en).

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `meklet_uznemumus` | Finds companies by name, registration number or VAT number |
| `uznemuma_dati` | Returns one company's data: basic details, status, officers and owners, annual reports, taxes, procurement, courts, state aid |
| `limiti` | Shows what is left of today's limits |

## Try asking

- Which had the higher profit last year, Rimi Latvia or Maxima Latvija?
- Who is on the board of Latvenergo?
- Does this company have tax debt or insolvency proceedings? 40003032949

## Limits

| Plan | Companies a day | Searches a day | Price |
| --- | --- | --- | --- |
| Free | 5 | 15 | €0 |
| Pro | 150 | 200 | €7.99 a month |
| Custom | by agreement | by agreement | [contact us](https://biznesadati.lv/cenas) |

Pro also includes alerts about changes at 100 companies. [Compare plans](https://biznesadati.lv/cenas)

## Data

Sources are Latvian public registers, including the Register of Enterprises and the State Revenue Service. Personal identity codes are never returned, and names of private shareholders of joint-stock companies are partly hidden. The registers are responsible for the accuracy of their data.

[Privacy policy](https://biznesadati.lv/privatuma-politika.php) · [Terms](https://biznesadati.lv/lietosanas-noteikumi.php) · info@biznesadati.lv
