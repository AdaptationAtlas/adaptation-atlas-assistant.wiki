Inspired by https://docs.langchain.com/oss/python/langgraph/thinking-in-langgraph

```mermaid
graph TD
  START --> select_dataset[Select dataset] --> select_variables[Select variables] --> generate_sql[Generate SQL]
  generate_sql --> create_plot_code[Create plot code] --> create_plot[Create plot] --> END
  generate_sql --> create_table[Create table] --> END
```