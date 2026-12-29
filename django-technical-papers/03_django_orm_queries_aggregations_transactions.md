# Django ORM, Queries, Aggregations, Migrations, and Transactions

## 1. Introduction

Django's Object-Relational Mapper (ORM) lets Python code interact with a relational database using model classes and QuerySets. Instead of writing SQL for every operation, a developer can use Python expressions that Django translates into database queries.

This paper covers using the ORM in the Django shell, inspecting generated SQL, aggregations, annotations, migrations, SQL transactions, and atomic transactions.

## 2. Using ORM queries in Django Shell

The Django shell is an interactive Python environment with the project's Django settings loaded. It is useful for testing model operations and ORM queries without writing a view.

Start the shell from the directory containing `manage.py`:

```bash
python manage.py shell
```

Import the model you want to query:

```python
from ipl.models import Match
```

Here, `Match` is a Django model class imported from the `ipl.models` Python module.

### 2.1 Create records

```python
match = Match(
    season=2024,
    city="Chennai",
    team1="Team A",
    team2="Team B",
    date="2024-04-01"
)

match.save()
```

For many model fields, `objects.create()` is a shorter way to create and save an object:

```python
match = Match.objects.create(
    season=2024,
    city="Chennai",
    team1="Team A",
    team2="Team B",
    date="2024-04-01"
)
```

Use values that match the actual fields and constraints in your project.

### 2.2 Retrieve records

Get all records:

```python
Match.objects.all()
```

Get the first record:

```python
Match.objects.first()
```

Get one record by primary key:

```python
Match.objects.get(pk=1)
```

`get()` expects exactly one matching record. It raises `DoesNotExist` if there is no match and `MultipleObjectsReturned` if more than one record matches.

### 2.3 Filter records

```python
Match.objects.filter(season=2024)
```

Filter using a field lookup:

```python
Match.objects.filter(season__gte=2020)
```

Common lookup suffixes include:

| Lookup | Meaning |
|---|---|
| `exact` | Exact match |
| `iexact` | Case-insensitive exact match |
| `contains` | Contains the supplied text |
| `icontains` | Case-insensitive contains |
| `gt` | Greater than |
| `gte` | Greater than or equal to |
| `lt` | Less than |
| `lte` | Less than or equal to |
| `in` | Value is in a supplied collection |
| `range` | Value is within a range |
| `isnull` | Checks for SQL `NULL` |

Examples:

```python
Match.objects.filter(city__icontains="hyd")
Match.objects.filter(season__in=[2022, 2023, 2024])
Match.objects.filter(city__isnull=True)
```

### 2.4 Exclude and order records

```python
Match.objects.exclude(season=2024)
Match.objects.order_by("date")
Match.objects.order_by("-date")
```

A minus sign before a field name means descending order.

### 2.5 Select specific fields

```python
Match.objects.values("season", "city")
```

`values()` returns dictionaries rather than model instances.

```python
Match.objects.values_list("season", flat=True)
```

`values_list()` returns tuples by default. `flat=True` returns a flat sequence when selecting one field.

### 2.6 Update and delete

Update matching rows:

```python
Match.objects.filter(season=2024).update(city="Bengaluru")
```

Delete matching rows:

```python
Match.objects.filter(season=2024).delete()
```

Be careful with bulk `update()` and `delete()` operations. They can affect many rows at once and do not behave exactly like calling `save()` or `delete()` on each object individually.

## 3. Turning an ORM Query into SQL

Django can show the SQL representation of a QuerySet through its `.query` attribute.

Example:

```python
queryset = Match.objects.filter(season=2024)

print(queryset.query)
```

This displays the SQL Django constructed for the QuerySet.

You can also inspect the SQL and parameters separately:

```python
sql, params = queryset.query.sql_with_params()

print(sql)
print(params)
```

This distinction matters because Django normally sends query parameters separately rather than inserting untrusted values into the SQL string. That is one reason to prefer ORM filtering over manually building SQL strings.

### 3.1 Important points about `.query`

- `.query` is useful for learning and debugging.
- It represents the query Django has constructed; it is not necessarily executed merely because it is printed.
- QuerySets are lazy: Django generally waits until the results are evaluated.
- The exact SQL depends on the database backend.
- Do not use the string representation of `.query` as a substitute for safe parameter handling.

To see actual database queries during development, Django's database connection query log can also be inspected, subject to debug configuration and the way the query is executed.

## 4. What are aggregations?

An aggregation calculates a summary value over a group of rows or over an entire QuerySet.

Examples include:

- Count of records
- Sum of values
- Average
- Minimum
- Maximum

Django provides aggregate functions through `django.db.models`.

Example:

```python
from django.db.models import Count

Match.objects.aggregate(total_matches=Count("id"))
```

The result is a dictionary, for example:

```python
{"total_matches": 1000}
```

The number above is illustrative; the actual result depends on the database.

Other common aggregate functions:

```python
from django.db.models import Avg, Max, Min, Sum

Match.objects.aggregate(
    earliest_season=Min("season"),
    latest_season=Max("season"),
    average_season=Avg("season"),
    season_total=Sum("season")
)
```

`aggregate()` returns a summary dictionary for the QuerySet as a whole, unless the query has been shaped in a way that changes the rows being aggregated.

## 5. What are annotations?

An annotation adds a calculated value to each object or group in a QuerySet. The calculated value is generally produced by the database as part of the query.

For example, suppose a `Team` model has a relationship to `Player`. You can annotate each team with the number of related players:

```python
from django.db.models import Count

teams = Team.objects.annotate(
    player_count=Count("player")
)
```

Each returned team object has an additional `player_count` attribute:

```python
for team in teams:
    print(team.name, team.player_count)
```

The annotation does not normally create a new database column. It adds a value to the query result.

### 5.1 `aggregate()` versus `annotate()`

| `aggregate()` | `annotate()` |
|---|---|
| Calculates summary values for the QuerySet | Adds calculated values to each returned object or group |
| Usually returns a dictionary | Returns a QuerySet |
| Often used for an overall total or average | Often used for per-object counts, sums, or other calculations |

### 5.2 Grouping with `values()` and `annotate()`

A common analytics pattern is to group rows by a field and calculate a summary for each group.

Example: count matches per season.

```python
from django.db.models import Count

matches_per_season = (
    Match.objects
    .values("season")
    .annotate(total_matches=Count("id"))
    .order_by("season")
)
```

Conceptually, this is similar to SQL:

```sql
SELECT season, COUNT(id) AS total_matches
FROM ipl_match
GROUP BY season
ORDER BY season;
```

The exact table name and generated SQL depend on your model and database configuration.

The order of `values()`, `annotate()`, and `filter()` can affect the query's meaning. When doing analytics, inspect the SQL and test the returned rows rather than assuming every ordering of ORM methods is equivalent.

## 6. What is a migration file?

A migration is a version-controlled description of a change to a Django application's database schema or data.

For example, when you add a field to a model, the Python model definition changes. The database table also needs to change. A migration records the operation Django should perform.

Typical workflow:

```bash
python manage.py makemigrations
python manage.py migrate
```

### 6.1 `makemigrations`

`makemigrations` compares the current model definitions with the migration history and creates migration files for detected changes.

Example migration operations can include:

- Creating a model/table
- Adding a field/column
- Removing a field/column
- Altering a field
- Adding or removing constraints
- Running a data migration

### 6.2 `migrate`

`migrate` applies unapplied migrations to the configured database.

Django records which migrations have been applied in the `django_migrations` table.

### 6.3 Why are migrations needed?

Migrations make database schema changes repeatable and trackable.

They help:

1. Keep the database schema aligned with model definitions.
2. Apply changes consistently across development, testing, and production environments.
3. Share schema changes with teammates through version control.
4. Track the order and dependencies of schema changes.
5. Perform controlled data transformations when needed.

A migration file is not the database itself. It is a Python file describing operations Django can apply to the database.

Useful commands:

```bash
python manage.py showmigrations
python manage.py sqlmigrate ipl 0001
python manage.py migrate
```

- `showmigrations` lists migrations and whether they have been applied.
- `sqlmigrate` displays the SQL Django plans to run for a migration.
- `migrate` applies migrations.

Review generated migrations before committing them, especially when changing important or populated tables.

## 7. What are SQL transactions?

A SQL transaction is a group of database operations treated as one logical unit of work.

The classic transaction properties are known as **ACID**:

| Property | Meaning |
|---|---|
| Atomicity | All operations in the transaction succeed together, or the transaction is rolled back |
| Consistency | A committed transaction preserves the database's defined rules and constraints |
| Isolation | Concurrent transactions are controlled so they do not interfere in unacceptable ways |
| Durability | Once committed, changes persist according to the database's durability guarantees |

Example scenario: transferring money between two accounts.

1. Subtract money from Account A.
2. Add money to Account B.

If the first operation succeeds but the second fails, the database must not be left with money removed from A and not added to B. Both operations should be part of one transaction.

Conceptual SQL:

```sql
BEGIN;

UPDATE account
SET balance = balance - 100
WHERE id = 1;

UPDATE account
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

If an error occurs before commit, the application can roll back the transaction:

```sql
ROLLBACK;
```

The exact transaction behavior, isolation levels, locking, and concurrency characteristics depend on the database system and its configuration.

## 8. What are atomic transactions in Django?

Django provides `transaction.atomic()` to group database operations into a transaction.

Import `transaction` from `django.db`:

```python
from django.db import transaction
```

### 8.1 Atomic block

```python
from django.db import transaction


with transaction.atomic():
    account_a.balance -= 100
    account_a.save()

    account_b.balance += 100
    account_b.save()
```

If an exception causes the atomic block to fail, Django rolls back the database changes made within that transaction. If the block completes successfully, Django commits the transaction, subject to any surrounding transaction.

The example demonstrates the transaction boundary; a real money-transfer operation should also handle concurrency, validate balances, and use appropriate database locking or update expressions.

### 8.2 Atomic decorator

You can also apply `atomic` as a decorator:

```python
from django.db import transaction


@transaction.atomic
def transfer_money(account_a, account_b, amount):
    account_a.balance -= amount
    account_a.save()

    account_b.balance += amount
    account_b.save()
```

The function's database operations run inside an atomic transaction.

### 8.3 Nested atomic blocks

Django supports nested `atomic()` blocks. On databases that support savepoints, an inner block normally uses a savepoint. This allows an inner operation to roll back to its savepoint while the outer transaction may continue, depending on how exceptions are handled.

### 8.4 Important transaction practices

- Keep transactions as short as practical.
- Do not catch and silently ignore database errors inside an atomic block if the transaction may have become broken.
- Catch database exceptions outside the relevant `atomic()` block when you need to handle a rollback cleanly.
- Remember that external actions such as sending an email are not rolled back when a database transaction rolls back.
- Use `transaction.on_commit()` for actions that should happen only after a successful commit, such as dispatching a task or sending a notification.
- Understand database isolation and locking when multiple requests can update the same records.

Example:

```python
from django.db import transaction


with transaction.atomic():
    order = Order.objects.create(...)
    transaction.on_commit(lambda: send_order_notification(order.id))
```

The callback is run after the transaction successfully commits. If the transaction rolls back, the callback is not run.

## 9. References:

- [Django 4.0 QuerySets](https://docs.djangoproject.com/en/4.0/ref/models/querysets/)
- [Django 4.0 aggregation](https://docs.djangoproject.com/en/4.0/topics/db/aggregation/)
- [Django 4.0 migrations](https://docs.djangoproject.com/en/4.0/topics/migrations/)
- [Django 4.0 transactions](https://docs.djangoproject.com/en/4.0/topics/db/transactions/)
- [Django 4.0 raw SQL](https://docs.djangoproject.com/en/4.0/topics/db/sql/)
- [PostgreSQL: transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
