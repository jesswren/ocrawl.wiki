**ocrawl** is a set of libraries and user interfaces for building customized, semantically-focused web crawlers and decentralized search engines. 

Long-term goals for the project include developing:

* a set of libraries for building custom, topic-focused crawlers that leverage common machine learning and natural language processing tools (nltk, gensim, etc) to enable users to

* a javascript user interface containing tools for:
    * visualizing, analyzing, and searching the web graph using 
    * interactive training mode for supervised ML algorithms, to enable crawlers to "learn" what is relevant to users
    * reporting / stats 

* an open, peer-to-peer network of federated search engines, which share web graph segments and route queries through network towards nodes with relevant items in indices
.

# Architecture
Primary components are:
* **HTTP/fetch module**: handles HTTP requests / fetching pages
* **HTML Processing**: converts HTML from crawler into TextTree format
* **Text cleaning/filters**: breaking down natural language text into normalized text for consumption by NLP modules
* **Natural language processing**: interpreting text content and assessing how relevant it is based on user's search query
* **Index / Database**: persistent storage
* **Graph tools**: analysis and manipulation of graph data structures (in particular link/URL graphs and graph-based language models)
* **UI**: a flask/javascript-based web interface for submitting search queries, viewing results/data, interactively training language/ML models, configuration, etc

# Disclaimer

It is a partially completed hobby project of mine, and for the most part it is probably not useful to anyone as it currently exists... I am not the most experienced programmer, so much of it is likely broken, poorly designed, or rife with bad coding practices. I am only putting it up right now so that people can give me feedback on it while I develop it (hopefully) into something that actually is useful. 

Please contact me about any bugs/suggestions/etc, so that I can learn and improve! 