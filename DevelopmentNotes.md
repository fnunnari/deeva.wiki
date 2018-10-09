# DeEvA Development Notes

Notes and docs about the develpment of the DeEvA platform.

## Generate UML graphs

How to create Entity-Relation Diagrams (ERD) from existing Django models.
Taken from: <https://stackoverflow.com/questions/6776592/django-model-graphic-representation-erd>

Install the django extensions:

```sh
pip install django-extensions
```

and graphviz:

```sh
pip install pygraphviz
```

Update the configuration `deeva/settings.py`:

```py
INSTALLED_APPS = (
    ...
    'django_extensions',
)
```

Now run:

```sh
python manage.py graph_models experiments questions news | dot -Tpdf > ../Docs/VotingPlatform-ERD.pdf
```

A script for this has been already prepared in the `VotingPlatform/Scripts` diretory.
