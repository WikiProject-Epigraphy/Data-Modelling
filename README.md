
# Data-Modelling

This repository collects documentation and concepts about Epigraphic Data Modelling. While [Practical Outcomes]. This includes vocabularies matching such as FAIR Vocabulary, EAGLE and EpiDoc.


Wikidata 'type of inscription' vocabulary (work in progress) [![Type of inscriptions](./graph%20type%20of%20inscription.png)](https://w.wiki/3LdY7)
```
#Type of inscription
#defaultView:Graph
SELECT ?parent ?parentLabel ?child ?childLabel
WHERE {
  ?child wdt:P279 ?parent.
  ?parent wdt:P31 wd:Q124709316; wdt:P31 wd:Q25499317
  SERVICE wikibase:label {
    bd:serviceParam wikibase:language "[AUTO_LANGUAGE],mul,en".
  }
}
```
