
```mermaid
flowchart TD
    A["Incident created"] --> B["Recurrence Detection Flow v1.2"]
    B --> C{"Recurrence threshold met?"}
    C -->|No| D["End"]
    C -->|Yes| E["Look up active Problem by CI"]
    E --> F{"Existing Problem found?"}
    F -->|No| G["Create Problem"]
    F -->|Yes| H["Use existing Problem"]
    G --> I["Associate Incident records"]
    H --> I
    I --> J["Business Impact Assessment"]
    J --> K["Business Rule"]
    K --> L["BusinessImpactScorer"]
    L --> M["Impact Score, Level and Downtime Cost"]
    M --> N["Executive and Operations Dashboards"]
```
