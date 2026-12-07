# Sweden Active LEI Legal Entities Registry v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global LEI Legal Entity Identifier v2 Directory** (2,263,048 total rows across 96K global LEI legal entity lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Sweden Active LEI Legal Entities Registry v2"
```

## Sample Schema

Columns: `name`, `identifier`, `jurisdiction`, `state_region`, `city`, `category`, `legal_form`, `status`, `industry`, `registered_date`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-lei-entity-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
