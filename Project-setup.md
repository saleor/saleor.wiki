1. Clone
1. run ``./setup.py develop``
1. develop

## Convenience utils 
There is a shortcut to ``python manage.py`` command. Just use ``saleor``.

## Code quality
### HTML 5
To enable warnings about invalid html5 in development server install ``tidy`` in version that can deal with html 5 from [here](https://github.com/w3c/tidy-html5#building-the-tidy-command-line-tool) and set ``WARN_ABOUT_INVALID_HTML5_OUTPUT=True`` in settings. It will print warnings in your ``runserver`` console.
### Python code
We follow [PEP8](http://www.python.org/dev/peps/pep-0008/). We use [pylint](http://www.pylint.org/) and [django-lint](https://github.com/lamby/django-lint) for static code analysis. To run the analysis type ``./setup.py lint`` or simply ``./lint.py``. For this to work you will need to install extra requirements: ``pip install -e .[lint]``. Make sure you use ``pip >= 1.2``.
### Python tests
To run tests use ``./setup.py test``. If you want access to more nose features like checking code coverage during tests run ``./setup.py nosetests``, you will need to manually install nose for this though(``pip install nose``).


