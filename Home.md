    $ firefox https://provisioning.sh

    $ rails new example
    $ cd example
    $ git commit
    $ curl "https://provisioning.sh?uuid=5a05c042-0a3a-4d75-9901-4e9f5a6d3631" | bash
    $ git push dokku

    $ sudo curl "https://get.provisioning.sh" > /usr/local/bin/provisioning.sh

    $ rails new example
    $ cd example
    $ git commit
    $ provisioning.sh uuid=5a05c042-0a3a-4d75-9901-4e9f5a6d3631 | bash
    $ git push dokku