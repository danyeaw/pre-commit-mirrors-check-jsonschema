# check-jsonschema pre-commit hook

pre-commit hook of check-jsonschema with conda as a `language` / package manager.

For pre-commit: see [here](https://github.com/pre-commit/pre-commit)

For check-jsonschema: see [here](https://github.com/python-jsonschema/check-jsonschema)

## Using check-jsonschema with pre-commit and conda:

Add this to your `.pre-commit-config.yaml`

```yaml
 - repo: https://github.com/danyeaw/pre-commit-mirrors-check-jsonschema
   rev: ''  # Use the sha / tag you want to point at
   hooks:
     - id: check-jsonschema-conda
```
