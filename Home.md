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
    $ ./setup.sh
    $ gem install bundler
    $ bundle install
    $ cd app
    $ npm install -g bower
    $ bower install

### Importing annotations

    $ bin/maker2jbrowse -o data/jb data/ev/Si_gnF_scaffold02694.gff
    $ bin/generate-names.pl -o data/jb

### Run

Copy `env.yml.example` and set `facebook_app_id` and `facebook_app_secret` and `session_secret` (this can be any string). 

    $ rackup -I lib

~~NOTE: Due to a [bug in DataMapper][1] migration fails the very first time it is run. So the first time Afra is run it will error out with a stack trace. Just launch Afra again and things will work just fine.~~

[1]: https://github.com/datamapper/dm-migrations/issues/25