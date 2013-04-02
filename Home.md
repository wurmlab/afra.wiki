## Setup

### Clone

    $ git clone --recursive https://github.com/yeban/afra.git

### Dependencies

* Ruby 2.0
* Sqlite 3

... for the rest

    $ bundle install

### Importing annotations

    $ ruby -I lib -r afra -e 'p Afra.new.import("./data/gff/Si_gnF_scaffold02694.gff")'

### Run

    $ rackup -I lib