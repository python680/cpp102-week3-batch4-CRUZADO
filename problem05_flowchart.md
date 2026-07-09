flowchart TD
    A([Start]) --> B(Input price and quantity of item 1)
    B --> C(Input price and quantity of item 2)
    C --> D(Input price and quantity of item 3)
    D --> E[Calculate Cost1 = Price1 * Quantity1]
    E --> F[Calculate Cost2 = Price2 * Quantity2]
    F --> G[Calculate Cost3 = Price3 * Quantity3]
    G --> H[Total = Cost1 + Cost2 + Cost3]
    H --> I(Output total amount to pay)
    I --> J([End])