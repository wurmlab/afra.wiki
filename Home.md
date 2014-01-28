## Setup

### Clone

    $ git clone https://github.com/yeban/afra.git

### Dependencies

* Ruby 2.0
* Perl 5
* Node & npm   (I am using 0.10.5 & 1.3.5 respectively)
* Postgres 9.3 (I am using [Postgres.app](http://postgresapp.com/))

... for the rest

    $ cd afra
    $ rake

### Prepare Postgres

    $ ruby -r ./app.rb -e 'App.migrate'

### Format GFF to JBrowse

    $ ruby -r ./app.rb -e 'App.gff2jbrowse

### Import annotations

    $ ruby -r ./app.rb -e 'App.register_features'

### Create Tasks

    $ ruby -r ./app.rb -e 'App.create_tasks'

### Run

Copy `env.yml.example` and set `facebook_app_id` and `facebook_app_secret` and `session_secret` (this can be any string). 

    $ ruby -r ./app.rb -e 'App.serve'