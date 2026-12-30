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
| `atlasit_uznemumus` | Filters all companies by figures: turnover, profit, employees and their growth, industry (NACE), municipality, town, parish or postal code, taxes paid, tax debt, public contracts won, state aid, board changes, open vacancies, upcoming court hearings |
| `kopsavilkums` | Totals for the companies that match the same filters: number of companies, turnover, profit, employees, grouped by industry, municipality, town or parish, postal code, legal form or year |
| `uznemuma_dati` | Returns one company's data: basic details, status, health score, officers and owners, all available annual reports, taxes, procurement, courts, state aid. On request also the history of changes and related companies |
| `notikumi` | Latest changes across all companies: new registrations, board and owner changes, insolvency, liquidation, tax debt, contracts won, court decisions |
| `tiesu_sedes` | Court hearings calendar by date, court, case type and party role |
| `vakances` | Open job vacancies by title, place, category and salary |
| `iepirkumu_ligumi` | Public procurement contracts by buyer, winner, CPV code and amount |
| `tiesu_nolemumi` | Court decisions in which a company is a party, for one company or across all companies |
| `maksatnespeja` | Insolvency proceedings, legal protection proceedings and liquidations |
| `valsts_atbalsts` | State aid and de minimis grants by recipient, granting authority, programme and amount |
| `uznemumi_tuvuma` | Companies registered at one address or within a radius around an address, a company or coordinates |
| `ka_saistiti` | Shows how two companies are connected through people on their boards and among their owners |
| `limiti` | Shows what is left of today's limits |

One call to a list tool returns up to 50 rows and counts as one search. Lists across all companies contain no names of private persons.

## Try asking

- Which had the higher profit last year, Rimi Latvia or Maxima Latvija?
- Who is on the board of Latvenergo?
- Does this company have tax debt or insolvency proceedings? 40003032949
- Which companies had at least 50 employees last year and grew their staff by more than half?
- Which construction companies in Liepāja have won more than a million euros in public contracts this year?
- What changed among IT companies this week: new companies, board changes, insolvencies?
- How are these two companies connected?
- What is the total turnover and headcount of the IT sector by year?

## Limits

| Plan | Company cards a day | Searches and lists a day | Price |
| --- | --- | --- | --- |
| Free | 10 | 30 | €0 |
| Pro | 500 | 400 | €7.99 a month |
| Custom | by agreement | by agreement | [contact us](https://biznesadati.lv/cenas) |

Pro also includes alerts about changes at 100 companies. [Compare plans](https://biznesadati.lv/cenas)

## Data

Sources are Latvian public registers, including the Register of Enterprises and the State Revenue Service. Personal identity codes are never returned, and names of private shareholders of joint-stock companies are partly hidden. The registers are responsible for the accuracy of their data.

[Privacy policy](https://biznesadati.lv/privatuma-politika.php) · [Terms](https://biznesadati.lv/lietosanas-noteikumi.php) · info@biznesadati.lv
