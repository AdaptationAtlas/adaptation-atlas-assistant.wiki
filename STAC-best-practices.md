Here's some guidelines for creating new STAC items to add to the [Adaptation Atlas STAC Catalog](https://digital-atlas.s3.amazonaws.com/stac/AtlasV3/catalog.json).

- Write informative descriptions. The `description` field provides most of the content in the embeddings database, so good descriptions help the agent find the "correct" dataset for a given question.
- Make descriptions "separable". If two descriptions are similar, the agent might have trouble picking one of the other, leading to more non-deterministic behavior. The more different descriptions are, the better.
- Relatedly, keep description text focused. Don't use filler language or boilerplate text, as this "gums up" the embeddings.
  - Do: This dataset describes climate hazards over three different climate scenaiors.
  - Don't: This dataset is part of the Africa Adapation Atlas.
- Use `sql_instructions` to provide specific guidance about fields in the parquet file. In particular, any opaque terms (e.g. `hazard_vars`) should be explained so the model can understand what they mean.
- Use `sql_instructions` to tell the model which columns to ignore (e.g. if they're a constant value).
- Provide `values` in the table extension if there's (rougly) fifty or fewer unique values in the dataset.