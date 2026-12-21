
# Data-Modelling

This repository collects documentation and concepts about Epigraphic Data Modelling. While [Practical Outcomes]. This includes vocabularies matching such as FAIR Vocabulary, EAGLE and EpiDoc.


Querying Wikidata [Type of inscriptions](https://w.wiki/3LdTa)
```
#Types of inscription
#defaultView:Graph
SELECT ?parent ?parentLabel ?child ?childLabel
WHERE {
  ?child wdt:P279 ?parent.
  ?parent wdt:P31 wd:Q124709316.
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en".
  }
}
```
