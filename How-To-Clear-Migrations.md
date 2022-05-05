To clean the migrations, do the following:

1. In a database-editor, empty the django-migrations table.
2. run 
```python manage.py migrate --fake```