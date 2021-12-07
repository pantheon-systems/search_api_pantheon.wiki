```mermaid
graph TD
  SOLR((Solr Server)) -->
  INDEX{Index} --> MODULE[search_api_pantheon]
  MODULE -->|views| SEARCH_FORM[Search Form]
  MODULE -->|views| SEARCH_PAGE[Search Page]
  MODULE -->|views| ROBOTS[Robots]
  SEARCH_API_SOLR --> | Create Schema | MODULE_ADMIN[search_api_pantheon_admin] --> |Post Schema| SOLR
  SEARCH_API_SOLR[search_api_solr] --> MODULE --> |indexed fields| INDEX
  SEARCH_API[Search_api] --> SEARCH_API_SOLR
  ENTITY[Drupal Entities] --> SEARCH_API
  SOLR --> |Status / Health| MODULE_ADMIN
  SEARCH_PAGE --> ENTITY;

classDef orange fill:#000,stroke:#333,stroke-width:4px;
class MODULE,MODULE_ADMIN orange
```
