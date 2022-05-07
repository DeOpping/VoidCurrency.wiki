# config.yml
<details>
  <summary>config.yml</summary>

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
</details>

# messages.yml
<details>
  <summary>messages.yml</summary>

```yml
# VoidCurrency
# Developed by Mantice

# MiniMessage help:
# https://docs.adventure.kyori.net/minimessage/format.html

# Multiple lines for each message supported (except for the prefix)!
# Example:
# no-permission:
#   - '<red>You don''t have permission for this!'
#   - '<red>Contact staff if you think you should!'

prefix: "<bold><blue>VC <dark_gray>|<reset>"

no-permission: "{PREFIX} <red>No permission!"

invalid-player: "{PREFIX} <red>Invalid player!"

invalid-currency: "{PREFIX} {CURRENCY} <red>is not a defined!"

give: "{PREFIX} <green>You gave <white>{PLAYER} <green>{AMOUNT}x {CURRENCY}!"
take: "{PREFIX} <green>You took {AMOUNT}x {CURRENCY} from <white>{PLAYER}<green>!"
set: "{PREFIX} <green>You set <white>{PLAYER}'s <green>{CURRENCY} to {AMOUNT}!"

given: "{PREFIX} <green>+ {AMOUNT}x {CURRENCY}"
taken: "{PREFIX} <red>- {AMOUNT}x {CURRENCY}"
set-to: "{PREFIX} <green>{CURRENCY} set to {AMOUNT}"

balance:
  self:
    - "<bold>Balance:"
    - "<dark_gray>| <reset>Money: <green>$%vault_eco_balance_fixed%"
    - "<dark_gray>| <reset>Tokens: <yellow>%voidcurrency_balance_token_fixed%"
  other:
    - "<bold>{PLAYER}'s Balance:"
    - "<dark_gray>| <reset>Money: <green>$%vault_eco_balance_fixed%"
    - "<dark_gray>| <reset>Tokens: <yellow>%voidcurrency_balance_token_fixed%"
```
</details>

# permissions.yml
<details>
  <summary>permissions.yml</summary>

```yml
# VoidCurrency
# Developed by Mantice

reload: voidcurrency.reload

give: voidcurrency.give
take: voidcurrency.take
set: voidcurrency.set

balance: voidcurrency.balance
balance-other: voidcurrency.balance.other

# Use {CURRENCY} in the permission to allow per-currency permissions!
pay: voidcurrency.pay.{CURRENCY}
```
</details>

# currency.yml
<details>
  <summary>currency.yml</summary>

```yml
# VoidCurrency
# Developed by Mantice

# Set any maximum to 0 to disable it!
# Java limitations still apply to maximum amounts!

currencies:
  'tokens':
    name: Tokens
    symbol: "⛀"
    balance:
      starting: 100
      minimum: 0
      maximum: 0
    pay:
      minimum: 0
      maximum: 0
      allow-decimals: true
```
</details>