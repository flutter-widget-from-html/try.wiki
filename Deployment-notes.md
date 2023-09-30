# Backend

## GitHub App

1. Create a new OAuth app at https://github.com/settings/applications/new
    - Enter `https://stable.api.fwfh.dev/github_oauth_authorized` as the callback URL
2. The current client id is [92386fbfa544eb747553](https://github.com/settings/applications/2336623)

## Railway

This repo uses https://railway.app to build and deploy https://stable.api.fwfh.dev.

Most of the configuration has been prepared in [#5](https://github.com/flutter-widget-from-html/try/pull/5/) but manual steps are still required in Railway's Dashboard:

1. Create a Redis service
    - Use Docker Image `redis:alpine`
    - Attach a volume to `/data` for data persistence
2. Create a new service, connect to this repo
    - Immediately after creation, the service will fail to deploy -- this is expected
3. Update settings
    - Set name `api-stable`
    - Change `Root Directory` to `/pkgs/dart_services`
    - Add variables `PK_GITHUB_OAUTH_CLIENT_ID` and `PK_GITHUB_OAUTH_CLIENT_SECRET`
    - Add variable `K_GITHUB_OAUTH_AUTH_RETURN_URL=https://stable.api.fwfh.dev/github_oauth_authorized`
    - Add variable `K_GITHUB_OAUTH_RETURN_TO_APP_URL=https://try.fwfh.dev`
    - Add variable `PORT=80`
    - Add variable `REDIS_URL=redis://redis.railway.internal:6379`
    - Re-deploy

# Frontend

## Firebase Hosting

This repo uses Cloud Build to build `pkgs/dart_pad` and publish to https://try.fwfh.dev via Firebase Hosting.

Prepare `frontend.yml`.

```yaml
# gcloud builds triggers export firebase-hosting --destination=frontend.yaml
createTime: '2023-09-28T19:04:00.147527869Z'
description: Deploy https://try.fwfh.dev via Firebase hosting
filename: .cloud_build/dart_pad.yaml
github:
  name: try
  owner: flutter-widget-from-html
  push:
    branch: ^(main|frontend/.*|release/.*)$
id: 4d39a907-f122-4288-b109-3084759b1f8e
includeBuildLogs: INCLUDE_BUILD_LOGS_WITH_STATUS
name: firebase-hosting
resourceName: projects/fwfh-dev/locations/global/triggers/4d39a907-f122-4288-b109-3084759b1f8e
```

Then import into GCP.

```bash
gcloud builds triggers import --source=frontend.yml
```

## Railway

Setting up a frontend in Railway makes it easier to preview PR.

Most of the configuration has been prepared in [#8](https://github.com/flutter-widget-from-html/try/pull/8/) but manual steps are still required in Railway's Dashboard:

1. Create a new service, connect to this repo
1. Update settings
    - Set name `frontend`
    - Change `Root Directory` to `/pkgs/dart_pad`
    - Add variables `API_STABLE_PORT=${{api-stable.PORT}}`
    - Add variable `PORT=80`
    - Re-deploy
