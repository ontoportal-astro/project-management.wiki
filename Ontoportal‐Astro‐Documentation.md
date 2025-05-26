### 1. Détails de la VM
the VM by default come with these settings:
- Memory: 16 GB
- Processors: 4
- Hard disk: 38 GB

### 2. Users in the Virtual Machine

The VM includes the following users:
- **root**: Administrative user with full access.
- **ontoportal**: The main user for managing all services and projects is ontoportal.
- **ubuntu**: Default system user for general operations.

### 3. Services inside the VM

| **Service** | **Description** | **Path** | **Port(s)** |
| --- | --- | --- | --- |
| ncbo_cron (ncbo_cron.service) | Scheduler for background jobs like indexing, metrics, and analytics. | `/opt/ontoportal/ncbo_cron` | 55555 *(internal)* |
| ontologies_api (unicorn.service) | App server running the Ontoportal-Astro API. | `/opt/ontoportal/ontologies_api` | 1111 *(internal)* |
| bioportal_web_ui (ui.service) | Service running the Ontoportal-Astro web UI. | `/opt/ontoportal/bioportal_web_ui` | 8082 *(internal)* |
| virtuoso | RDF triple store used to store and query ontology data. | `/opt/virtuoso` | 8890 *(internal)* |
| tomcat | Java servlet container running Ontoportal-Astro's components (annotatorplus, biomixer, Ofaire). | `/opt/tomcat-9.0.102` | 8080, 8005 *(internal)* |
| mysql | Relational database for internal use (e.g., user management, logs). | `/usr/sbin/mysqld` | 3306 *(internal)* |
| redis-server-persistent | Redis instance for background task persistence. | `/usr/bin/redis-server` | 6379 *(internal)* |
| redis-server-goo_cache | Redis instance for ontology metadata caching. | `/usr/bin/redis-server` | 6380 *(internal)* |
| redis-server-http_cache | Redis instance for HTTP request/response caching. | `/usr/bin/redis-server` | 6381 *(internal)* |
| mgrep | Terminology recognition engine used for annotation services. | `/opt/mgrep` | 9983 *(internal)* |
| memcached | In-memory cache for fast data retrieval, shared across components. | `/usr/bin/memcached` | 11211 *(internal)* |
| solr | Apache Solr engine for ontology search indexing and retrieval. | `/opt/solr` | 8983 *(internal)* |
| nginx | Web server and reverse proxy serving UI and APIs. | `/usr/sbin/nginx` | **80, 443** (open) |


- The folder where the data is stored is: `/srv/ontoportal`

### 4. Sudo Commands for `ontoportal` User

The user `ontoportal` is allowed to execute the following commands with `sudo` without a password:

| **Command** | **Description** |
| --- | --- |
| `sudo oprestart` | Restart OntoPortal services |
| `sudo opstop` | Stop OntoPortal services |
| `opstart` | Start OntoPortal services |
| `opstatus` | Check the status of services |
| `sudo opclearcaches` | Clear all the caches |
| `systemctl start ncbo_cron.service` | Start NCBO cron jobs |
| `systemctl stop ncbo_cron.service` | Stop NCBO cron jobs |
| `systemctl restart ncbo_cron.service` | Restart NCBO cron jobs |
| `systemctl stop ui.service` | stop the UI service (bioportal_web_ui)|
| `systemctl start ui.service` | start the UI service (bioportal_web_ui) |
| `systemctl restart ui.service` | stop the UI service (bioportal_web_ui) |
| `systemctl stop unicorn.service` | stop the Backend service (ontologies_api) | 
| `systemctl start unicorn.service` | stop the Backend service (ontologies_api) |
| `systemctl restart unicorn.service` | stop the Backend service (ontologies_api) |
| `systemctl start nginx` | Start Nginx |
| `systemctl stop nginx` | Stop Nginx |
| `systemctl restart nginx` | Restart Nginx |
| `systemctl start virtuoso` | Start virtuoso. |
| `systemctl status virtuoso` | Check virtuoso status. |
| `systemctl stop virtuoso` | Stop virtuoso. |
| `systemctl start solr` | Start Solr service |
| `systemctl stop solr` | Stop Solr service |
| `systemctl restart solr` | Restart Solr service |
| `systemctl start redis-server-*.service` | Start Redis server. |
| `systemctl stop redis-server-*.service` | Stop Redis server. |
| `systemctl restart redis-server-*.service` | Restart Redis server. |
| `/usr/sbin/virt-what` | Detect virtualization type. |
| `/opt/ontoportal/virtual_appliance/utils/bootstrap/gen_tlscert.sh` | Generate TLS certificate. |

### 5. Application code
1. There 3 principles projects
   - ontologies_api – API principale exposant les fonctionnalités d’Ontoportal.
   - bioportal_web_ui – Interface utilisateur web.
   - ncbo_cron – Tâches planifiées (indexation, métriques, etc.).

2. Projects configurations
   * Projects follow a Capistrano-like deployment structure:
     `current/`, `releases/`, `repo/`, `revisions.log`, `shared/`
   * All configuration files are located in: `shared/config/`
   * Configuration paths per project:
     * **ontologies\_api**: `shared/config/environments/appliance.rb`
     * **bioportal\_web\_ui**: `shared/config/bioportal_config_appliance.rb`
     * **ncbo\_cron**: `shared/config/config.rb`

3. Code repositories :
    * UI code : https://github.com/ontoportal-astro/ontoportal_web_ui
    * API controllers/endpoints: https://github.com/ontoportal-astro/ontologies_api
    * Administration command lines / jobs : https://github.com/ontoportal-astro/ncbo_cron
    * Configurations files (private :lock:) : https://github.com/ontoportal-astro/ontoportal_configs

## 7. Deploying the VM (TO-DO)

* Minimum server requirements (from AgroPortal server)
   * 247 Go storage
   * Ram: 100 Go
   * CPU: Intel Core Processor (Haswell, IBRS), 16 core,  frequency: 2194.84 MHz

The VM is provided as an OVA file. Follow these steps to deploy it:

1. Download the OVA file: [link](https://drive.google.com/file/d/1Z_myjDQdx8685Qe0Duajiwd0iwT0_EdQ/view?usp=drive_link).
2. Open VirtualBox or another virtualization tool.
3. Select **File > Import Appliance**.
4. Browse and select the OVA file.
6. Start the VM and log in with the `ubuntu` (password: Ontoportal) user to manage the services (use `sudo su ontoportal` to use the ontoportal user).
