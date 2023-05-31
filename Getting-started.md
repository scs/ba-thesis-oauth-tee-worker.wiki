# Demo

* To compile worker: 

```bash
COMPOSE_DOCKER_CLI_BUILD=1 DOCKER_BUILDKIT=1 docker compose -f <(envsubst < docker-compose.yml) -f <(envsubst < demo-indirect-invocation.yml) build --build-arg WORKER_MODE_ARG=offchain-worker
```
* To Run

```bash
docker-compose -f <(envsubst < docker-compose.yml) -f <(envsubst < demo-indirect-invocation.yml) up --exit-code-from demo-indirect-invocation
```

* Necessary environment variables from [here](https://api.portal.trustedservices.intel.com/developer):
   * `export IAS_EPID_SPID=...`
   * `export IAS_EPID_KEY=...`

* After a day of trying to make the [demo_indirect_invocation](https://github.com/integritee-network/worker/blob/master/cli/demo_indirect_invocation.sh) run, without success, the demo was left behind. The error I ran into was some sort of synchronisation issue between the worker and the node:
```bash
[>] Register the TCB info (send the extrinsic)
[2023-05-23T16:22:12Z WARN  substrate_api_client::rpc::ws_client] Expected subscription, but received an id response instead: Object {"error": Object {"code": Number(1010), "data": String("Inability to pay some fees (e.g. account balance too low)"), "message": String("Invalid Transaction")}, "id": String("1"), "jsonrpc": String("2.0")}
``` 
* Next step I'm trying to insert my own logic into the execution environment.

# Custom logic in execution environment

## Hello World!
I made a [commit](https://github.com/scs/ba-thesis-oauth-tee-worker/commit/a3a5da9147761294ee4815c9bc437e37f0efa3e3) to run a simple hello world in the enclave. After re-adding the verification logic back the "low funds" error was somehow resolved. I don't really know why it was catching it in the first place.

In this [commit](https://github.com/scs/ba-thesis-oauth-tee-worker/commit/2e70000dce690bfcc9d097cb9045993bf0ff98d2), I made a very bare-bones tcp echo server which can handle multiple connections.

## OAuth server

### OAuth2 Library
We have decided to try and get the [OAuth2](https://docs.rs/oauth2/latest/oauth2/) library to compile on the enclave. This means forking it and adjusting the dependancies to only use sgx compatible libraries (mostly picked from [MesaLock-Linux](https://github.com/mesalock-linux). This fork can be found [here](https://github.com/TitusVM/oauth2-rs-sgx).


