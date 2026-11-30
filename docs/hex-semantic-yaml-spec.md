# Hex Semantic Model YAML Spec (working summary)

Source: https://learn.hex.tech/docs/connect-to-data/semantic-models/semantic-authoring/modeling-specification
This is a local summary. Verify against the source page. Items marked (inferred) are unconfirmed.

- Resource `type` is `model` or `view`.
- Every `id` is unique across the project, lowercase, 2 to 128 characters, not reserved.
- A model has exactly one of `base_sql_table` or `base_sql_query`.
- A model has at least one dimension with `unique: true`.
- A measure has exactly one of `func`, `func_sql`, or `func_calc`.
- Every relation has `join_sql` and a `type` of `many_to_one`, `one_to_many`, or `one_to_one`.
