![farm-proxy-logo](images/farm-proxy-logo_960x320.png)

# License

Any content in this repository is released under our proprietary License. The current version of the License is available in this repository in a separate [file](LICENSE.md), and can be also accessed at the following website: https://braiins.com/farm-proxy/license.

By downloading, copying, installing, or otherwise using all or any content from this repository, you accept all the terms and conditions set out in the License, so please, read the License carefully. If you do not agree with any of the terms and conditions of the License, do not use any content from this repository and delete or destroy any such content that is already in your possession or control.

Please, keep in mind that the License automatically renews every month and from time to time it can be changed or amended, so revisit the License regularly to keep track of any changes. The date when the License was last materially changed or amended is listed in the header of the License for convenience.

If you have any other questions, please contact us at info@braiins.com.

## Introduction
Braiins is providing to the mining world a free hashrate aggregation proxy **Braiins Farm Proxy**. Braiins Farm Proxy encompasses four primary components:
* Farm Proxy
* Configurator (headless, GUI)
* Prometheus
* Grafana

Go to [Braiins Academy](https://academy.braiins.com/en/farm-proxy/about) for the full documentation.

![client-dashboard](images/farm-proxy.png)

# Quick Start
1. Clone the git repository `git clone https://github.com/braiins/farm-proxy.git`
2. Go to the farm-proxy repository `cd farm-proxy`
3. Optional: Create your preferred farm proxy settings from CLI in this step, or use GUI in step 7 (see section [Configuration](#configuration))  
4. Run the service stack with the command `docker compose up -d`
5. Verify that farm-proxy is running `docker ps`
6. Open URL http://localhost:3000 to see the Client Dashboard in Grafana
7. Open URL http://localhost:7777 to manage Farm Proxy configuration via GUI
8. Connect miners to the Braiins Farm Proxy (fill in the proxy URL `stratum+tcp://<your_host:port>` to the pool settings of the miners)

## Updating Farm Proxy
If you already have Farm Proxy installed and you want to update it to the latest version, you can use the following guide:
1. Go to the farm-proxy repository `cd farm-proxy`
2. Backup your custom configuration in folder `config`
3. Pull the latest version of Farm Proxy with `git pull`   
Note: this can overwrite your current configuration, so make sure you have a backup   
If `git pull` stops because of your changes to `.env` (for example, other ports), run `git stash`, `git pull` and `git stash pop`. Then check that `.env` has your values and the `FARM_PROXY_IMAGE` line of the new version.
4. Restore your configuration by either:
    1. Copying it directly to the file `./config/active_profile.toml`
    2. Copying it to the `./config` directory and then making it active from GUI after you start Farm Proxy
5. Check that the new version accepts your configuration:
   ```bash
   docker compose run --rm --no-deps -v "$PWD/config:/check" farm-proxy validate-config /check/active_profile.toml
   ```
   A new version can reject a configuration that an older version accepted. Read the release notes and fix the reported problem.
6. Start Farm Proxy with `docker compose up -d`
7. If miners connect to Farm Proxy over Stratum V2 and you upgrade from version 26.11 or older: give the miners the new mining URL.
   Farm Proxy 26.11.1 and newer make their own Stratum V2 key at the first start, so the old mining URL no longer works. Print the new one with `docker compose run --rm certificate`. See [Stratum V2 for miners](#stratum-v2-for-miners).

If Farm Proxy cannot use the stored configuration at start, it waits for a new configuration and does not accept miners.
The log of `docker logs farm-proxy` then contains `invalid config` or `Stored configuration rejected`, and the reason.
Fix the profile and send it again with `docker compose up -d farm-proxy-configurator`, or save it in the GUI.

## Farm Proxy Distribution
Farm Proxy can be currently run on Linux OS as a multiplatform software:
* AMD 64bit
* ARM 64bit
* ARMv7

## Prerequisites
At the beginning it is required to install a couple of prerequisites:
* [Docker](https://www.docker.com/get-started/)
* [Docker Compose](https://docs.docker.com/compose/install/linux/)
* [Git](https://git-scm.com/downloads)

# Configuration
* Farm Proxy can be configured via CLI or via GUI.
* Farm Proxy config files are located in directory `./config` and they have to be TOML files.
* Individual config files are called and referred to as profiles.
* Profile loaded at startup is `./config/active_profile.toml`
* If FP is run alone as a single service `docker compose up -d farm-proxy`, it either uses configuration that it used the last time or, if docker volumes are empty, waits for manual configuration (see below).

Farm Proxy may be reconfigured while it is running. There are two ways to reconfigure running FP:
1. Via farm-proxy-configurator - that's oneshot docker container that reads a config file in the `./config/active_profile.toml` directory and configures the running (or starting up) FP service.
Running `docker compose up -d farm-proxy-configurator` will reload configuration of FP.
2. Via farm-proxy-gui service - by manually editing the configuration in a graphical user interface in a web browser (available on http://localhost:7777) and saving it.

Farm Proxy applies changes to the `server`, `target`, `routing` and `internals` sections while it runs. Connected miners stay connected.
Farm Proxy reads the `telemetry` section only at start. To apply a change to this section, restart Farm Proxy with `docker compose restart farm-proxy`.
If Farm Proxy rejects a configuration, it keeps the previous configuration. To see the reason, run `docker logs farm-proxy-configurator`.


### CLI configuration
1. Copy a `./config/templates/01_minimal.toml` config profile to the `./config/active_profile.toml`
2. Edit the file: Define your upstream pool, username and optionally other desired settings. Make sure you specify your pool username so that hash rate is routed to correct pool account.
3. Start the Farm-Proxy stack with `docker compose up -d`

Unless the volumes are pruned with `docker volume prune` or `docker compose down -v`, FP always caches and initially loads the config it was last running with.  
**Important note:** if you set up a profile via GUI and you plan to use only CLI option for setting up configuration, it is recommended to delete file `./config/.profile`. This file contains name of active configuration for GUI that can override your configuration manually set up in file `./config/active_profile.toml` via CLI.

### GUI configuration 
When Farm Proxy is running, you can use GUI (available on http://localhost:7777) to configure it.
GUI allows you to manage user profiles (create/edit/delete) and select which profile will be active.
After you save a corresponding profile, it will be created in folder `./config` as a TOML file with name of the profile.
On page http://localhost:7777/settings you can create a new profile with 3 different ways:
1. As a blank profile that will be edited via GUI
2. As a predefined profile that will be created from configuration templates and later edited
3. As a profile that you import from already existing toml file

Note: when running GUI for the first time, GUI can incorrectly state that no profile is active, even when profile set up with CLI is already active. This is known limitation that is bypassed as soon as you select an active config via GUI.  
For advanced users: if you know you don't want to use GUI to configure Farm Proxy, you can disable GUI entirely in file `docker-compose.yml` by deleting/commenting out component *farm-proxy-gui* to save some resources.

### Stratum V2 for miners
Each mining port accepts Stratum V1 and Stratum V2. Miners on Stratum V1 need no change.

A miner on Stratum V2 checks that it talks to your Farm Proxy. For this check, the mining URL of the miner contains the public key of your Farm Proxy:

```
stratum2+tcp://<your_host>:<port>/<public key>
```

Farm Proxy makes its key pair at the first start and keeps it. A change of the profile does not change the key.

1. Start Farm Proxy with `docker compose up -d`.
2. Print the public key and the mining URL:
   ```bash
   docker compose run --rm certificate
   ```
   The output contains a line such as `Mining URL: stratum2+tcp://<address of this proxy>:<mining port>/9a...`.
3. Replace `<address of this proxy>` and `<mining port>` with the address and the mining port of your Farm Proxy. Put the URL into the pool settings of the miners.

The log of `docker logs farm-proxy` also shows the mining URL for each server.
Grafana shows the public key on the Client Dashboard, in the row "Instance information".

**Keep the key when you install Farm Proxy again.** The key is stored in a Docker volume. `docker volume prune` or `docker compose down -v` deletes it. Farm Proxy then makes a new key, and the miners on Stratum V2 cannot connect until they have the new mining URL. To prevent this:

1. Print the key. The secret key starts with `priv`. A person who has it can run a server that your miners accept as your Farm Proxy, so keep it private.
   ```bash
   docker compose run --rm certificate show --secret
   ```
   The output is text for a profile:
   ```toml
   # Authority key of Farm Proxy. Public key: 9a...
   # Keep the secret key private: a server that has it can pass as this proxy to your miners
   [stratum_v2]
   authority_secret_key = "priv..."
   ```
2. Copy the output to the end of your profile, for example `./config/active_profile.toml`. A profile can have only one `[stratum_v2]` section.
   Farm Proxy then uses this key each time it gets the profile. The GUI has no field for this setting. After you save the profile in the GUI, check that the file still contains the key.

**Replace the key** when the secret key is no longer private:

```bash
docker compose run --rm certificate rotate
```

The command prints the new mining URL. Connected miners stay connected. A miner that connects again needs the new mining URL. If your profile contains `authority_secret_key`, remove the line first; if not, the next `docker compose up -d` puts the old key back.

### Braiins Telemetry Configuration
Since Braiins Farm Proxy version 23.01, telemetry data are collected in order to be able to track technical issues, errors and future improvements of the application. If you do not want to send telemetry data to Braiins, you can opt out. The GUI has no setting for this.

1. Add these lines to your profile, for example `./config/active_profile.toml`:
   ```toml
   [telemetry]
   enable_farm_metrics_telemetry = false
   ```
2. Send the profile to Farm Proxy with `docker compose up -d farm-proxy-configurator`.
3. Restart Farm Proxy with `docker compose restart farm-proxy`. Farm Proxy reads the `telemetry` section only at start.
