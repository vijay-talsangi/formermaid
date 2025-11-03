```mermaid
graph TD
    A[1. Start]
    B{2. title != "" ?}
    C["8. message = 'Title Missing'"]
    D{3. num_questions > 0 ?}
    E["7. message = 'Invalid Question Count'"]
    F{4. duration > 0 ?}
    G["5. message = 'Quiz Created Successfully'"]
    H["6. message = 'Invalid Duration'"]
    I[9. End]

    A --> B

    B -- False --> C
    C --> I

    B -- True --> D

    D -- False --> E
    E --> I

    D -- True --> F

    F -- True --> G
    G --> I

    F -- False --> H
    H --> I

