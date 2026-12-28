
# Use Case Diagram
## Sabki Smart Basket

```mermaid
flowchart LR
    Customer([Customer])
    Member([Household Member])
    Admin([Administrator])

    subgraph System["Sabki Smart Basket"]
        UC1([Register / Login])
        UC2([Manage Profile])
        UC3([Browse and Search Products])
        UC4([Create Shopping Lists])
        UC5([Manage Basket Items])
        UC6([Save Shopping Lists])
        UC7([View Product Recommendations])
        UC8([View Purchase Predictions])
        UC9([View Shopping Analytics])
        UC10([Receive Notifications])
        UC11([Accept Shared List Invitation])
        UC12([Manage Shared Lists])
        UC13([View Real-Time Updates])
        UC14([Manage Users])
        UC15([Manage Products and Categories])
    end

    Customer --- UC1
    Customer --- UC2
    Customer --- UC3
    Customer --- UC4
    Customer --- UC5
    Customer --- UC6
    Customer --- UC7
    Customer --- UC8
    Customer --- UC9
    Customer --- UC10
    Customer --- UC12

    Member --- UC1
    Member --- UC11
    Member --- UC12
    Member --- UC13
    Member --- UC10

    Admin --- UC1
    Admin --- UC14
    Admin --- UC15
```
