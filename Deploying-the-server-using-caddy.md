## Prerequisites

- Virtual Machine
- Docker

Caddy SSL certificates are issued by Let's Encrypt, and wildcard certificates are issued by doing a [DNS-01 challenge](https://letsencrypt.org/docs/faq/#does-let-s-encrypt-issue-wildcard-certificates). Depending on your DNS provider, you must [manually compile caddy](https://github.com/caddyserver/xcaddy) with the DNS plugin. Find all the supported DNS plugins [here](https://caddyserver.com/docs/modules/). 

The rest of the tutorial will use caddy compiled witHowever, compilingudflare plugin. Compiling caddy in the VM could hit resource limits (If you have a small VM), so you should compile it locally and `scp` it into your VM. 

```shell
GOOS=linux GOARCH=amd64 xcaddy build --with https://github.com/caddy-dns/cloudflare
```

Next, you need to create a new [cloudflare API token](https://dash.cloudflare.com/profile/api-tokens). Make sure you provide `Zone.DNS read` and `Zone.DNS write` permissions. 

Next, grab the public ipv4 address and create DNS entries for `example.com` and `*.example.com`

```
example.com   A <your-ip>
*.example.com A <your-ip>
```

## Deploy config

You need the following files to deploy the beaver server

- beaver_server.yaml

  ```yaml
  host : 0.0.0.0                  # Address to bind the HTTP server
  port : 8080                     # Port to bind the HTTP server
  domain: example.com             # Domain on which the server will be running (eg: tunnel.example.com)            
  secure: true                    # Whether the server runs under https
  timeout : 3000                  # Time to wait before acquiring a WS connection to forward the request (milliseconds)
  idletimeout : 60000             # Time to wait before closing idle connection when there is enough idle connections (milliseconds)
  ```

- docker-compose.yaml

  ```yaml
  services:
    beaver:
      image: amalshaji/beaver:0.0.1
      volumes:
        - ./beaver_server.yaml:/app/config/beaver_server.yaml
        - ./data:/app/data/
      ports:
        - 8080:8080
      restart: unless-stopped
  ```

  Ensure you pin the docker image to the version you want (and do not use the `latest` tag). 

  The server has two volumes
  
  - `/app/config/` to read the config file. You can map your local config file to `/app/config/beaver_server.yaml`
  - `/app/data/` is where the badger database files exist. You need to map this to a local folder if you don't want to lose data on restart 

- Caddyfile

  ```
  *.example.com {
	  tls {
        	  dns cloudflare "<your-cf-api-token>"
	  }
	  reverse_proxy :8080
  }

  example.com {
	  tls {
        	  dns cloudflare "your-cf-api-token"
	  }
          reverse_proxy :8080
  }
  ```

## Createsuperuser

To access the admin dashboard, you need to create a superuser. 

```shell
docker run -it -v $PWD/data:/app/ amalshaji/beaver:0.0.1 createsuperuser
```

This will take you through the prompt to create the superuser.

## Start the servers

Once the above steps are complete, you are ready to start your server.

Run the beaver server

```shell
docker compose up -d
```

Once the service is running, start the caddy reverse proxy

```shell
./caddy start
```

The first run will take some time, as caddy needs to issue SSL certificates. After that, the certificates will be cached, and subsequent `caddy start`s will be faster. Once the certificates are issued (track the logs), navigate to https://example.com to access the admin dashboard. 

Login using the superuser credentials created in the previous step and create a new tunnel user. Once the user is created, copy the secret key. We need the key to use the beaver client. 

## Using the client 

Download the client binary from the [releases page](https://github.com/amalshaji/beaver/releases)

Create the beaver client config file at `~/.beaver/beaver_client.yaml`

```yaml
target: wss://example.com           # Endpoint to connect to
secretkey: <your-tunnel-secret-key> # secret key that must match the value set in servers configuration
tunnels:
  - name: tp1                       # Tunnel name
    subdomain: test-subdomain-1     # Subdomain to create the tunnel connection at (optional)
    port: 8000                      # Local server port
  - name: tp2
    subdomain: test-subdomain-1
    port: 9000
```

Start the client,

```shell
➜ ./beaver start --all
2023/02/19 13:53:41 Creating tunnel connection for :9000
2023/02/19 13:53:41 Creating tunnel connection for :8000
2023/02/19 13:53:41 Tunnel connected https://test-subdomain-2.example.com -> http://localhost:9000
2023/02/19 13:53:41 Tunnel connected https://test-subdomain-1.example.com -> http://localhost:8000
```

This will start all the services listed in the client config file. 

🥳 🥳 You have now successfully setup your tunnel