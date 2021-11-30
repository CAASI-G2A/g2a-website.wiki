# Overview
The code for G2A is quite complex, and consists of several (somewhat disjointed) parts. Roughly speaking, there are three main parts:
*  Python Code: Responsible for much of backend processing, database storage, etc.
* React: Responsible for frontend
* Vanilla JavaScript: Creates interactions between React and Python, namely in the `api.js` file

# Python
## Views.py
`views.py` is most interacted with and contains many functions that access the database and modify data elements on the site. It is located in "PPUC/PxPUC/views.py".
### Methods

