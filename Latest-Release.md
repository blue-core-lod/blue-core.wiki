# Blue Core MVP Community Work Cycle 1
Release notes will be provided in reverse chronological order.

### Sprint 3
* Keycloak authorization changes for Airflow
* BCL-UP integration into Marva: Blue Core Marva now offers Getty vocabularies and Homosaurus lookups within the Marva editor
* Scriptshifter integration into Sinopia: Blue Core Sinopia now offers a drop down menu for access to language keyboard and the Scriptshifter transliteration tool, with keyboard shortcuts
* New user messaging added when linking Blue Core resources to a local LSP
* MARC views enabled in Blue Core Marva
* Identifier clean up completed
* Enhancements to search display results in Blue Core Sinopia and in HTML views
* Miscellaneous bug fixes

### Sprint 2
* Completed metadata mapping between BIBFRAME and the FOLIO inventory instance
* Established relationships between entities in Sinopia search results
* Began work on integrating the Scriptshifter tool into the Sinopia UI
* Created new developer documentation and the Blue Core Wiki
* Expanded integration testing across repositories
* Ability to create a new description by copying an existing description in Blue Core
* New permission set for Metadata Admins
* Miscellaneous bug fixes

### Sprint 1
* Updated the Sinopia UI to reflect Blue Core requirements for creating new descriptions, filtering resources, displaying search results with entity relationships, and removing dated features
* Developed a standalone public facing search for Blue Core resources with content negotiation and “open for editing” buttons across entity types
* Resolved issues related to subject headings display in Marva
* Added BIBFRAME Hubs to Blue Core models so that catalogers can create, ingest, and save this entity type
* Expanded and refined the search API
* Deployed the Blue Core Stack on an on-premises VM
* Miscellaneous bug fixes

# Blue Core Prototype
### 2024-2025
* Established Blue Core database using [PostgreSQL](https://www.postgresql.org/)
* Developed the [Blue Core API](https://dev.bcld.info/api/)
* Workflows powered by [Apache Airflow](https://dev.bcld.info/workflows/) and the [ILS Middleware](https://github.com/LD4P/ils-middleware)
* Authentication and user permissions are supported by [Keycloak](https://dev.bcld.info/keycloak/)
* Ingest sample set from the [Library of Congress BIBFRAME Database](https://id.loc.gov/)
* Integrate with two open-source linked data editors: Sinopia and Marva
* Created the [Blue Core Graph Toolbox](https://dev.bcld.info/toolbox/) for querying, transforming, and visualizing Blue Core data

View the [Blue Core Prototype Demo (Part 1) here](https://www.youtube.com/watch?v=NXtSEwbDQ1Y).