# prismarium

[Prismarium](https://github.com/Prismarium/prismarium-server), a research workspace, as a single pod: the API, the web
UI and the vector index, with one volume for the vault and configuration.

Chat and knowledge-graph extraction go to OpenRouter. Embeddings come from an endpoint you provide (a llama.cpp server
or Ollama). For the forge cluster's own deployment, with its host name, certificate issuer and node ports, use
`prismarium-dev`.

## Install

1. Create the secret, with `OPENROUTER_API_KEY` and optionally `ZOTERO_API_KEY` and `ZOTERO_LIBRARY_ID`:
   `kubectl create secret generic prismarium-secrets --from-literal=OPENROUTER_API_KEY=...`
2. Make a password hash with `prismarium auth hash-password`.
3. Install, giving the embeddings endpoint and the hash:
   `helm install prismarium charts/prismarium --set retrieval.baseUrl=http://embeddings:8090 --set auth.passwordHash='...'`

The install fails with a message if `retrieval.baseUrl` is empty, or if `ingress.enabled` is set without
`ingress.host`.

## Defaults

- The service is `ClusterIP`, and the ingress is off. Set `ingress.enabled`, `ingress.host`, and optionally
  `ingress.className` and `ingress.tls` to publish it. The ingress host is added to the API's allowed origins.
- The image tag is the chart's `appVersion`. Set `image.tag` to pin another.
- The volume uses the cluster's default storage class unless `persistence.storageClassName` is set.
- `auth.mode` is `password`. An empty `auth.passwordHash` means nobody can log in.

## Image

The image must be pullable by the cluster. If the package is private, add a pull secret to the namespace's service
account.

## Upgrades

A chart upgrade rolls the pod when the configuration changes. The volume is kept.
