flowchart TD
    A([Start]) --> B(Input Lab Work Score)
    B --> C(Input Attendance Score)
    C --> D(Input Quiz Score)
    D --> E[Weighted Score = (Lab × 40%) + (Attendance × 20%) + (Quiz × 40%)]
    E --> F(Output Laboratory Standing)
    F --> G([End])