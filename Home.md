**Project Summary:**


**Workflow Idea:** <br>
1] ~~Scrape nyrb for Title, Author, URL, image URL~~ <br>
2] ~~Print entire result into JSON~~ <br>
3] Convert JSON to CSV <br>
4] Scrape with for loop, passing through the URLs, to retrieve: <br>
* h1 class="title"
* h1 class="subtitle"
* h2 class="combined-authors"
* div class="description additional"
* span class="variant-sku" <br>
5] Utilize OpenRefine to retrieve wikidata IDs for authors
6] Create preliminary SPARQL query to utilize in python script
7] Once 2nd scrape is complete and written to CSV, target translation information

**# of Books** = 515

**Info We Want to Know About Authors**
Place of Birth
Place of Death
Country of Citizenship

**regex:**
[A-Z][a-z]+ [0-9]+[,] [0-9]+
