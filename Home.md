**ocrawl** is a set of libraries and user applications for building custom topic-focused web crawlers. It will written completely in Python, and uses asyncio/aiohttp for fetching and processing pages. 

It is a partially completed hobby project of mine, and for the most part it is probably not useful to anyone as it currently exists... I am not the most experienced programmer, so much of it is likely broken, poorly designed, or rife with bad coding practices. I am only putting it up right now so that people can give me feedback on it while I develop it (hopefully) into something that actually is useful. Please contact me about any bugs/suggestions/etc, so that I can learn and improve! 

# Architecture
Primary components will be:
* **HTTP/fetch module**: handles HTTP requests / fetching pages
* **HTML Processing**: converts HTML from crawler into TextTree format
* **Text cleaning/filters**: breaking down natural language text into normalized text for consumption by NLP modules
* **Natural language processing**: interpreting text content and assessing how relevant it is based on user's search query
* **Index / Database**: persistent storage ... probably a simple key/value store like Redis
* **Graph tools**: analysis and manipulation of graph data structures (in particular link/URL graphs and graph-based language models)
* **UI**: a flask-based web interface for submitting search queries, viewing results/data, interactively training language/ML models, configuration, etc

