# Mercury

This folder contains the manifests for the Mercury service, which collects
metrics about the Discord server. The source can be found at
[owl-corp/mercury](https://github.com/owl-corp/mercury).

## Deployment

Apply the manifests from this directory:

```bash
kubectl apply -f secrets.yaml -f configmap.yaml -f deployment.yaml
```

## Configuration

`configmap.yaml` holds `config.toml`, based on the one in the Mercury
repository. Restart the deployment after changing it.

## Database

Mercury stores its data in the `metricity` database, connecting as the
`metricity` PostgreSQL user.

## Secrets
A single secret of name `mercury-env` is used with the following values:

| Environment  | Description                        |
|--------------|------------------------------------|
| BOT_TOKEN    | The Discord bot token to run under |
| DATABASE_URI | Database URI to save the states to |
