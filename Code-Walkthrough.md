# Overview
The code for G2A is quite complex, and consists of several (somewhat disjointed) parts. Roughly speaking, there are three main parts:
*  Python Code: Responsible for much of backend processing, database storage, etc.
* React: Responsible for frontend
* Vanilla JavaScript: Creates interactions between React and Python, namely in the `api.js` file

# Python
## views.py
`views.py` is most interacted with and contains many functions that access the database and modify data elements on the site. It is located in "PPUC/PxPUC/views.py".
### Methods/Classes
* `ResearcherSearchList` is one of the most important and largest classes. This class is used by React files and `api.js` to display the list of search results in the contract search tool.
> `get_queryset()` is essentially the main method and encapsulates all other methods in the class. It returns a QuerySet object, using the filter constructed from `build_filter()` method
> `build_filter()` is used to strip and parse the search query as it was typed in the search bar
## models.py
* `models.py` defines the database object classes for the site.
* **Location** is primarily a reference object used to tie together other relevant objects (Contracts, Sentences)
* **Question** is used for entries on the FAQ page
* ****

