# Installing the dependencies

django-ldapdb takes care of installing the following dependencies for you:

1. ``slap`` and ``ldap-utils``

2. ``python-ldap``

# Installing django-ldapdb

You have 2 options installing django-ldapdb: You can install it using pip or get the most bleeding edge version directly from github.

## Installing using pip
    sudo pip install django-ldapdb

## Installing directly from github using git

    git clone git@github.com:django-ldapdb/django-ldapdb.git
    cd django-ldapdb
    sudo make install

## Checking installation (optional)
    make test

## Running the automated test suite
    make testall