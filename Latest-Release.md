# Blue Core MVP Community Work Cycle 1
Release notes will be provided in reverse chronological order.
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