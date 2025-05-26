# 🚀 OntoPortal-Astro Virtual Machine

This documentation provides a complete OntoPortal-Astro VM environment, including the UI, API, background jobs, and supporting services.


## Table of Contents

1. 🖥️ [Virtual Machine Details](#1-virtual-machine-details)  
2. 👥 [Users](#2-users)  
3. 🛠️ [Services](#3-services)  
4. 🔐 [Sudo Commands for ontoportal](#4-sudo-commands-for-ontoportal)  
5. 🧩 [Application Code](#5-application-code)  
6. 📦 [VM Deployment](#6-vm-deployment)  
7. ✅ [Tips](#-tips)  

--- 
## 🖥️ 1. Virtual Machine Details

**Default Configuration:**

- **Memory:** 16 GB
- **Processors:** 4
- **Disk:** 38 GB

## 👥 2. Users

- **root** — Admin user with full privileges.  
- **ontoportal** — Main user to manage services.  
- **ubuntu** — Default system user for general operations.


## 🛠️ 3. Services

| **Service**                   | **Description**                                                      | **Path**                             | **Port(s)**         |
|------------------------------|----------------------------------------------------------------------|--------------------------------------|---------------------|
| **ncbo_cron**                | Background jobs (indexing, metrics)                                  | `/opt/ontoportal/ncbo_cron`          | 55555 *(internal)*  |
| **ontologies_api**           | OntoPortal API server                                                | `/opt/ontoportal/ontologies_api`     | 1111 *(internal)*   |
| **bioportal_web_ui**         | Web UI server                                                        | `/opt/ontoportal/bioportal_web_ui`   | 8082 *(internal)*   |
| **virtuoso**                 | RDF triple store                                                     | `/opt/virtuoso`                       | 8890 *(internal)*   |
| **tomcat**                   | Servlet container (AnnotatorPlus, Biomixer, O'Faire)                 | `/opt/tomcat-9.0.102`                 | 8080, 8005 *(int)*  |
| **mysql**                    | Relational database                                                  | `/usr/sbin/mysqld`                    | 3306 *(internal)*   |
| **redis-server-persistent**  | Background task Redis                                                | `/usr/bin/redis-server`              | 6379 *(internal)*   |
| **redis-server-goo_cache**   | Ontology metadata cache                                              | `/usr/bin/redis-server`              | 6380 *(internal)*   |
| **redis-server-http_cache**  | HTTP cache                                                           | `/usr/bin/redis-server`              | 6381 *(internal)*   |
| **mgrep**                    | Annotation terminology recognizer                                    | `/opt/mgrep`                          | 9983 *(internal)*   |
| **memcached**                | Shared in-memory cache                                               | `/usr/bin/memcached`                 | 11211 *(internal)*  |
| **solr**                     | Ontology search indexer                                              | `/opt/solr`                           | 8983 *(internal)*   |
| **nginx**                    | Web server & reverse proxy                                           | `/usr/sbin/nginx`                    | **80, 443** *(open)*|


## 🔐 4. Sudo Commands for `ontoportal`

`ontoportal` can run the following commands **without password**:


| **Command** | **Description** |
| --- | --- |
| `sudo oprestart` | Restart OntoPortal services |
| `sudo opstop` | Stop OntoPortal services |
| `opstart` | Start OntoPortal services |
| `opstatus` | Check the status of services |
| `sudo opclearcaches` | Clear all the caches |
| `systemctl (start,stop,restart) ncbo_cron.service` | Start,Stop,Restart NCBO cron jobs |
| `systemctl (start,stop,restart) ui.service` | Start,Stop,Restart the UI service (bioportal_web_ui)|
| `systemctl (start,stop,restart) unicorn.service` | Start,Stop,Restart the Backend service (ontologies_api) | 
| `systemctl (start,stop,restart) nginx` | Start,Stop,Restart Nginx |
| `systemctl (start,stop,restart) virtuoso` | Start,Stop,Restart virtuoso |
| `systemctl (start,stop,restart) solr` | Start,Stop,Restart Solr service |
| `systemctl (start,stop,restart) redis-server-*.service` | Start,Stop,Restart Redis server |
| `/usr/sbin/virt-what` | Detect virtualization type |
| `/opt/ontoportal/virtual_appliance/utils/bootstrap/gen_tlscert.sh` | Generate TLS certificate. |


## 🧩 5. Application Code

### Primary Projects:
- **ontologies_api** — Core API
- **bioportal_web_ui** — Web Interface
- **ncbo_cron** — Scheduled jobs & metrics

### Deployment Structure (Capistrano-like):
```bash
├── current -> /opt/ontoportal/ncbo_cron/releases/20250507152148 # symlink to the current deployed release
├── releases # the 5 latest releases
├── repo # the raw code of the project 
├── revisions.log # logs of all the deployments
└── shared # shared directory between the releases
```

### Configuration Paths:
- **ontologies_api:** `shared/config/environments/appliance.rb`
- **bioportal_web_ui:** `shared/config/bioportal_config_appliance.rb`
- **ncbo_cron:** `shared/config/config.rb`

### Repositories:
- 🔷 UI: [ontoportal_web_ui](https://github.com/ontoportal-astro/ontoportal_web_ui)  
- 🟢 API: [ontologies_api](https://github.com/ontoportal-astro/ontologies_api)  
- ⚙️ Jobs: [ncbo_cron](https://github.com/ontoportal-astro/ncbo_cron)  
- 🔒 Configs: [ontoportal_configs](https://github.com/ontoportal-astro/ontoportal_configs)

---

## 📦 6. VM Deployment

### ✅ Minimum Server Requirements

> Based on AgroPortal production server usage:

- **Storage:** 247 GB  
- **RAM:** 100 GB  
- **CPU:** Intel Core (Haswell, IBRS), 16 cores @ 2.19 GHz

### 🔧 Steps to Deploy the OVA

1. **Download OVA:**  
   👉 [Download OVA File](https://drive.google.com/file/d/1Z_myjDQdx8685Qe0Duajiwd0iwT0_EdQ/view?usp=drive_link)

2. **Open VirtualBox or equivalent tool.**

3. **Import Appliance:**  
   File → Import Appliance → Select downloaded `.ova` file

4. **Start the VM**

5. **Login:**
   - **Username:** `ubuntu`
   - **Password:** `Ontoportal`

6. **Switch to `ontoportal`:**  
   ```bash
   sudo su ontoportal
   ```
7. **check the status of the services**
   ```bash
   ~ sudo opstatus
     virtuoso.service                    active
     tomcat.service                      active
     redis-server-goo_cache.service      active
     redis-server-http_cache.service     active
     redis-server-persistent.service     active
     mgrep.service                       active
     memcached.service                   active
     solr.service                        active
     ncbo_cron.service                   active
     unicorn.service                     active
     ui.service                          active
     nginx.service                       active
   ```

8. Check the interface on port 80 or 443 and the API at port 8080