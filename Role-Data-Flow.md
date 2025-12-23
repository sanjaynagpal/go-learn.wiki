# Role Data Flow

## AG–CA/CD to SK Data Flow Diagram

```mermaid
flowchart LR
    %% Systems
    AG["AG<br/>Source of User Roles"]
    CA["CA Application<br/>Daily Sync + Incremental Updates"]
    CD["CD (Core Data)<br/>Stores User + Role Data"]
    SK["SK Consumer of User data<br/>Request Snapshot + Stream Updates"]

    %% Data Flows
    AG -->|Initial Full Download<br/>Daily Incremental Changes| CA
    CA -->|Store User Roles| CD
    SK -->|Request Snapshot of All Users| CD
    CD -->|Return Snapshot| SK
    CD -->|Open Stream Channel<br/>Incremental Role Changes<br/>SOUP-based Streaming API| SK
```