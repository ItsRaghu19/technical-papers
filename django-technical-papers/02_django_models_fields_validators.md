# Django Models, Fields, Validators, and Python Modules

## 1. Introduction

A Django model is a Python class that describes data stored in a database. Django uses model definitions to understand the structure of database tables and provides an Object-Relational Mapper (ORM) to create, retrieve, update, and delete records.

This paper covers model relationships, `on_delete`, common model fields, validators, and the difference between a Python module and a Python class.

## 2. What is a Django model?

A model is a Python class that inherits from `django.db.models.Model`.

Example:

```python
from django.db import models


class Match(models.Model):
    season = models.IntegerField()
    city = models.CharField(max_length=100, null=True, blank=True)
    date = models.DateField()
    team1 = models.CharField(max_length=100)
    team2 = models.CharField(max_length=100)
```

In this example:

- `Match` is a Python class and a Django model.
- `models.Model` is the base model class supplied by Django.
- `IntegerField`, `CharField`, and `DateField` are Django model field classes.
- Each field describes a column and its database-related behavior.

Django can use this model definition to generate a database migration.

## 3. Model relationships and `on_delete`

Django supports relationships between models, including:

- `ForeignKey`: many-to-one relationship.
- `OneToOneField`: one-to-one relationship.
- `ManyToManyField`: many-to-many relationship.

A `ForeignKey` points from one model to another. The `on_delete` argument tells Django what should happen to referencing model objects when the referenced object is deleted through Django's ORM.

### 3.1 What is `on_delete=models.CASCADE`?

`CASCADE` means that when the referenced object is deleted, Django's deletion collector also deletes objects that reference it through that relationship.

Example:

```python
class Team(models.Model):
    name = models.CharField(max_length=100)


class Player(models.Model):
    name = models.CharField(max_length=100)
    team = models.ForeignKey(
        Team,
        on_delete=models.CASCADE
    )
```

If a `Team` object is deleted through Django, its related `Player` objects are also collected for deletion.

Use `CASCADE` only when the dependent records should not exist without the parent. For example, deleting a parent record might reasonably delete child records that have no independent meaning.

### 3.2 Other `on_delete` options

| Option | Behavior |
|---|---|
| `CASCADE` | Delete related objects that reference the deleted object |
| `PROTECT` | Prevent deletion by raising `ProtectedError` when protected related objects exist |
| `RESTRICT` | Prevent deletion by raising `RestrictedError`, subject to Django's documented cascade/restriction rules |
| `SET_NULL` | Set the foreign-key field to `NULL`; the field must allow `null=True` |
| `SET_DEFAULT` | Set the field to its default value; a default must be configured |
| `SET(value)` | Set the field to a specified value or callable result |
| `DO_NOTHING` | Take no action; the database may reject the deletion if a constraint is violated |

`on_delete` is a Django ORM behavior. Do not assume that `models.CASCADE` means Django always creates an SQL `ON DELETE CASCADE` constraint in the database. Django's documented behavior is implemented by its deletion collector.

## 4. Understanding Django model fields

A model field defines the type of data stored for an attribute and controls how Django interacts with that value.

Fields also provide metadata used by forms, validation, database schema generation, and the ORM.

### 4.1 Common field types

| Field | Typical use |
|---|---|
| `AutoField` | Integer primary key that increments automatically |
| `BigAutoField` | Larger integer auto-incrementing primary key |
| `IntegerField` | Whole numbers |
| `BigIntegerField` | Large whole numbers |
| `SmallIntegerField` | Smaller-range whole numbers |
| `PositiveIntegerField` | Non-negative integer values within its range |
| `FloatField` | Floating-point numbers |
| `DecimalField` | Fixed-precision decimal values, useful for exact decimal quantities |
| `CharField` | Short strings; requires `max_length` |
| `TextField` | Longer text |
| `DateField` | Calendar date |
| `DateTimeField` | Date and time |
| `TimeField` | Time of day |
| `BooleanField` | `True` or `False` |
| `EmailField` | Email-address-shaped text with field validation |
| `URLField` | URL-shaped text with field validation |
| `SlugField` | Slug-style text, often used in URLs |
| `FileField` | Uploaded file reference |
| `ImageField` | Uploaded image reference; requires Pillow |
| `JSONField` | JSON-compatible data |
| `UUIDField` | UUID values |
| `ForeignKey` | Many-to-one relationship |
| `OneToOneField` | One-to-one relationship |
| `ManyToManyField` | Many-to-many relationship |

The exact set of fields and behavior can depend on the Django version and database backend.

### 4.2 Common field options

| Option | Meaning |
|---|---|
| `primary_key=True` | Makes this field the model's primary key |
| `unique=True` | Requires values to be unique |
| `null=True` | Allows the database column to store SQL `NULL` |
| `blank=True` | Allows the field to be empty during Django form/model validation |
| `default=value` | Supplies a default value |
| `db_index=True` | Requests a database index |
| `choices=...` | Limits the expected values to a defined set in Django's validation/form behavior |
| `verbose_name=...` | Human-readable field label |
| `help_text=...` | Extra explanatory text for forms and admin |
| `related_name=...` | Sets the reverse relationship name |
| `on_delete=...` | Defines Django's behavior when a referenced object is deleted |

#### `null` versus `blank`

These two options are often confused:

- `null` is primarily a database-storage option.
- `blank` is a validation/form option.

For a string field, Django conventionally recommends avoiding `null=True` in most cases because it can create two representations of “no data”: an empty string and SQL `NULL`. A common optional string field is therefore:

```python
city = models.CharField(max_length=100, blank=True)
```

For a date or numeric field where the database should store no value, `null=True` may be appropriate. If forms should also allow the field to be omitted, use `blank=True` as well.

## 5. What are validators?

A validator is a callable that checks a value and raises `ValidationError` if the value does not satisfy a rule.

Validators are useful when a field needs a rule beyond its basic data type.

Example:

```python
from django.core.validators import MinValueValidator
from django.db import models


class Match(models.Model):
    season = models.IntegerField(
        validators=[MinValueValidator(2008)]
    )
```

This validator rejects a value below 2008 when validation is run.

### 5.1 Common built-in validators

| Validator | Purpose |
|---|---|
| `MinValueValidator` | Requires a value to be at least a minimum |
| `MaxValueValidator` | Requires a value to be no greater than a maximum |
| `MinLengthValidator` | Requires a minimum string length |
| `MaxLengthValidator` | Requires a maximum string length |
| `RegexValidator` | Requires a value to match a regular expression |
| `EmailValidator` | Checks whether a value has a valid email-address form |
| `URLValidator` | Checks whether a value has a valid URL form |
| `validate_slug` | Checks slug-style text |
| `validate_unicode_slug` | Checks Unicode slug-style text |
| `validate_comma_separated_integer_list` | Checks a comma-separated list of integers |
| `FileExtensionValidator` | Checks a file's extension against allowed extensions |

A validator checks a value; it does not automatically transform the value into a different value.

### 5.2 When are validators executed?

A common beginner misunderstanding is that defining a validator means every call to `save()` automatically runs it.

Model field validators are normally run as part of model validation, for example through `full_clean()`, and by forms/model forms during their validation process. Calling `Model.save()` directly does not automatically call `full_clean()`.

Example:

```python
match = Match(season=2000)
match.full_clean()  # Raises ValidationError if the validator rejects the season.
```

Database constraints such as `unique=True` and check constraints serve a different purpose: they can enforce rules at the database level. For important integrity rules, understand whether validation alone is sufficient or whether a database constraint is also needed.

## 6. Python module versus Python class

These terms describe different levels of Python organization.

### 6.1 What is a Python module?

A module is a Python file that can contain variables, functions, classes, and executable statements.

For example, `models.py` is a Python module.

```text
ipl/
    __init__.py
    models.py
    views.py
    serializers.py
```

The module can be imported:

```python
from ipl.models import Match
```

Here:

- `ipl` is a Python package.
- `models` is a module inside that package.
- `Match` is a class defined inside that module.

### 6.2 What is a Python class?

A class is a blueprint for creating objects. It groups data and behavior together.

```python
class Match:
    def __init__(self, season):
        self.season = season
```

`Match` is the class. An instance is created by calling it:

```python
match = Match(2024)
```

`match` is an object (an instance) of the `Match` class.

### 6.3 Comparison

| Python module | Python class |
|---|---|
| Usually a `.py` file | A definition created with `class` |
| Organizes Python code | Defines the structure and behavior of objects |
| Imported using module paths | Used to create instances or access class attributes |
| Example: `ipl.models` | Example: `Match` |

In a Django application, `models.py` is a module and `Match` is a model class defined inside it.

## 7. References:

- [Django 4.0 model field reference](https://docs.djangoproject.com/en/4.0/ref/models/fields/)
- [Django 4.0 validators reference](https://docs.djangoproject.com/en/4.0/ref/validators/)
- [Django 4.0 model instances and validation](https://docs.djangoproject.com/en/4.0/ref/models/instances/)
- [Python tutorial: modules](https://docs.python.org/3/tutorial/modules.html)
- [Python tutorial: classes](https://docs.python.org/3/tutorial/classes.html)
