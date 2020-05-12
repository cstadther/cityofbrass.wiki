We can install [Minio](https://docs.min.io/docs/) to host an AWS s3 compatible storage system.

In your docker-compose.yml add the following:

```
...
  minio:
    image: minio/minio:latest
    volumes:
      - ./data:/data
    ports:
      - "9000:9000"
    environment:
      MINIO_ACCESS_KEY: <you create a key>
      MINIO_SECRET_KEY: <you create a secret>
    command: server /data
...
```

Next update the paperclip defaults in `./environments/<environment>.rb` to:

```
config.paperclip_defaults = {
    storage: :s3,
    s3_protocol: :http,
    s3_permissions: 'public',
    s3_region: 'us-east-1',
    s3_credentials: {
      bucket: ENV['FOG_DIRECTORY'],
      access_key_id: ENV['AWS_ACCESS_KEY_ID'],
      secret_access_key: ENV['AWS_SECRET_ACCESS_KEY'],
    },
    s3_host_name: 'localhost:9000',
    s3_options: {
      endpoint: "http://localhost:9000", # for aws-sdk
      force_path_style: true # for aws-sdk (required for minio)
    },
    url: ':s3_path_url',
    path: "/:class/:id.:style.:extension"
  }
```

```