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


