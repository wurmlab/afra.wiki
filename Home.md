## Setup

### NOTE

This is super experimental stuff. The `master` branch may work or it may not. And the instructions here may apply or may not. If you are super keen to see what's cooking, get in touch.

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