## Prerequisite
- MariaDB >= 10.2

- Install [ruby](https://www.ruby-lang.org/en/documentation/installation/). It doesn't matter what the version is, but I recommend to install the latest version.
- Install [bundler](https://bundler.io/)

## Guide
- In `scripts/db` directory, executes the command (`bundle install`)
- create a file named `config.yml` in `db/db` directory
  + check the below configuration example.
```
default: &default
  adapter: mysql2
  encoding: utf8mb4
  pool: 5
  host: localhost

development:
  <<: *default
  database: gruut_development
  username: <MySQL username>
  password: <MySQL password>
  socket: <mysql socket file>(Example: /tmp/mysql.sock)
```

- After that, run the command `rake db:create` in order to create the database.
  + make sure that `mysqld` is running before executing the command.
- move the directory from `db/db` to `db/db/migrate` and run the command `rake db:migrate`