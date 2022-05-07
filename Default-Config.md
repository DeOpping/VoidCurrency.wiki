```yml
# VoidCurrency
# Developed by Mantice

debug-mode: false

# Create aliases for the main plugin command!
# Requires server restart!
aliases:
  - voidcurrencies
  - vc
  - currency
  - currencies

storage:
  # SQLite or MySQL
  # Requires server restart to change storage settings!
  type: SQLite
  mysql:
    host: 0.0.0.0
    port: 3306
    database: voidcurrency
    username: username
    password: password
    pool: 10
```