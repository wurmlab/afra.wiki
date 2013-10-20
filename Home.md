## Setup

### Clone

    $ git clone https://github.com/yeban/afra.git

### Dependencies

* Ruby 2.0
* Perl 5
* Node & npm (I am using 0.10.5 & 1.3.5 respectively)
* Postgres   (I am using [Postgres.app](http://postgresapp.com/))

... for the rest

    $ cd afra
    $ rake setup

### Logging

syslog, facility `local0` by default, is used for logging. In `/etc/syslog.conf` add

    local0.*            /var/log/afra.log

and restart syslogd.

### Importing annotations

    $ rake import

### Run

Copy `env.yml.example` and set `facebook_app_id` and `facebook_app_secret` and `session_secret` (this can be any string). 

    $ ruby -r ./app.rb -e 'app.run'

[1]: https://github.com/datamapper/dm-migrations/issues/25