## Landing page

Simplified form:

- Platform domain
- App domain: may be the same as platform, www subdomain implied
- App name: derived from domain
- Services: mongodb, postresql, redis
- Providers:
  - Platform: dokku (1x1GB server), flynn (3x2GB servers)
  - Cloud: aws, digitalocean (link to credentials page)

Provision:

```bash
$ export DIGITALOCEAN_TOKEN=xxxx # or AWS
$ curl -Ls https://provisioning.sh?uuid=xxxx | bash
```