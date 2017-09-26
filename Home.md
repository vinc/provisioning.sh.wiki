## Landing page

Simplified form:

- App domain
- Services: mongodb, postresql, redis
- Providers:
  - Platform: dokku (1x1GB server), flynn (3x2GB servers)
  - Cloud: aws, digitalocean (link to credentials page)

Provision:

```bash
$ export DIGITALOCEAN_TOKEN=xxxx # or AWS
$ curl -Ls https://provisioning.sh?uuid=xxxx | bash
```