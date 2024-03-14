# Configuration

## meilisearch
wanderer requires the `MEILI_MASTER_KEY`environment variable to be set. Ensure that you change it to a unique secure value before deploying wanderer in a production environment. For the first start of wanderer, the `MEILI_HTTP_PAYLOAD_SIZE_LIMIT` must be set to at least `150 Mb` so that the [bootstrapping operation](https://github.com/Flomp/wanderer/wiki/Installation#bootstrapping) can complete successfully.

meilisearch comes with a wide variety of other options that you can configure at launch. Head over to their [documentation](https://www.meilisearch.com/docs/learn/configuration/instance_options) to learn more.

## PocketBase
wanderer requires the `MEILI_MASTER_KEY` environment variable to be set. It must be the same value that was used in the meilisearch service. To establish communication the `MEILI_URL` environment variable must also be set. This is the URL under which meilisearch is reachable from within PocketBase. It can be either a public URL or one within the docker network if you deployed wanderer via docker.

## Web
The frontend service requires three variables. The `MEILI_URL` variable is equivalent to the one in the PocketBase service. The `PUBLIC_POCKETBASE_URL` variable enables the frontend to establish communication with the PocketBase service. Thus, it must be set to the URL under which PocketBase is reachable from within the frontend service. Lastly, the `ORIGIN` environment variable must be set to the public IP or hostname including the port that wanderer is reachable at. This prevents CORS errors from occurring.

