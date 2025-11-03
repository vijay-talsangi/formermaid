```mermaid
graph TD
    A[1. Start]
    B{2. username != "" and password != "" ?}
    C["7. access = 'Empty Fields'"]
    D{3. username == db_username and password == db_password ?}
    E["4. access = 'Login Successful'"]
    F["5. access = 'Invalid Credentials'"]
    G[8. End]

    A --> B

    B -- False --> C
    C --> G

    B -- True --> D

    D -- True --> E
    E --> G

    D -- False --> F
    F --> G
