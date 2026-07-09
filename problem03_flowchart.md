flowchart TD
    A[Start] --> B(Input kWh Used)
    B --> C(Input Rate per kWh)
    C --> D{Compute Total Cost}
    D --> E[Total Cost = kWh Used × Rate]
    E --> F(Output Electric Bill)
    F --> G[End]