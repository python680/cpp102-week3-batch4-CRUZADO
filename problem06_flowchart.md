flowchart TD
    A([Start]) --> B(Input daily budget)
    B --> C(Input number of days)
    C --> D(Input transportation allowance)
    D --> E[Calculate Daily Total = Daily Budget * Number of Days]
    E --> F[Calculate Monthly Budget = Daily Total + Transportation Allowance]
    F --> G(Output monthly budget)
    G --> H([End])