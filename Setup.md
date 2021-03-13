To setup this application you need to have the following preinstalled on your system:
* [NodeJS/NPM](https://nodejs.org/en/) (12+)
* [Python](https://www.python.org/) (3.6+)

(optional, but recommended) Setup a virtual environment for the Python libraries:

```pip3 install virtualenv``` \
```virtualenv venv``` \
```./venv/Scripts/Activate```

Then navigate to the root directory of the project source code (ex: /g2a-website/PPUC) and install the necessary Python libraries:

```pip3 install -r requirements.txt``` (or ```pip install -r requirements.txt``` for Windows)

Next run the application setup code:

```python3 manage.py runscript -v3 setup_app```

Then change to the frontend code directory (ex: /g2a-website/PPUC/frontend) and install the necessary NodeJS modules:

```npm install```

Then build the React application assets with:

```npm run build```

**NOTE:** If you're modifying the React application you can use ```npm run watch``` to have the application be built after you make a change to a file instead of building manually each time

You can now change back to the main source code directory and start the backend/Django REST API with:

```python3 manage.py runserver```

Now navigate your browser to:

```http://127.0.0.1:8000/PxPUC```