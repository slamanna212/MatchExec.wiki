# Getting started

# Discord Setup
include assets for their bot
## Recommended Channel Setup

# Running the app

## Docker (Recomended)

```
docker run -d \
  --name MatchExec \
  -p 3000:3000 \
  -e TZ=UTC \
  -v $(pwd)/app_data:/app/app_data \
  -v $(pwd)/uploads:/app/public/uploads \
  ghcr.io/slamanna212/matchexec:latest
```
There is also a `docker-compose.yml` file in the repo that can be used. 

### Unraid App Store

Coming Soon - https://forums.unraid.net/topic/57181-docker-faq/#comment-566084

### TrueNAS Version

After Unraid, will do this https://apps.truenas.com/getting-started/contributing-to-apps/

