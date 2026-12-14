# service-homeassistant

![license](https://img.shields.io/github/license/open-horizon-services/service-homeassistant) ![architecture](https://img.shields.io/badge/architecture-x86,_arm64-green) ![Contributors](https://img.shields.io/github/contributors/open-horizon-services/service-homeassistant.svg)

This is an Open Horizon configuration to deploy a vanilla instance of the open-source [Home Assistant](https://www.home-assistant.io/getting-started) software.  The Home Assistant UI is designed to run in a web browser, so you will need to navigate to <http://localhost:8123/> to use the software once it has been deployed.

## Prerequisites

**Management Hub:** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start) or have access to an existing hub in order to publish this service and register your edge node.  You may also choose to use a downstream commercial distribution based on Open Horizon, such as IBM's Edge Application Manager.  If you'd like to use the Open Horizon community hub, you may [apply for a temporary account](https://wiki.lfedge.org/display/LE/Open+Horizon+Management+Hub+Developer+Instance) and have credentials sent to you.

**Edge Node:** You will need an x86 computer running Linux or macOS, or a Raspberry Pi computer (arm64) running Raspberry Pi OS or Ubuntu to install and use Home Assistant deployed by Open Horizon.  You will need to install the Open Horizon agent software, anax, on the edge node and register it with a hub.

**Optional utilities to install:**  With `brew` on macOS (you may need to install _that_ as well), `apt-get` on Ubuntu or Raspberry Pi OS, `yum` on Fedora, install `gcc`, `make`, `git`, `jq`, `curl`, `net-tools`.  Not all of those may exist on all platforms, and some may already be installed.  But reflexively installing those has proven helpful in having the right tools available when you need them.

These are two different roles, on potentially two different machines. Publishing the service (below) is done from a **publisher machine** with hub credentials (`hzn` CLI and `HZN_EXCHANGE_USER_AUTH`); it does not need an edge node or a running agent. Deploying to a node is done on the **edge node** itself, which needs the agent installed but none of the publishing credentials. The sections below keep the two operations separate:

* [Scenario 1: Publish the service definitions](#scenario-1-publish-the-service-definitions-publisher-machine) — publisher machine, no edge node involved
* [Scenario 2: Deploy on an edge node](#scenario-2-deploy-on-an-edge-node) — edge node only, no publishing
* [Scenario 3: Local test without a hub](#scenario-3-local-test-without-a-hub) — either machine, plain Docker only

## Scenario 1: Publish the service definitions (publisher machine)

On the publisher machine (any machine with the `hzn` CLI configured for your hub organization — it does **not** need access to the target edge node), clone this repo and enter the folder:

  ``` shell
  git clone https://github.com/open-horizon-services/service-homeassistant.git
  cd service-homeassistant
  ```

Export your hub organization ID (for example `export HZN_ORG_ID=myorg`) and confirm your settings with `make check` — it prints the environment-variable values and the service definition with them filled in. There is no image to build or push for this service: the container image is the third-party `ghcr.io/home-assistant/home-assistant` image (`DOCKER_IMAGE_BASE`/`DOCKER_IMAGE_VERSION` in the Makefile), so publishing only uploads the service definition and policies to the hub.

Publish the three definitions individually:

``` shell
make publish-service            # service definition (service.definition.json)
make publish-service-policy     # service policy (service.policy.json)
make publish-deployment-policy  # deployment policy (deployment.policy.json)
```

> **Note:** `make publish` runs all three publish targets above **plus** `agent-run` (registering a node) and `browse`. Only use the combined target when the publisher machine is also the edge node (the single-machine case in Scenario 2). If the roles are separate, run the three publish targets here and the registration on the edge node in Scenario 2.

Once published, anyone with an edge node in your organization can deploy the service by following Scenario 2 — no further publisher action is needed.

## Scenario 2: Deploy on an edge node

This scenario is performed on the target edge node. It assumes the service definitions have already been published to the hub (Scenario 1, by whoever administers your organization); the edge node does not need publishing credentials.

### Prepare the edge node

Clone the `service-homeassistant` GitHub repo from a terminal prompt on the edge node and enter the folder where the artifacts were copied.

  NOTE: This assumes that `git` has been installed on the edge node.

  ``` shell
  git clone https://github.com/open-horizon-services/service-homeassistant.git
  cd service-homeassistant
  ```

Run `make clean` to confirm that the "make" utility is installed and working.

Confirm that you have the Open Horizon agent installed by using the CLI to check the version:

  ``` shell
  hzn version
  ```

  It should return values for both the CLI and the Agent (actual version numbers may vary from those shown):

  ``` text
  Horizon CLI version: 2.30.0-744
  Horizon Agent version: 2.30.0-744
  ```

  If it returns "Command not found", then the Open Horizon agent is not installed.

  If it returns a version for the CLI but not the agent, then the agent is installed but not running.  You may run it with `systemctl horizon start` on Linux or `horizon-container start` on macOS.

Check that the agent is in an unconfigured state, and that it can communicate with a hub.  If you have the `jq` utility installed, run `hzn node list | jq '.configstate.state'` and check that the value returned is "unconfigured".  If not, running `make agent-stop` or `hzn unregister -f` will put the agent in an unconfigured state.  Run `hzn node list | jq '.configuration'` and check that the JSON returned shows values for the "exchange_version" property, as well as the "exchange_api" and "mms_api" properties showing URLs.  If those do not, then the agent is not configured to communicate with a hub.  If you do not have `jq` installed, run `hzn node list` and eyeball the sections mentioned above.

NOTE: If "exchange_version" is showing an empty value, you will not be able to publish and run the service.  The only fix found to this condition thus far is to re-install the agent using these instructions:

``` shell
hzn unregister -f # to ensure that the node is unregistered
systemctl horizon stop # for Linux, or "horizon-container stop" on macOS
export HZN_ORG_ID=myorg   # or whatever you customized it to
export HZN_EXCHANGE_USER_AUTH=admin:<admin-pw>   # use the pw deploy-mgmt-hub.sh displayed
export HZN_FSS_CSSURL=http://<mgmt-hub-ip>:9443/
curl -sSL https://github.com/open-horizon/anax/releases/latest/download/agent-install.sh | bash -s -- -i anax: -k css: -c css: -p IBM/pattern-ibm.helloworld -w '*' -T 120
```

Register the edge node so it forms an agreement for the published service:

``` shell
make agent-run    # hzn register --policy=node.policy.json, then watches agreements
```

When the agreement appears in the watch output, exit it with Control-C and open Home Assistant by entering `make browse` or visiting [http://localhost:8123/](http://localhost:8123/) in a web browser. (On a single machine that is both publisher and edge node, `make publish` runs Scenario 1 and this registration together.)

## Scenario 3: Local test without a hub

To manually run Home Assistant locally as a test, enter `make`.  This will open a browser window, but it may do so before Home Assistant is completely ready.  If you get a blank web page, wait about 10 seconds or so and reload the page.  Running `make attach` will connect you to a prompt running inside the container, and you can end that session by entering `exit`.  When you are done, run `make stop` in the terminal to end the test.

This local test publishes nothing and registers no node — it only runs the container with plain Docker (`make run`, via the `init run browse` default target). To deploy through a hub instead, publish the definitions from a publisher machine (Scenario 1) and register the edge node (Scenario 2). The service definition's only user input is `MY_TIME_ZONE` (default `America/New_York` in `service.definition.json`); for the local test it comes from the `MY_TIME_ZONE` make variable, and it can be overridden through your deployment/node policies when deploying via the hub.

## Advanced details

### Debugging

The Makefile includes several targets to assist you in inspecting what is happening to see if they match your expectations.  They include:

`make log` to see both the event logs and the service logs.

`make check` to see the values in your environment variables and how they compare to the default values.  It will also show the service definition file with those values filled in.

`make deploy-check` to see if the properties and constraints that you've configured match each other to potentially form an agreement.

`make test` to see if the web server is responding.

`make attach` to connect to the running container and open a shell inside it.

> **Note** The service-homeassistant container by default runs in un-privileged mode, but it may require privileged conditions in certain cases (For eg: to detect specific hardware, for more information please ref. <https://github.com/home-assistant/home-assistant.io/issues/18014>). In that case you can manually add "--privileged" flag in the Makefile under `docker-run` command.

### All Makefile targets

* `default` - init run browse
* `init` - optionally create the docker volume
* `run` - manually run the homeassistant container locally as a test
* `browse` - open the Home Assistant UI in a web browser
* `check` - view current settings
* `stop` - halt a locally-run container
* `dev` - manually run homeassistant locally and connect to a terminal in the container
* `attach` - connect to a terminal in the homeassistant container
* `test` - request the web UI from the terminal to confirm that it is running and available
* `clean` - remove the container image and docker volume
* `distclean` - clean (see above) AND unregister the node and remove the service files from the hub
* `build` - N/A
* `push` - N/A
* `publish-service` - Publish the service definition file to the hub in your organization
* `remove-service` - Remove the service definition file from the hub in your organization
* `publish-service-policy` - Publish the [service policy](https://github.com/open-horizon/examples/blob/master/edge/services/helloworld/PolicyRegister.md#service-policy) file to the hub in your org
* `remove-service-policy` - Remove the service policy file from the hub in your org
* `publish-deployment-policy` - Publish a [deployment policy](https://github.com/open-horizon/examples/blob/master/edge/services/helloworld/PolicyRegister.md#deployment-policy) for the service to the hub in your org
* `remove-deployment-policy` - Remove a deployment policy for the service from the hub in your org
* `agent-run` - register your agent's [node policy](https://github.com/open-horizon/examples/blob/master/edge/services/helloworld/PolicyRegister.md#node-policy) with the hub
* `publish` - Publish the service def, service policy, deployment policy, and then register your agent
* `agent-stop` - unregister your agent with the hub, halting all agreements and stopping containers
* `deploy-check` - confirm that a registered agent is compatible with the service and deployment
* `log` - check the agent event logs
