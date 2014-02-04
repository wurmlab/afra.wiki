## Setup

### Ruby 2.0

TODO

### Perl 5

Shouldn't need to do anything.

### Node & npm   (I am using 0.10.5 & 1.3.5 respectively)

TODO

### Postgres 9.3

#### Mac

Use [Postgres.app](http://postgresapp.com/))

#### Linux (Debian)

    $ sudo aptitude install postgresql-9.3
    $ sudo -u postgres createuser --interactive # when asked, make role superuser
    $ sudo -u postgres createdb <name of the role used in previous step>


### Afra

    $ git clone https://github.com/yeban/afra.git
    $ cd afra
    $ rake
    $ ruby -r ./app.rb -e 'App.migrate'
    $ ruby -r ./app.rb -e 'App.gff2jbrowse
    $ ruby -r ./app.rb -e 'App.register_features'
    $ ruby -r ./app.rb -e 'App.create_tasks'

Copy `env.yml.example` and set `facebook_app_id` and `facebook_app_secret` and `session_secret` (this can be any string). 

    $ ruby -r ./app.rb -e 'App.serve'