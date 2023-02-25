## Prerequisites

- Tunnel secret key

## Install

Using homebrew,

```shell
➜ brew tap amalshaji/taps
➜ brew install beaver
```

Or you can download the binary from the [releases page](https://github.com/amalshaji/beaver/releases)

Once the client is installed, run the following: 

```shell
➜ beaver config --init
```

This creates a basic config at `$HOME/.beaver/beaver_client.yaml`,

```yaml
target: 
secretkey: 
tunnels:
  - name: tunnel-1
    subdomain: subdomain-1
    port: 8000
```

Edit the config file and update the `target` and `secretkey` variables. Ensure the target is in the format `wss://example.com`; replace example.com with your tunnel server domain.

## Creating tunnels

To run all the services listed in the config file (under the `tunnels` key), run the following command:

```shell
➜ beaver start --all
```

If you want to create tunnels for only some services, pass the names as arguments to the start command like so,

```shell
➜ beaver start tunnel-1 tunnel-2 
```

If you want to tunnel a custom port, 

```shell
➜ beaver http 9999 # This will create a tunnel to port 9999 using a random subdomain

➜ beaver http 9999 --subdomain tunnel-9999 # or you can assign a custom subdomain (eg: tunnel-9999.example.com)
```

For more, try `beaver --help`
