**Since: v2.1**

Coins can be used to manage and store a currency's balance. This plugin will then take care of its storage. The storage can either be to file, or using SQL. When using 'file', balances are stored in 'Coins/storage/balances/{currency_id}/{player_uuid}.yml. (This also means you should not change the identifier of a currency.) When using SQL, additional settings (host, port, etc.) need to be configured at 'storage' at the top of currencies.yml.

An example for currencies.yml to store balances to files:
```yml
currencies:
  'vault_balance':
    economy: 'Vault'
    integration:
      enabled: true
      storage: 'file'
```

Another example for currencies.yml to store balances to SQL. Supported SQL engines are currently MySQL and MariaDB.
```yml
storage:
  sql:
    enabled: true
    url: 'jdbc:mysql://localhost:3306/coins'
    username: 'eli'
    password: 'p4ssw0rd'

currencies:
  'vault_balance':
    economy: 'Vault'
    integration:
      enabled: true
      storage: 'sql'
```