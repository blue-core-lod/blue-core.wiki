## Searching in Blue Core
Blue Core search uses [PostgreSQL full-text search](https://www.postgresql.org/docs/current/textsearch.html). The details below outline how the search behaves and the options available for constructing searches. If you have suggestions for improving the search, [please let us know](mailto:kmathios@stanford.edu).

* All literal data is searched from any field. This includes labels that are saved from external vocabularies via the BCL-UP service.

* The default sort order is by relevance.

* Relevance is determined by the tiered weighting provided via Postgres indexing.

* Matches found in the bf:mainTitle are ranked more highly than other matches, followed by bf:subTitle, resource URI, and finally the full document.

* Search is for whole words, but you can use a * as a wildcard at the end of a word. This includes non-Latin scripts. Postgres full-text searching does not support wildcards in the middle of a word, or preceding a word.
    * Example: searching for `sun` does not find `sunshine`, but searching for `sun*` finds `sun`, `sunshine`, `sunbathing`, and so on.

* Non-Latin scripts are searchable, with the exception of partial word searching in certain scripts such as Japanese.

* The default operator for multi-word searches is AND: when you enter more than one term in your search, Blue Core finds only resources that contain both words. To use the OR operator instead, use the vertical pipe.
    * Example: `blue green` finds `Blue hat`, `green hat` but not `Blue moon`. But `blue | green` will find `Blue hat`, `green hat`, B`lue moon`, and `Green eggs and ham`.

* Multi-word searches are not phrase searches; to treat your search as a phrase, use quotation marks.
    * Example: `french history` finds `French history pamphlets` and `Pamphlets from the French Revolution`, a history but `"french history"` finds `French history pamphlets` and not `Pamphlets from the French Revolution, a history`.