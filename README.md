# Blokweg Groep MCP (De Autofinancier)

**MCP server of Blokweg Groep / De Autofinancier (The Netherlands).**

- **Endpoint:** `https://mcp.deautofinancier.nl/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none required
- **Protocol:** [Model Context Protocol](https://modelcontextprotocol.io)
- **Availability:** all services are only available to persons and companies established or resident in the **Netherlands**.

Search ~100,000 used vehicles of affiliated car dealers across the Netherlands,
calculate **financial lease** and **consumer car financing**, submit
**leads and financing applications** to the CRM, and answer questions about
processes and about Blokweg Groep and its labels.

## Tools (18)

**Vehicle inventory**
- `search_vehicle_adverts` — search adverts; many optional filters (brand, model, price range in whole EUR, location + radius, finance product/intent, sort, paging)
- `get_filter_counts` — how many adverts match per filter value given the current filters
- `get_vehicle_advert_detail` — full detail of one advert by `advertId`
- `get_lists_full` — all code lists (makes, models, colors, fuel types, …) with synonyms; use to translate user input to official codes

**Calculations** (amounts in whole EUR; term in months: multiples of 12 from 12 to 72)
- `calculate_financial_lease` / `calculate_financial_lease_table`
- `calculate_consumer_finance` / `calculate_consumer_finance_table` — consumer credit responses include the legally required Dutch warning *"Let op! Geld lenen kost geld"*; relay it verbatim

**Leads & applications**
- `submit_financial_lease_application` — business; KvK number required (validated against CRM)
- `submit_consumer_finance_application` — private; phone OR email
- `submit_vehicle_lead` — question/info/testdrive/trade-in. **Only for adverts in our own inventory** (`advertId` from `search_vehicle_adverts` is required); questions about externally advertised vehicles cannot be forwarded to a dealer
- all submit tools accept an optional `idempotencyKey` (UUID per submission; reuse on retry — no duplicate lead is created)

**Validation (pre-checks before submitting)**
- `validate_kvk_number`, `lookup_company_kvk`, `validate_phone_number`, `validate_email_address`

**Knowledge base**
- `get_financial_lease_process_info`, `get_consumer_finance_process_info`, `get_company_info` — optional `topic` key; call without topic to list available topics (e.g. `what-is-financial-lease`, `step-by-step-process`, `faq`, `official-registration`)

## Usage notes for AI agents

1. Always reply to the end user **in the language they use** (Dutch, Turkish, Arabic, English, …); you may translate the Dutch knowledge content and vehicle data. Keep the legal warning *"Let op! Geld lenen kost geld"* verbatim in Dutch.
2. Use `get_lists_full` (or the tool input schemas) to resolve user terms ("grijs", "VW") to official codes before searching.
3. Amounts are whole euros only; desired terms are multiples of 12 (12–72 months).
4. For vehicle questions, always pass an `advertId` from `search_vehicle_adverts` — we can only forward questions for our own inventory.

## Related resources

- [Website](https://www.deautofinancier.nl)
- [llms.txt](https://www.deautofinancier.nl/llms.txt) — documentation for AI agents
- [OpenAPI 3.1 specification](https://www.deautofinancier.nl/api/openapi.json) — the underlying HTTP API
- [Vehicle taxonomy](https://www.deautofinancier.nl/.well-known/vehicle-taxonomy) — all valid filter values

## About

This repository publishes the [server.json](./server.json) manifest for the
official MCP Registry. The server is hosted by
[De Autofinancier](https://www.deautofinancier.nl) (Blokweg Groep); source code
is not part of this repository.

---

*MCP server — Blokweg Groep / De Autofinancier — Netherlands*
