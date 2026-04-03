# 2. Use Cases

## 2.1 Diagram

```mermaid
flowchart LR
    Student[Student]
    Teacher[Teacher]

    subgraph CHNUgram
        UC1((Authenticate user))
        UC2((View conversations))
        UC3((Open chat))
        UC4((Send message))
        UC5((Receive message))
        UC6((View conversation history))
        UC7((Log out))
    end

    Student --> UC1
    Student --> UC2
    Student --> UC3
    Student --> UC4
    Student --> UC5
    Student --> UC6
    Student --> UC7

    Teacher --> UC1
    Teacher --> UC2
    Teacher --> UC3
    Teacher --> UC4
    Teacher --> UC5
    Teacher --> UC6
    Teacher --> UC7