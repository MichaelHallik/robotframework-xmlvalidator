# test.yml

```mermaid
flowchart TD
  A[Trigger: push or PR to main] --> B[Job: test - ubuntu-latest]
  B --> C

  subgraph StepGroup [ ]
    direction TB
    C[Checkout Repository]
    C --> D[Set up Python 3.10, 3.12 or 3.15]
    D --> E[Cache Poetry Dependencies]
    E --> F[Install Python Packages]
    F --> G[Show Poetry Configuration]
    G --> H[Add Poetry 'bin' Dir To PATH]
    H --> I[Log sys.path]
    I --> J[Install pytest Annotation Plugin]
    J --> K[Run Unit Tests]
    K --> L[Upload Coverage Reports]
    L --> M[Ensure 'results' Dir exists]
    M --> N[Run Integration Tests]
    N --> O[Upload Test Report]
  end

  style StepGroup stroke-dasharray: 4 4,stroke:#999
```

# lint.yml

```mermaid
flowchart TD
  A[Trigger: push or PR to main] --> B[Job: lint - ubuntu-latest]
  B --> C

  subgraph StepGroup [ ]
    direction TB
    C[Checkout Repository]
    C --> D[Set Up Python]
    D --> E[Install Dependencies]
    E --> F[Run Pylint]
    F --> G[Run Pyright]
  end

  style StepGroup stroke-dasharray: 4 4,stroke:#999
```
