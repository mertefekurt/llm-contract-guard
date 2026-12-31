# llm-contract-guard

Checks JSON produced by an LLM against a JSON Schema and explains each mismatch.

## Install

Requires Python 3.11 or newer.

```bash
git clone https://github.com/mertefekurt/llm-contract-guard.git
cd llm-contract-guard
python -m pip install .
```

## Example

```bash
llm-contract-guard examples/model-outputs.jsonl --schema examples/classifier.schema.json
```

```text
LLM contract report
records: 3 | passed: 1 | failed: 2

- ticket-102
  $.confidence: '0.96' is not of type 'number'
  $.needs_human_review: 'true' is not of type 'boolean'
- ticket-103
  $.confidence: 1.2 is greater than the maximum of 1
  $.priority: 'critical' is not one of ['low', 'medium', 'high', 'urgent']
```

## Details

- `--coerce` converts simple strings such as `"0.96"` or `"true"` before validating.
- `--fail-fast` stops at the first invalid record.
- `--format json` prints a machine-readable report.
- The command exits with `1` when a record breaks the contract.

## Development

```bash
python -m pip install -e ".[dev]"
pytest
```

## License

[MIT](LICENSE)
