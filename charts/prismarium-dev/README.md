# prismarium-dev

Dev deployment of Prismarium (`ghcr.io/prismarium/prismarium-server`) with OpenRouter for chat and extraction and a
local llama-swap for embeddings. It is specific to the forge cluster; for any other cluster use the
[`prismarium`](../prismarium/README.md) chart.

## This is a new chart, not an upgrade

`prismarium-dev` replaces `prisma-dev`. The application was renamed and read nothing from its old names, so the
configuration directory, the environment variables, the image and the secret all differ. An existing `prisma-dev`
release cannot be upgraded in place: stop it and install this one from a blank volume.

1. Stop the old deployment: `helm uninstall prisma-dev -n prisma`. The volume `prisma-dev-data` is kept (a chart
   volume is not deleted by uninstall unless the cluster's reclaim policy says so); delete it yourself once the new
   one works.
2. Create the new namespace and secret, with the keys named in `values.yaml` (`secretsName`):
   `kubectl create namespace prismarium` and `kubectl create secret generic prismarium-secrets -n prismarium
   --from-literal=OPENROUTER_API_KEY=... [--from-literal=ZOTERO_API_KEY=... --from-literal=ZOTERO_LIBRARY_ID=...]`.
3. Set a password hash (`prismarium auth hash-password`) and install:
   `helm install prismarium charts/prismarium-dev -n prismarium --set auth.passwordHash='...'`.

The new volume is empty: the vault, the indexes and the Zotero connection start from nothing. Nothing is migrated.

## Image

The image must be public for the cluster to pull it without a pull secret. `values.yaml` pins a version tag; bump
`image.tag` and run `helm upgrade` to move to a newer one.

## Host name

`ingress.host` is still `prisma.forge.internal`: it is a DNS record and a certificate on this cluster, not part of the
application. Change it together with the Pi-hole record.
