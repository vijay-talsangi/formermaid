```mermaid
graph TD
    %% Define Nodes - Each node on its own line
    A[1. Start]
    B{2. submitted == True?}
    C{3. time_left >= 0?}
    D["4. percentage = (score/total)*100"] 
    E{5. percentage >= 50?}
    F["6. grade=Pass"]
    G["6. grade=Fail"]
    H["7. grade=Late Submission"]
    I["8. grade=Not Submitted"]
    J[9. End]

    %% Define Flow
    A --> B

    B -- False --> I
    I --> J
    B -- True --> C

    C -- False --> H
    H --> J
    C -- True --> D

    D --> E

    E -- True --> F
    F --> J
    E -- False --> G
    G --> J
