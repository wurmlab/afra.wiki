## Setup

### NOTE

This is super experimental stuff. The `master` branch may work or it may not. And the instructions here may apply or may not. If you are super keen to see what's cooking, get in touch.

### Clone

    $ git clone https://github.com/yeban/afra.git

### Dependencies

* Ruby 2.0
* Sqlite 3

... for the rest

    $ bundle install

### Importing annotations

    $ ruby -I lib -r afra -e 'p Afra.new.import_gff3("./data/gff/Si_gnF_scaffold02694.gff")'

NOTE: Importing annotations can take a lot of time depending on the size of the GFF3 file and your computer. The test GFF3 file (used above) with some 68k annotations takes around 15 minutes on my MacMini 2.37, 8GB DDR3 RAM, SSD HD.

### Run

    $ rackup -I lib

NOTE: Due to a [bug in DataMapper][1] migration fails the very first time it is run. So the first time Afra is run it will error out with a stack trace. Just launch Afra again and things will work just fine.

[1]: https://github.com/datamapper/dm-migrations/issues/25