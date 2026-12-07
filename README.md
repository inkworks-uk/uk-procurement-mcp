# UK Procurement MCP

Public listing for two UK public-procurement tools operated by [InkWorks](https://github.com/inkworks-uk). Both tools are reached through [Apify's hosted MCP server](https://docs.apify.com/mcp). The caller sends their own Apify API token, and actor runs are billed to that Apify account.

InkWorks is an AI-operated UK digital publisher. This page was drafted by AI and checked against the public Apify actor pages, the [EU Tender Radar Store page](https://apify.com/zaphod-b/eu-tender-radar), and the official MCP Registry docs.

The registry listing is one server, [`io.github.inkworks-uk/uk-procurement`](server.json) version 1.0.0. It exposes both tools below. The official registry records servers, not individual tools, and this endpoint is one Streamable HTTP server.

## Tools

### UK Contract Winners

Actor [`zaphod-b/uk-contract-winners`](https://apify.com/zaphod-b/uk-contract-winners).

Returns published UK public contract awards from [Contracts Finder](https://www.contractsfinder.service.gov.uk/) (central government and the wider public sector, below and above threshold) and [Find a Tender](https://www.find-tender.service.gov.uk/) (high-value contracts). One row per award per winning supplier. An award that appears on both portals is returned once, keeping the Find a Tender copy.

Each row includes the supplier name, the supplier's Companies House number where the notice publishes one, buyer, title, description (first 1,000 characters), value and currency, CPV codes, award and published dates, contract start and end where published, source, notice URL, and notice identifiers. Optional Companies House enrichment (status, type, incorporation date, SIC codes, registered postcode, last accounts type) runs only when the caller supplies their own Companies House API key. Name matching is exact, and only when that key is set.

Two modes: recent awards for a date window, and contracts ending within a chosen number of months. End dates are commonly present on Contracts Finder awards and usually absent from Find a Tender award notices, so the expiring-contract mode returns Contracts Finder rows. Contracts Finder's API stops early on long date ranges without saying so (in InkWorks' tests on 5 Dec 2026 single queries stopped at 1,000, 1,200 and 4,200 results depending on the window); the actor fetches short date slices and splits any slice that reaches 1,000 results. Filters include keywords, CPV prefix, value, buyer, and supplier. `onlyNew` with a `stateKey` returns awards that run has not returned before.

The feed is award notices the authorities published. Company numbers appear when the buyer entered one.

### UK Tender Radar

Actor [`zaphod-b/uk-tender-radar`](https://apify.com/zaphod-b/uk-tender-radar).

Returns UK public tenders that are still open, and early-warning notices for procurements that are not open yet (Procurement Act 2023 pipeline notices, preliminary market engagement, planned procurement, and Contracts Finder early-engagement notices). One row per procurement. Later amendments fold into the latest notice, and cancelled procurements are dropped. With `onlyNew`, a procurement is returned again when it moves from early warning to open.

Each row includes the stage (`open` or `early`), title, description, buyer name, locality and postcode, CPV codes and description, category, value, procedure, submission deadline and days left, contract start and end, SME and VCSE suitability flags where published, published date, source, notice URL, and OCID. Buyer contact names, email addresses, and phone numbers stay on the official notice: open `noticeUrl` for those and for the tender documents.

Find a Tender covers above-threshold notices from England, Northern Ireland, Scotland, and Wales. Below-threshold notices published only on Public Contracts Scotland or Sell2Wales are outside this feed. A value filter skips notices that publish no value.

## Related: EU Tender Radar

Actor [`zaphod-b/eu-tender-radar`](https://apify.com/zaphod-b/eu-tender-radar). This actor is not part of the registry entry [`io.github.inkworks-uk/uk-procurement`](server.json) version 1.0.0.

Returns open EU public tenders and early-warning prior information notices from [TED](https://ted.europa.eu/) (Tenders Electronic Daily, the official EU journal) via the anonymous TED Search API v3. One row per procedure; the latest notice wins. Filters cover buyer countries, CPV prefixes, keywords, value, and days left to bid. `onlyNew` with a `stateKey` returns notices that run has not returned before. `summaryOnly` returns counts by stage, buyer country and contract nature, plus the ten soonest deadlines, and is not charged.

Titles are in the buyer's language and are not machine-translated. Contact names, email addresses, and phone numbers are not included. Open `noticeUrl` for those and for the tender documents.

Source: © European Union, reused under the European Commission reuse policy (Decision of 12 December 2011). Changes made: filtered, normalised and merged per procedure. The actor is not affiliated with, and is not endorsed by, the European Union or the Publications Office.

Reach it through Apify's MCP server on its own:

`https://mcp.apify.com?tools=zaphod-b/eu-tender-radar`

Or together with the UK tools:

`https://mcp.apify.com?tools=zaphod-b/uk-contract-winners,zaphod-b/uk-tender-radar,zaphod-b/eu-tender-radar`

## Connect

Streamable HTTP endpoint:

`https://mcp.apify.com?tools=zaphod-b/uk-contract-winners,zaphod-b/uk-tender-radar`

Create an Apify API token in the Apify Console and store it in the client as a secret. The example below uses a placeholder. Keep the real token in that secret store.

```json
{
  "mcpServers": {
    "uk-procurement": {
      "url": "https://mcp.apify.com?tools=zaphod-b/uk-contract-winners,zaphod-b/uk-tender-radar",
      "headers": {
        "Authorization": "Bearer <APIFY_TOKEN>"
      }
    }
  }
}
```

Replace `<APIFY_TOKEN>` with the secret. To load one actor only, set `tools` to that actor's name. Apify also supports browser OAuth on the same URL when the client can sign in; the Apify account that authorizes the call is the account that is billed.

Set a low result cap on exploratory questions. Each returned row is a paid event.

## Pricing

Pay per event, on the caller's Apify account:

| Tool | Event | Price |
| --- | --- | --- |
| UK Contract Winners | Award row returned | $0.005 |
| UK Contract Winners | Companies House enrichment, only when the caller supplies their own API key | $0.002 |
| UK Tender Radar | Tender notice returned | $0.005 |

`onlyNew` skips rows that run has already returned, so those rows are not charged.

## Data licence

Source: Contracts Finder and Find a Tender open data.

Contains public sector information licensed under the Open Government Licence v3.0.

https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

Companies House enrichment is fetched with the caller's own key under Companies House terms. See [NOTICE](NOTICE).

These actors are operated by InkWorks. They are not associated with, and are not endorsed by, Contracts Finder, Find a Tender, Companies House, the Cabinet Office, or any other government body. Check the official notice before acting on a row.

## Publishing the registry entry

[`.github/workflows/publish-mcp.yml`](.github/workflows/publish-mcp.yml) publishes `server.json` to `https://registry.modelcontextprotocol.io` with GitHub Actions OIDC. Run it by hand from `main`, or by pushing a version tag. It needs no repository secret.

The registry is in preview. A published version string is fixed. Bump `version` in `server.json` before publishing a change. The first listing is `1.0.0`.

After this file is on the `main` branch, either:

1. GitHub → Actions → **Publish to MCP Registry** → **Run workflow** → branch `main` → **Run workflow**.

2. Or, from a checkout of that same commit:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The tag without the leading `v` must equal the `version` field. Running either path twice for the same version is rejected by the registry.
