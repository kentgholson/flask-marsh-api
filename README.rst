The Flask Marsh API
#################

.. _description:

The Flask Marsh API -- Build REST API for Flask_ using Marshmallow_.

Has builded support for SQLAlchemy_, Peewee_ ORM and Pymongo_.

Example "Hello User" with the Flask-marsh-api:

.. code-block:: python

    from flask-marsh-api import Api, Resource


    # flask-marsh-api.Api is subclass of Flask.Blueprint
    api = Api('My awesome API', __name__, url_prefix='/api/v1')

    # flask-marsh-api.Resource is subclass of Flask.views.View
    @api.connect
    class HelloResource(Resource):

        def get(self, resource=None):
            return 'Hello World!'


    # Register with your application
    from your_project import app

    app.register_blueprint(api)

    if __name__ == '__main__':
        app.run()


Run the application and open http://localhost:5000/api/v1/ in your browser.


.. _contents:

.. contents::

Requirements
=============

- python 2.7+,3.4+

.. _installation:

Installation
=============

**flask-marsh-api** should be installed using pip: ::

    pip install flask-marsh-api

.. _usage:

Usage
=====

Docs in progress. Would like to help? Create a PR.


.. _bugtracker:

Bug tracker
===========

If you have any suggestions, bug reports or
annoyances please report them to the issue tracker
at https://github.com/kentgholson/flask-marsh-api/issues

.. _contributing:

Contributing
============

Development of The flask-marsh-api happens at: https://github.com/kentgholson/flask-marsh-api


Contributors
=============

* `Kent Gholson <https://github.com/kentgholson>`_

.. _license:

License
========

Licensed under a MIT license (See LICENSE)
