## Usage

Create an app:

    $ rails new example
    $ cd example
    $ git commit

Generate a provisioning script for your app:

    $ firefox https://provisioning.sh

Execute the script:

    $ curl "https://provisioning.sh?uuid=5a05c042-0a3a-4d75-9901-4e9f5a6d3631" | bash

Deploy your app:

    $ git push dokku

## Alternative client

Installation:

    $ sudo curl "https://get.provisioning.sh" > /usr/local/bin/provisioning.sh
    $ sudo chmod +x /usr/local/bin/provisioning.sh

Usage:

    $ provisioning.sh uuid=5a05c042-0a3a-4d75-9901-4e9f5a6d3631 | bash

## Alternative gem

Installation:

    $ gem install provisioning

Usage:

    $ curl "https://provisioning.sh/config.json?uuid=5a05c042-0a3a-4d75-9901-4e9f5a6d3631" > config.json
    $ provision config.json
