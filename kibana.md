---
description: User manual for ReadonlyREST Enterprise/PRO/Free
---

# For Kibana

🧙 **Are you using Kibana version 7.8.x or older? Go to the** [**old platform manual page**](details/kibana-7.8.x-and-older.md)**.**

## Overview


ReadonlyREST plugin for Kibana is not open source, and it's offered as part of the [ReadonlyREST PRO](https://readonlyrest.com/pro) and [ReadonlyREST ENTERPRISE](https://readonlyrest.com/enterprise), and [ReadonlyREST Free](https://readonlyrest.com/free) packages. See product descriptions and a comparison chart on the official [ReadonlyREST website](https://readonlyrest.com)

ReadonlyREST plugins for Kibana **always require** the ReadonlyREST open-source plugin to be installed in the Elasticsearch nodes your Kibana instance(s) will connect to.

Installation of ReadonlyREST is not required on all Elasticsearch nodes. It's mandatory to be installed only on the nodes where you intend to secure the HTTP interface.

### After purchasing

If you haven't installed it yet, download the latest [universal build](https://docs.readonlyrest.com/universal-builds) from our [download page](https://readonlyrest.com/download/) and install it manually. Alternatively, see below if you want to install it directly via the command line without downloading it from the browser.

Once the universal build plugin for Kibana is installed, you can activate it using an **activation key**. You can get one of these in the [ReadonlyREST customer portal](https://readonlyrest.com/customer) if you are a subscriber, otherwise, use the same portal to get a trial activation key (for PRO or Enterprise) for 30 days evaluation.

### Version strings

All our plugins include in their file name a version string. For example, the file `readonlyrest-1.46.0_es8.6.0.zip` has a version string `1.46.0_es8.6.0`.

#### Reading version strings

Given the version string `1.46.0_es8.6.0`

* ReadonlyREST plugin code version `1.46.0`
* Works only with Elasticsearch/Kibana version `8.6.0`

The "es" stands for "Elastic stack" which used to mean the family of products made by Elastic which get released at the same time under the same version number. This was chosen **before** Elastic renamed their X-Pack commercial offer to Elastic Stack.

To be clear, there is no affiliation between ReadonlyREST and Elastic, or their commercial products.

#### Universal Kibana plugin version strings

Our Kibana plugin file naming follows very similar rules:

I.e. `readonlyrest_kbn_universal-1.46.0_es8.6.0.zip`

* ReadonlyREST PRO plugin version 1.46.0
* Works only with Kibana version 8.6.0

### When an update is out

You will receive another email notification that a new deliverable is available.

If the update contains a security fix, it is very important that you take action and **update the plugin immediately**.

## Installation and Operations

### Running with Docker

The simplest method to run Kibana with the ReadonlyREST plugin is to use one of our docker images which you can find on [Docker Hub](https://hub.docker.com/r/beshultd/kibana-readonlyrest). In the example below we will use [Docker Compose](https://docs.docker.com/compose/):

```yaml
# docker-compose.yml file content
services:

  kbn-ror:
    image: beshultd/kibana-readonlyrest:8.14.3-ror-latest
    user: "0:0"
    ports: 
      - "5601:5601"
    environment:
      - I_UNDERSTAND_AND_ACCEPT_KBN_PATCHING=yes
      - ELASTICSEARCH_HOSTS=https://es-ror:9200
      - ELASTICSEARCH_USERNAME=kibana
      - ELASTICSEARCH_PASSWORD=kibana
      - ELASTICSEARCH_SSL_VERIFICATIONMODE=none
      - readonlyrest_kbn__cookiePass=abcd1234abcd1234abcd1234abcd1234 # this is an equivalent of the `readonlyrest_kbn.cookiePass` setting defined in kibana.yml
    depends_on:
      - es-ror

  es-ror:
    image: beshultd/elasticsearch-readonlyrest:8.14.3-ror-latest
    user: "0:0"
    ports:
      - "9200:9200"
    environment:
      - I_UNDERSTAND_AND_ACCEPT_ES_PATCHING=yes
      - KIBANA_USER_PASS=kibana
      - ADMIN_USER_PASS=admin
      - discovery.type=single-node

```

It can be run like this:
```bash
docker-compose up
```

It will run Kibana container with ReadonlyREST connected with the single ES node (with ReadonlyREST too). 
You can access Kibana by calling `http://localhost:5601` in the browser (use `admin:admin` credentials to log in).

#### Customizing ROR Kibana settings

All config options are described in the [configuration section](#configuration) below. In general, you will use the `kibana.yml` file
to configure ROR Kibana settings. But in the case, of the ROR Docker image, you can pass any ROR settings as ENV - just remember to replace `.` (dot) with `__` (double underscore). E.g. to configure `readonlyrest_kbn.store_sessions_in_index: true` pass `readonlyrest_kbn__store_sessions_in_index=true` ENV. 

### Installation

You can install this as a normal Kibana plugin using the `bin/kibana-plugin` utility. Let's see the two ways to use this utility with ReadonlyREST.

{% hint style="warning" %}
**Don't forget**

After Kibana 7.9.x, it's necessary to [patch](#patching-kibana) Kibana after you install, otherwise ReadonlyREST will NOT work.
{% endhint %}

#### Installing via URL

This installation method is more practical if your Kibana server is connected to the internet.

Please note that this will always download the latest version of Kibana plugin available for the current supported Elasticsearch version.


```bash
bin/kibana-plugin install "https://portal.readonlyrest.com/download/kbn?edition=kbn_universal&email=<your_email_address>" # ReadonlyREST Universal Kibana plugin
```

If you want to download the latest version of the plugin for a specific version of Kibana, then use the query parameter `esVersion` to specify your required Kibana version.

```bash
bin/kibana-plugin install "https://portal.readonlyrest.com/download/kbn?edition=kbn_universal&esVersion=7.6.1&email=<your_email_address>"
```

If you want to download an older version of the plugin for a specific version of Elasticsearch, then use the query parameter `pluginVersion` along with `esVersion`. Please note that you can only go so far back with plugin versions. [Let us know](https://readonlyrest.com/contact) if you can't download a specific one.

```bash
bin/kibana-plugin install "https://portal.readonlyrest.com/download/kbn?edition=kbn_universal&esVersion=8.6.0&pluginVersion=1.46.0&email=<your_email_address>"
```

It's possible to add an extra query parameter (`checksum=true`) to any download URL to obtain a `sha1` checksum of the corresponding deliverable. For example:

```bash
curl -vvv  "https://portal.readonlyrest.com/download/kbn?esVersion=8.6.0&pluginVersion=1.46.0&email=your@emailaddress.com&edition=kbn_universal&checksum=true" 
[...]
curl -vvv  "https://portal.readonlyrest.com/download/es?esVersion=8.6.0&pluginVersion=1.46.0&checksum=true" 
[...]
```

Now you are ready to [patch Kibana](#patching-kibana).

#### Installing from a zip file

```bash
bin/kibana-plugin install file:///home/user/downloads/readonlyrest_kbn-X.Y.Z_esW.Q.U.zip
```

Notice how we need to type in the format `file://` + absolute path (yes, with three slashes).

#### Patching Kibana

If you are using Kibana 7.9.x or newer, you need **an extra post-installation step**. This will slightly modify some core Kibana files.

##### Before Kibana 8.15.0

```bash
node/bin/node plugins/readonlyrestkbn/ror-tools.js patch
```

##### For Kibana 8.15.0 and never

###### For Linux 

```bash
node/glibc-217/bin/node plugins/readonlyrestkbn/ror-tools.js patch
```

###### For macOS

```bash
node/default/bin/node plugins/readonlyrestkbn/ror-tools.js patch
```

###### For Windows

```shell
node\default\node plugins\readonlyrestkbn\ror-tools.js patch
```

##### Patching Kibana acknowledgment in a silent mode
To apply patches in Kibana using a script in non-interactive mode (bypassing prompts), you have two options:

- Using `--I_UNDERSTAND_AND_ACCEPT_KBN_PATCHING=yes` Script Argument:

```shell
node/bin/node plugins/readonlyrestkbn/ror-tools.js patch --I_UNDERSTAND_AND_ACCEPT_KBN_PATCHING=yes # This example applies to Kibana before 8.15.0. Be sure to use the correct Node.js path based on the Kibana version and your operating system.
```

- Using environment variable:

Define `I_UNDERSTAND_AND_ACCEPT_KBN_PATCHING=yes` env variable and run patching script as usual

#### Unpatching Kibana

If you are using Kibana 7.9.x or newer, you need **an extra pre-uninstallation step**. This will restore the core Kibana files to the original state.

##### Before Kibana 8.15.0

```bash
node/bin/node plugins/readonlyrestkbn/ror-tools.js unpatch
```

##### For Kibana 8.15.0 and never

###### For Linux

```bash
node/glibc-217/bin/node plugins/readonlyrestkbn/ror-tools.js unpatch
```

###### For macOS

```bash
node/default/bin/node plugins/readonlyrestkbn/ror-tools.js unpatch
```

###### For Windows

```shell
node\default\node plugins\readonlyrestkbn\ror-tools.js unpatch
```

#### Configuring Kibana

For the activation key persistence after upgrading the license to PRO or Enterprise edition, From readonlyREST version 1.51.0 `readonlyrest_kbn.cookiePass` is a required `kibana.yml` config parameter. It needs to be configured also in case of a free license.

#### Uninstalling

{% hint style="info" %}
To uninstall, you should unpatch Kibana first, then uninstall the ReadonlyREST plugin. However, **the Kibana plugin system uninstallation process is highly unreliable**.

So we highly recommend throwing away the entire Kibana directory and starting from scratch. Ideally, use ephemeral docker containers.

Need inspiration? Try the [ROR Docker demo](https://github.com/sscarduzio/ror-docker-demo)!
{% endhint %}

To bring Kibana to its pre-patching original state, it's possible to unpatch.

##### Before Kibana 8.15.0

```bash
node/bin/node plugins/readonlyrestkbn/ror-tools.js unpatch

bin/kibana-plugin remove readonlyrestkbn
```

##### For Kibana 8.15.0 and never

###### For Linux

```bash
node/glibc-217/bin/node plugins/readonlyrestkbn/ror-tools.js unpatch

bin/kibana-plugin remove readonlyrestkbn
```

###### For macOS

```bash
node/default/bin/node plugins/readonlyrestkbn/ror-tools.js unpatch

bin/kibana-plugin remove readonlyrestkbn
```

###### For Windows

```shell
node\default\node plugins\readonlyrestkbn\ror-tools.js unpatch

bin/kibana-plugin remove readonlyrestkbn
```

And the classic uninstall command...

```bash
bin/kibana-plugin remove readonlyrest_kbn
```

#### Upgrading Kibana

The ReadonlyREST plugin version must always match the currently installed Kibana version.
As a result, if you want to upgrade Kibana with ROR plugin installed:

1. Before upgrading Kibana, unpatch and uninstall the ReadonlyREST plugin according to the instructions:
    * [Unpatch Kibana](kibana.md#unpatching-kibana)
    * [Uninstall the plugin](kibana.md#uninstalling)
2. Upgrade Kibana.
3. After upgrading Kibana, install the matching version of the ReadonlyREST plugin and patch according to the instructions:
   * [Install matching plugin version](kibana.md#installation)
   * [Patch Kibana](kibana.md#patching-kibana)

{% hint style="warning" %}
Upgrading Kibana without following the instructions above may cause
corruption of the Kibana installation and inability to patch the upgraded version.
{% endhint %}

#### Upgrading ReadonlyREST plugin

To upgrade to a new version of ReadonlyREST plugin for Kibana, you should:

* [Unpatch Kibana](kibana.md#unpatching-kibana)
* [Uninstall](kibana.md#uninstalling) the old plugin
* [Install](kibana.md#installation) the new one
* [Patch Kibana](kibana.md#patching-kibana)
* Restart Kibana

#### Major version upgrades when using multi-tenancy

If you use multi-tenancy (Enterprise only), you will have one or more tenancy-specific Kibana indices beyond the main `.kibana` (e.g. `.kibana_tenant1`, `.kibana_tenant2`, etc.).

The first time you run Kibana after a major version upgrade (e.g. upgrading from Kibana 7.17.7 to Kibana 8.0.0), Kibana will run a [saved objects migration](https://www.elastic.co/guide/en/kibana/current/saved-object-migrations.html) on the default `.kibana` index, or whatever it finds configured as `kibana.index` in `kibana.yml`.

Now, because you may have multiple Kibana indices containing saved objects, you should apply the "saved object migration" to those indices as well.

ReadonlyREST Enterprise will automatically make sure a tenancy index is migrated to satisfy the current Kibana version **right before every time it's being used.**

For example, after a tenant logs in, before the Kibana session is started, or when a user changes tenancy with the tenancy switcher, the tenancy index gets created if absent, checked and migrated if necessary. These logs mean that migration started correctly:

```
  [savedobjects-service] Waiting until all Elasticsearch nodes are compatible with Kibana before starting saved objects migrations...
  [savedobjects-service] Starting saved objects migrations
  [savedobjects-service] [.kibana] INIT -> CREATE_NEW_TARGET. took: 27ms.
  [savedobjects-service] [.kibana_task_manager] INIT -> CREATE_NEW_TARGET. took: 29ms.
  [savedobjects-service] [.kibana_task_manager] CREATE_NEW_TARGET -> MARK_VERSION_INDEX_READY. took: 82ms.
  [savedobjects-service] [.kibana] CREATE_NEW_TARGET -> MARK_VERSION_INDEX_READY. took: 95ms.
  [savedobjects-service] [.kibana_task_manager] MARK_VERSION_INDEX_READY -> DONE. took: 23ms.
  [savedobjects-service] [.kibana_task_manager] Migration completed after 135ms
  [savedobjects-service] [.kibana] MARK_VERSION_INDEX_READY -> DONE. took: 20ms.
  [savedobjects-service] [.kibana] Migration completed after 143ms
```

Now Kibana will have migrated the tenancy index, like it did with the main `.kibana` index.

#### Using ROR with a reverse proxy

ROR - just like Kibana itself - is meant to be used either with a proxy or without one.

* If you decide to set the `server.basePath` property in `kibana.yml` and set `server.rewriteBasePath` into a `true`, ROR will be accessed directly and via a reverse proxy,
* If you decide to rewrite the base path manually by your reverse proxy and set the `server.rewriteBasePath` property in `kibana.yml` into a `false`, be sure to access ROR via a proxy, as it will not work properly when accessed directly.


## Configuration

ReadonlyREST for Kibana is almost entirely remote-controlled from the Elasticsearch configuration. Login credentials, hidden Kibana apps, etc. are all going to be configured from the Elasticearch side via the usual "rules". This means the configuration will be kept all in one place and if you used ReadonlyREST before, it will be also very familiar.

### ROR Settings in kibana.yml

* `readonlyrest_kbn.logLevel: <trace|debug|info|error|warn>`: for extra visibility set debug or (rarely) trace. Keep in mind `trace` could leak secrets into logs, so be careful.
* `readonlyrest_kbn.logPrettyPrintEnabled: true|false`: if you want to see pretty-printed or compact logs.
* `readonlyrest_kbn.trusted_proxies: none|all|[<IP or CIDR>, ...]`: the proxies that Kibana trusts to write the `X-Forwarded-For` header. See [Trusted proxies and the X-Forwarded-For header](#trusted-proxies-and-the-x-forwarded-for-header).
* [session configuration](#session-configuration)
* [UI customisation](#login-screen-tweaking)
* [custom middleware](#custom-middleware)

> In this document, every time you will encounter references to "readonlyrest.yml" or "elasticsearch.yml", we will be referring to the configuration files **in the Elasticsearch plugin** (our Kibana plugins do not need a "readonlyrest.yml").

In general, by design, we tend to concentrate all configuration within the main plugin (the Elasticsearch one) as much as possible.

### Kibana configuration

Activate authentication for the Kibana server: let the Kibana daemon connect to Elasticsearch using one of the following methods:
 * a pair of credentials defined in `readonlyrest.yml` (see above, the ::KIBANA-SRV:: block).
 * [a service account token](https://www.elastic.co/guide/en/elasticsearch/reference/current/service-accounts.html#service-accounts-tokens) generated for Kibana, defined in `readonlyrest.yml` (see above, the ::KIBANA-SRV-TOKEN:: block).
Open up `conf/kibana.yml` and add the following:

```yaml
# Kibana server use the ::KIBANA-SRV:: basic auth credentials
elasticsearch.username: "kibana"
elasticsearch.password: "kibana"

# Kibana server use the ::KIBANA-SRV-TOKEN:: token value (without the bearer scheme)
# use the following setting instead of the 'elasticsearch.username' and the 'elasticsearch.password'
# elasticsearch.serviceAccountToken: AAEAAWVsYXN0aWMva2liYW5hL3Rva2VuXzE6MVhQUXRubWhRd3FxUmlzNmhFVVZQdw

# ReadonlyREST required properties
readonlyrest_kbn.cookiePass: '12312313123213123213123abcdefghijklm'
```

And of course, also make sure `elasticsearch.url` points to the designated Elasticsearch instance (check also the http or https)

### Cluster-wide Settings VS readonlyrest.yml 
([PRO](https://readonlyrest.com/pro))

Our Kibana plugins introduce a "ReadonlyREST" Kibana app. From here, you can edit the security settings of the whole Elasticsearch cluster, and they will take effect within 10 seconds in all Elasticsearch cluster nodes without the need to restart them.

When you change the security settings from the Kibana app, they will be saved in a special index called ".readonlyrest", so all the Elasticsearch nodes will pick them up. You can customize the name of the index by setting `readonlyrest.settings_index: .my_custom_readonlyrest` in the `elasticsearch.yml` file (remember to set the same value for all your ES nodes).

When an Elasticsearch node restarts, the order of settings evaluation is the following: 1. Attempt to find valid settings in readonlyrest.yml 2. If none is found, look inside elasticsearch.yml 3. Once successfully bootstrapped using file-based settings, attempt to read ".readonlyrest" index 4. If the index exists and contains valid settings, override file-based settings with the ones from the index. 5. Pressing "save" in the cluster-wide settings app, will **not overwrite the readonlyrest.yml** file.

Best practices:

* Build and update your production security settings from the Kibana app (will be saved in index)
* Protect the ".readonlyrest" Kibana index with an ACL rule

#### Loading settings: order of precedence

As you read, there are two possible places where the settings can be read from:

* `readonlyrest.yml` a file the user needs to create in the same directory where `elasticsearch.yml` is found.
* `.readonlyrest` index. Our Kibana plugins' GUI (PRO/Enterprise) is programmed to write this index.

When the ES plugin boots up, it follows some logic to evaluate where to read the YAML settings from. The following diagram shows how that works.

![config loading diagram](<.gitbook/assets/ror\_config\_loading\_diagram (1) (1) (1).png>)

#### Malformed in-index settings

If for some reason the in-index settings get corrupted and ROR can't parse them, then neither settings from file or in-index settings can be loaded, so ES can't start. In this case, ES would print a message like:

```
Loading ReadonlyREST settings from index failed: Settings config content is malformed. Details: while scanning a quoted scalar
 in 'reader', line 9, column 17:
          auth_key: "admin:container
                    ^
```

To recover from this state, set `readonlyrest.force_load_from_file: true` in `elasticsearch.yml` on one node `es1`.

Example recovery settings:

elasticsearch.yml

```yaml
[...]
readonlyrest:
  force_load_from_file: true
```

readonlyrest.yml

```yaml
readonlyrest:

  access_control_rules:
  - name: "::ADMIN recover::"
    auth_key: admin:dev
    indices: ["*"]
```

Then remove the in-index settings index manually.

```bash
curl -X DELETE "admin:dev@es1:9200/.readonlyrest?pretty"
```

Now you can restore your settings to `readonlyrest.yml`, remove `readonlyrest.force_load_from_file: true` `from elasticsearch.yml` and restart the node.

### Example: multiuser ELK

This configuration will work in PRO and Enterprise editions.
This is a typical example of a configuration snippet to add at the end of your `readonlyrest.yml` (the settings file of the Elasticsearch plugin), to support ReadonlyREST PRO.

```yaml
readonlyrest:

    access_control_rules:

    - name: "::LOGSTASH::"
      auth_key: logstash:logstash
      actions: ["indices:data/read/*","indices:data/write/*","indices:admin/template/*","indices:admin/create"]
      indices: ["logstash-*"]

    - name: "::KIBANA-SRV::"
      auth_key: kibana:kibana

   #  use the following block instead of the `::KIBANA-SRV::` block if you use service account tokens (see https://www.elastic.co/guide/en/elasticsearch/reference/current/service-accounts.html)
   #
   #- name: "::KIBANA-SRV-TOKEN::"  
   #  token_authentication:
   #    token: "Bearer AAEAAWVsYXN0aWMva2liYW5hL3Rva2VuXzE6MVhQUXRubWhRd3FxUmlzNmhFVVZQdw" # generated token for Kibana
   #    username: kibana

    - name: "::RO::"
      auth_key: ro:dev
      indices: ["logstash-*"]
      kibana:
        access: ro
        hide_apps: [ "Security", "Enterprise Search"]

    - name: "::RW::"
      auth_key: rw:dev
      indices: ["logstash-*"]
      kibana:
        access: rw
        hide_apps: [ "Security", "Enterprise Search"]


    - name: "::ADMIN::"
      auth_key: admin:dev
      # KIBANA ADMIN ACCESS NEEDED TO EDIT SECURITY SETTINGS IN ROR KIBANA APP!
      kibana:
        access: admin

    - name: "::WEBSITE SEARCH BOX::"
      indices: ["public"]
      actions: ["indices:data/read/*"]
```

### Very important

#### ACL blocks ordering matters

> Blocks related to the authentication of the users should be at the top of the ACL

One of the most common mistakes is forgetting that the ACL blocks are evaluated in order from the first to the last.

So, some requests with credentials can be let through from one of the first blocks and come back to Kibana with no user identity metadata associated.

Take this example of a troublesome ACL:

```yaml
    # PROBLEMATIC SETTINGS (EXAMPLE) ⚠️

    access_control_rules:

    - name: "::FIRST BLOCK::"
      hosts: ["127.0.0.1"]
      actions: [...]

    - name: "::ADMIN::"
      auth_key: admin:dev
      kibana:
        access: admin
```

The user will be able to login because the login request will be allowed by the first ACL block. But the ACL will not have resolved any metadata about the user identity (credentials checking was ignored)!

This means the response to the Kibana login request will contain no user identity metadata (username, hidden apps, etc) and ReadonlyREST for Kibana won't be able to function correctly.

The solution to this is to reorder the ACL blocks, so the ones that authenticate Kibana users are on the top.

```yaml
    # SOLUTION: KIBANA USER AUTH RELATED BLOCKS GO FIRST! ✅👍

    access_control_rules:

    - name: "::ADMIN::"
      auth_key: admin:dev
      kibana:
        access: admin

    - name: "::FIRST BLOCK::"
      hosts: ["127.0.0.1"]
      actions: [...]
```

### SSL/TLS server

You can configure Kibana with the ReadonlyREST plugin to accept SSL connection the same way you would with vanilla Kibana configuration. For example, in `kibana.yml`:

```yaml
server.ssl.enabled: true
server.ssl.keystore.path: "/usr/share/kibana/config/certificates/kibana-server.p12"
server.ssl.keystore.password: ""
server.ssl.supportedProtocols: ["TLSv1.2", "TLSv1.3"]
```

#### Secure cookies

ReadonlyREST will set the "secure" flag to its Kibana session cookie ("ror-cookie") automatically when SSL is enabled in Kibana.\
\
This is because modern browsers like Chrome won't accept "secure"-flagged cookies if the website is not HTTPS.

However, a common situation is when SSL is configured in a reverse proxy (SSL termination): so the browser will interact with Kibana using HTTPS. But because ROR doesn't know it, it will still serve session cookies without the "secure" flag.\
\
In this case, you can force ReadonlyREST to create "secure"-flagged cookies by adding this line in `kibana.yml`:

```yaml
xpack.security.secureCookies: true 
```


### Load balancers

These features will work with all ReadonlyREST Editions

#### Enable health check endpoint

Normally a load balancer needs a health check URL to see if the instance is still running, you can whitelist this Kibana path so the load balancer avoids a redirection to `/login`.

Edit `kibana.yml`

```
readonlyrest_kbn.whitelistedPaths: [".*/api/status$"]
```

#### Session management with multiple Kibana instances

Each Kibana node stores user sessions in memory. This will cause problems when using multiple Kibana instances behind a load balancer (especially without sticky sessions), as there would be no synchronization between nodes' session cache. To avoid this, session synchronization via an Elasticsearch index should be enabled. Follow these steps:

1. Come up with a string of at least 32 characters length or more to be used as the shared cookie encryption key, called `cookiePass`.
2. Open up `conf/kibana.yml` and add:
   * `readonlyrest_kbn.cookiePass: "generatedStringIn1step"` (example: "12345678901234567890123456789012")
   * `readonlyrest_kbn.cookieName` (custom cookie name - this property is optional; if not specified default cookie name would be `rorCookie`)
   * `readonlyrest_kbn.store_sessions_in_index: true` (enable session storage in index)
   * `readonlyrest_kbn.sessions_index_name: "someCustomIndexName"` (index name - this property is optional; if not specified default index would be `.readonlyrest_kbn_sessions`)
   * `readonlyrest_kbn.sessions_refresh_after: 5000` (time in milliseconds, describes how often sessions should be fetched from ES and refreshed for each node - optional, by default 2 seconds)
   * `readonlyrest_kbn.sessions_probe_interval_seconds: 120` (default 30s, minimum 10s) how often should the browser poll Kibana to check if their session is still valid. Raise this value if you connect to Kibana through slow networks (i.e. VPN), or have very slow-loading dashboards.
3. Add the above config in all Kibana nodes behind the load balancer, and restart them.


{% hint style="warning" %}
From ReadonlyREST version 1.51.0 `readonlyrest_kbn.cookiePass` is a required `kibana.yml` config parameter.
{% endhint %}

#### Trusted proxies and the X-Forwarded-For header

##### What X-Forwarded-For is

`X-Forwarded-For` is an HTTP header that holds the address of the client. Each proxy on the path adds the address it got the request from to the end of the header. A load balancer in front of Kibana uses this header to tell Kibana the address of the user.

The client writes the first part of the header. A client can write any value there. For example, a user at home can send `X-Forwarded-For: 10.0.0.5` and pretend to be on the office network.

The direct sender is the computer that connects to Kibana: the browser or a load balancer. Kibana gets this address from the network connection, so the client cannot change it.

##### Why the setting exists

Kibana sends one client address to Elasticsearch with the requests of a user. The [`x_forwarded_for`](elasticsearch.md#x_forwarded_for) rule and the audit log use this address.

If Kibana trusts the `X-Forwarded-For` header of each client, a user can send a fake address and pass an `x_forwarded_for` rule. For example:

1. The ACL allows only the office network: `x_forwarded_for: ["10.0.0.0/8"]`.
2. A user at home sends `X-Forwarded-For: 10.0.0.5`.
3. Elasticsearch gets `10.0.0.5` and allows the request.

A load balancer does not stop this. Most load balancers add the real address to the end of the header, so the fake address stays first.

The `readonlyrest_kbn.trusted_proxies` setting tells Kibana which proxies write a correct `X-Forwarded-For` header. Kibana reads the header only from these proxies.

##### Values

Set the value in `kibana.yml`:

```yaml
# Trust no proxy. This is the default.
readonlyrest_kbn.trusted_proxies: none

# Trust only the proxies in the list. Each entry is an IP address or a CIDR range.
readonlyrest_kbn.trusted_proxies: ["10.0.0.10", "10.1.0.0/16"]

# Trust each proxy.
readonlyrest_kbn.trusted_proxies: all
```

| Value | Kibana trusts the `X-Forwarded-For` header |
|-------|--------------------------------------------|
| `none` | never. Kibana sends the address of the direct sender. |
| a list of IP addresses and CIDR ranges | only when it comes from a proxy in the list |
| `all` | always. Kibana sends the first address of the header. |

Kibana does not start when the value is not valid:

* An entry of the list is not an IP address or a CIDR range in the standard notation. Host names, netmasks such as `10.0.0.0/255.0.0.0`, and octets with a leading zero such as `010.0.0.1` are not accepted.
* An IPv6 address in which the dotted IPv4 part comes right after `::`, for example `64:ff9b::1.2.3.4`. Write it in the hex form, for example `64:ff9b::102:304`.
* A range contains every IPv4 address, for example `0.0.0.0/0` or `::ffff:0:0/96`. To trust each proxy, use `all`. Write an IPv4 range in the IPv4 form, for example `10.0.0.0/8`.
* The list is empty. To trust no proxy, use `none`.

When the value is `all`, Kibana writes a warning to the log at startup.

##### Which address Kibana sends to Elasticsearch

Kibana finds the client address as follows:

1. Kibana makes a list. The list holds the addresses of the `X-Forwarded-For` header, from left to right, and then the address of the direct sender.
2. Kibana reads the list from right to left. Kibana sends to Elasticsearch, as the client address, the first address that is not a trusted proxy.
3. If all addresses are trusted, Kibana sends the first address of the list.

The user can write only the start of the header. A trusted load balancer adds the real address of the user to the end. Kibana takes the real address and never reads the fake one.

Example: `readonlyrest_kbn.trusted_proxies: ["10.0.0.10"]`. The user is at `203.0.113.7` and sends the fake address `10.0.0.5`.

| Direct sender | `X-Forwarded-For` header | Kibana sends |
|---------------|--------------------------|--------------|
| `10.0.0.10` (load balancer) | `10.0.0.5, 203.0.113.7` | `203.0.113.7` |
| `203.0.113.7` (user, no load balancer) | `10.0.0.5` | `203.0.113.7` |

The first request with the other values:

| Value | Kibana sends |
|-------|--------------|
| `none` | `10.0.0.10`, the load balancer |
| `all` | `10.0.0.5`, the fake address |

Kibana sends only one address, also when the request went through many proxies. The `x_forwarded_for` rule reads the first address of the header, and a client can write that address.

`elasticsearch.requestHeadersWhitelist` does not change this. When the list contains `x-forwarded-for`, Kibana sends the client address in place of the header of the browser, also when the browser sends no header. This applies also to the requests that ReadonlyREST for Kibana sends to Elasticsearch itself, for example at login.

##### How to choose a value

| Setup | Value |
|-------|-------|
| The browser connects to Kibana directly | `none` |
| A reverse proxy on the Kibana host | `127.0.0.1` and `::1` |
| One load balancer in front of Kibana | the addresses of the load balancer |
| Many proxies in front of Kibana | the addresses of all the proxies |

Use the addresses that Kibana sees on the network connection. Use a CIDR range when the proxy address can change.

Put only proxies in the list. Kibana trusts the `X-Forwarded-For` header of each computer in the list, and a computer in a trusted range can write any address. For example, do not trust the office network `10.0.0.0/8` when the users connect to Kibana from it.

A trusted proxy can also send the `X-Forwarded-Proto` header, with the protocol of the user (`http` or `https`). Kibana uses this protocol to make the URLs of its redirects. When a load balancer handles TLS, add it to the list, so that Kibana uses `https`.

##### When `all` is safe

`all` is safe only when both of these are true:

* Clients cannot connect to Kibana directly. For example, a firewall lets only the proxy connect to the Kibana port.
* The proxy in front of Kibana replaces the `X-Forwarded-For` header. It does not add to it.

Otherwise, a client can send a fake address to Elasticsearch, and also a fake `X-Forwarded-Proto` header. Use a list when you can.

##### Effect on Elasticsearch rules and the audit log

Elasticsearch gets the client address in the `X-Forwarded-For` header of the requests of the Kibana apps. The requests that ReadonlyREST for Kibana sends to Elasticsearch itself, for example at login, get it only when `elasticsearch.requestHeadersWhitelist` contains `x-forwarded-for`.

* The [`x_forwarded_for`](elasticsearch.md#x_forwarded_for) rule checks this address.
* The audit log writes this address. The [predefined serializers](details/audit.md#predefined-serializers) write it in the `xff` field. The [ECS serializer](details/audit.md#using-ecs-serializer) writes it in the `labels.x_forwarded_for` field. In a [configurable serializer](details/audit.md#using-configurable-serializer), use `{X_FORWARDED_FOR_HTTP_HEADER}`.

You do not change the Elasticsearch settings.

When an `x_forwarded_for` rule denies the requests of Kibana users, look at the client address in the audit log. If it is the address of a proxy, add the proxy to `readonlyrest_kbn.trusted_proxies`.

Kibana also writes one warning to its log at the first request that has an `X-Forwarded-For` header from a computer that the setting does not trust. The warning names the address of that computer.

##### Load balancer examples

**nginx**

nginx writes the header with the `proxy_set_header` directive:

```nginx
location / {
  proxy_pass https://kibana:5601;
  # Adds the address of the client to the end of the header of the request.
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  # Or replaces the header with the address of the client:
  # proxy_set_header X-Forwarded-For $remote_addr;
  proxy_set_header X-Forwarded-Proto $scheme;
}
```

Add the address of the nginx host, as Kibana sees it, to the list. When nginx runs on the Kibana host, add `127.0.0.1`. When `proxy_pass` uses the name `localhost`, nginx can also connect over the IPv6 loopback address, so add `::1` too:

```yaml
readonlyrest_kbn.trusted_proxies: ["127.0.0.1", "::1"]
```

**AWS Application Load Balancer**

The load balancer also sets `X-Forwarded-Proto`. Two attributes of the load balancer change `X-Forwarded-For`:

* `routing.http.xff_header_processing.mode`. Keep the default value `append`: the load balancer adds the address of the client to the end of the header. With `preserve`, the load balancer does not add the address, so a client can write any address. With `remove`, the load balancer removes the header, and Kibana sends the address of the load balancer.
* `routing.http.xff_client_port.enabled`. Keep the default value `false`. With `true`, each address has a port, for example `203.0.113.7:51234`. Elasticsearch cannot read an address with a port, so the `x_forwarded_for` rule does not allow the request.

The load balancer connects to Kibana from private addresses in its subnets. These addresses can change. Add the CIDR ranges of the load balancer subnets to the list:

```yaml
readonlyrest_kbn.trusted_proxies: ["10.0.1.0/24", "10.0.2.0/24"]
```

Kibana then trusts each host in these subnets, and such a host can write any address. Put the load balancer in subnets that hold no other hosts.


### Session Configuration

#### Session timeout

When a user logs in, ReadonlyREST writes an encrypted cookie in the browser. The session lifetime can be configured with the following key in `kibana.yml`:

```yaml
readonlyrest_kbn.session_timeout_minutes: 480 # defaults to 4320 (3 days)
```

This is a sliding inactivity window: each user action resets the clock. After `session_timeout_minutes` with no user action, ReadonlyREST ends the session and logs the user out of all Kibana tabs in the browser.

A user action is:

* A click, a key press or a mouse wheel event in a visible Kibana tab. The requests of the tab in the 60 seconds after the input also reset the clock, so a slow chart that loads after a click counts.
* A page load, for example a reload or a link to Kibana from another site.
* The browser Back or Forward button in a Kibana tab. Chrome and Edge 102 or later, Firefox 147 or later and Safari 26.2 or later report it. In an older browser, the button does not reset the clock, but the next click, key press or mouse wheel event does.

These requests do not reset the clock:

* Requests that a Kibana tab sends by itself, with no user input: dashboard auto-refresh, polls, the periodic refresh of the Dev Tools autocomplete data, and background requests of Kibana.
* Requests of a tab that is not visible.

**A dashboard on a screen with no input.** In earlier ReadonlyREST versions, dashboard auto-refresh kept a session open, so a kiosk or a wall display stayed logged in. Now such a screen logs out after `session_timeout_minutes`. To keep the screen logged in, reload the whole page in the browser, as F5 does, more often than `session_timeout_minutes`, for example with the auto-reload setting of the kiosk software or a browser extension. A longer `session_timeout_minutes` also keeps the screen logged in, but it applies to all users of the Kibana instance.

**Scripts and API requests.** The timeout applies as follows:

* A script that sends a copy of a browser's session cookie resets the clock of that browser session.
* A request with credentials in a header (Basic auth, an API key, a JWT) gets no session cookie, so the timeout does not apply to it.
* A login with a JWT in a URL query parameter gets a session cookie, so the timeout applies to it.

#### Automatic Session cleanup

**Sessions in memory.** Each Kibana node keeps sessions in its memory. Each `sessions_cleanup_interval`, the node deletes the expired sessions from its memory.

**Sessions in the session index.** When `readonlyrest_kbn.store_sessions_in_index` is `true`, a Kibana Task Manager task (`ror_session_cleanup`) also deletes sessions from the session index. Task Manager gives each run of the task to one Kibana node at a time. So with many Kibana nodes, only one node does the work.

The task deletes the expired sessions and the sessions that no Kibana node can decrypt, for example the sessions encrypted with an old `cookiePass`.

The task reads the index in passes. A pass reads all the sessions in the index, one batch for each run:

1. Each `sessions_cleanup_run_interval`, the task reads the next batch of at most `sessions_cleanup_batch_size` sessions.
2. After the last batch, the pass ends.
3. The next pass starts `sessions_cleanup_interval` after the start of the last pass. Until then, a run sends no request to Elasticsearch. When a pass takes more time than `sessions_cleanup_interval`, the next pass starts at the first run after the end of the pass.

After a Kibana restart, the pass continues where it stopped. When `sessions_cleanup_run_interval` changes, a new pass starts at the first run after the restart.

```yaml
readonlyrest_kbn.sessions_cleanup_interval: '12h'     # default: 1d
readonlyrest_kbn.sessions_cleanup_batch_size: 2000    # default: 1000
readonlyrest_kbn.sessions_cleanup_run_interval: '1m'  # default: 5m
```

##### Automatic Session cleanup options

| Setting | Default | Accepted values | Effect |
|---------|---------|-----------------|--------|
| `readonlyrest_kbn.sessions_cleanup_interval` | `1d` | A duration of at most 24 days in the units `s`, `m`, `h` or `d`, or their long forms, for example `1d`, `12h`, `3m`, `1 day` or `3hrs` | Sessions in memory: the time between two checks. Session index: the time from the start of a pass to the start of the next pass. |
| `readonlyrest_kbn.sessions_cleanup_batch_size` | `1000` | An integer from `1` to `10000` | The maximum number of sessions that one run of the task reads. |
| `readonlyrest_kbn.sessions_cleanup_run_interval` | `5m` | A number of seconds or minutes: `<n>s` or `<n>m`, for example `30s` or `5m`. `<n>` is a positive integer with no leading zero. | The time between two runs of the task. |

`sessions_cleanup_run_interval` accepts only seconds and minutes, because the Task Manager of Kibana 7.10 and older accepts only these units.

##### Notes for administrators

* **Load.** The Kibana node that runs the task decrypts each session of the batch. A pass over N sessions takes N / `sessions_cleanup_batch_size` runs, rounded up. With the default values, a pass over 10,000 sessions takes 10 runs (50 minutes), and the task reads at most 288,000 sessions a day. When the session index holds more sessions, increase `sessions_cleanup_batch_size` or decrease `sessions_cleanup_run_interval`.
* **`cookiePass` change.** After a `cookiePass` change, the task deletes the sessions that Kibana encrypted with the old value. A `cookiePass` change ends all sessions anyway, because Kibana encrypts the session cookie with the same password. During a rolling restart, the nodes with the old value and the nodes with the new value delete the sessions of the other group. The users of these sessions log in again.
* **One index, not an alias.** `readonlyrest_kbn.sessions_index_name` must name one index. With an alias over many indices, a pass can skip sessions. ReadonlyREST creates the session index as one index.
* **Clocks.** The clocks of the Kibana nodes can differ by up to 10 minutes. With a larger difference, a pass can start again from the beginning when the task moves to another node. Keep the clocks of the Kibana nodes in sync, for example with NTP.

#### Clearing session history

By default, all session data (search history, dev tool command history, etc.) is wiped from the browser whenever a new user logs in or a user changes tenancy. To override this behavior:

```yaml
readonlyrest_kbn.clearSessionOnEvents: ["never"]
```

Possible values: `"login"`, `"tenancyHop"`, `"never"`.

#### Cookie settings

ReadonlyREST sets the following security flags on every session cookie:

| Flag | Default | Notes |
|------|---------|-------|
| `HttpOnly` | `true` (always) | Cannot be disabled. |
| `Secure` | `true` when TLS is active | Automatically enabled when Kibana is configured with SSL, or when `readonlyrest_kbn.cookies.secure: true` is set explicitly (required for NGINX SSL termination). |
| `SameSite` | `Lax` | Configurable to `Strict` (recommended for management interfaces) or `None`. |

The following cookie attributes are configurable in `kibana.yml`:

| Setting | Default | Notes |
|---|---|---|
| `readonlyrest_kbn.cookieName` | `rorCookie` | Name of the session cookie. |
| `readonlyrest_kbn.cookiePass` | _(required)_ | Minimum 32-character secret used to encrypt the cookie. Required since ROR 1.51.0. |
| `readonlyrest_kbn.cookies.secure` | auto | Set to `true` to force the `Secure` flag when SSL is terminated at a reverse proxy (i.e. Kibana runs over plain HTTP internally). |
| `readonlyrest_kbn.cookies.sameSite` | `Lax` | Controls the `SameSite` attribute. Accepted values: `strict`, `lax`, `none`. Use `none` together with `secure: true` for cross-domain iframe embedding. |

Example `kibana.yml`:

```yaml
readonlyrest_kbn.cookieName: rorCookie
readonlyrest_kbn.cookiePass: <minimum-32-character-secret>
readonlyrest_kbn.cookies.sameSite: strict   # lax | strict | none
readonlyrest_kbn.cookies.secure: true       # explicit override for reverse-proxy setups
```

The `HttpOnly` flag is always set and cannot be disabled. The `Secure` flag is set automatically when Kibana is configured with SSL.

---

### Terminate Kibana on ES high-watermark

When enabled, Kibana will exit if the connected Elasticsearch cluster reports a disk high‑watermark condition. This is useful to prevent Kibana from running in a degraded state when Elasticsearch is unable to allocate shards due to insufficient disk space.

```yaml
# kibana.yml
# If set to true, Kibana will exit when Elasticsearch reports a disk high-watermark condition.
readonlyrest_kbn.diskThresholdVerificationEnabled: false  # default: true
```

## Authentication

ReadonlyREST Kibana supports several methods for authenticating users at the Kibana layer. When a user logs in through one of these methods, Kibana establishes a session and forwards the verified identity to Elasticsearch. On the Elasticsearch side, ReadonlyREST must be configured to trust this forwarded identity using the appropriate rule:

| Kibana authentication method | Required ROR ES rule |
|---|---|
| Proxy Auth | [`proxy_auth`](elasticsearch.md#proxy_auth) |
| SAML / OIDC | [`ror_kbn_authentication`](elasticsearch.md#ror_kbn_authentication), [`ror_kbn_authorization`](elasticsearch.md#ror_kbn_authorization), or [`ror_kbn_auth`](elasticsearch.md#ror_kbn_auth) |
| Standard login form (Basic auth) | No Kibana-level auth config needed — handled directly in ROR ES via `auth_key`, `ldap_authentication`, etc. |

This is why SAML and OIDC sections below each contain an "Elasticsearch side" configuration step: the two plugins must share a secret so the identity can flow securely between them.

### Proxy Auth

This feature will work in all ReadonlyREST editions.

ROR for Elasticsearch can delegate authentication to a reverse proxy which will enforce some kind of authentication, and pass the successfully authenticated user's name inside an `X-Forwarded-User` header.

> Today, it's possible to skip the regular ROR login form and use the "delegated authentication" technique in ROR for Kibana as well.

1. Configure ROR for ES to expect delegated authentication (see [`proxy_auth` rule](elasticsearch.md#proxy\_auth)) in ROR for ES documentation.
2. Open up `conf/kibana.yml` and add `readonlyrest_kbn.proxy_auth_passthrough: true`

Now ROR for Kibana will **skip the login form entirely**, and will only require that all incoming requests must carry an `X-Forwarded-User` header containing the user's name. Based on this identity, ROR for Kibana will build an encrypted cookie and handle your session normally.

#### Custom Logout link

This feature will work in all ReadonlyREST editions.

Normally, when a user presses the logout button in ROR for Kibana, it deletes the encrypted cookie that represents the user's identity and the login form is shown.

However, when the authentication is delegated to a proxy, the logout button needs to become a link to some URL capable to unregister the session a user-initiated within the proxy.

For this, ROR for Kibana offers a way to customize the logout button's URL:

1. Find a link that will delete the reverse proxy's user session
2. Open up `conf/kibana.yml` and add `readonlyrest_kbn.custom_logout_link: https://..../logout`

Now users who gained a session through delegated auth can also click on the logout button in ROR for Kibana and actually exit their session.

#### Custom Login link

This feature will work in all ReadonlyREST editions.

When you delegate authentication to an external service, you can tell ReadonlyREST to skip the classic login form entirely and redirect users to your proxy or identity provider's login screen.

To enable this:

1. Find your authentication proxy or identity provider login URL for the ROR app
2. Open up `conf/kibana.yml` and add `readonlyrest_kbn.custom_login_link: "https://../login"`

The advantage of this approach is a streamlined user experience for users that login with an external IdP. The disadvantage is that you give up the possibility to log in as a local user in ROR, as the login form will be always skipped.

#### Caveat

Enabling proxy auth passthrough will relax the requirement to provide a password. Therefore, don't enable this option if you don't make sure Kibana can **only be accessed through the reverse proxy\***.

### JWT Token Forwarding as URL Query Parameter

This feature will work in all ReadonlyREST editions.

As an alternative to typing in credentials in the standard login form, it is possible to create an authenticated Kibana session by passing a JWT token as a query parameter in a URL.

#### Configuration

To enable this feature in ReadonlyREST, you need to:

* Have JWT authentication configured in ReadonlyREST (modifying `readonlyrest.yml` or the cluster-wide settings UI in the Kibana plugin). [See how](elasticsearch.md#json-web-token-jwt-auth).
* Specify the query parameter name in `kibana.yml` by adding the line `readonlyrest_kbn.jwt_query_param: "jwt"` as a string, in our case "jwt".

#### In Action

Once Kibana is restarted, you will be able to navigate to a link like this:

```text
http://kibana:5601/login?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

The following will happen:

1. The Kibana plugin will forward the JWT token found in the query parameter into the `Authorization` header in a request to Elasticsearch.
2. Elasticsearch will cryptographically authenticate and resolve the user's identity from the JWT claims.
3. Kibana will write an encrypted cookie in your browser and use that from now on for the length of the authenticated session. From here onwards, the session management will be identical to the normal login form flow.
4. When the user presses logout, Kibana will delete the cookie and redirect you to the login form, or whatever link you configured as `readonlyrest_kbn.custom_logout_link`.

**Deep linking with JWT**

Because the identity is embedded in the link, and ReadonlyREST is able to authenticate the request on the fly, the JWT authentication can be used in conjunction with the `nextUrl` query parameter for sharing deep links inside Kibana apps.

**Anatomy of a JWT deep link**

```text
http://kibana:5601/login?jwt=<the-token>&nextUrl=urlEncode(<kibana-path>)
```

In JavaScript one can compose a JWT deep link as follows:

```javascript
var absoluteKibanaPath = '/app/kibana#/visualize/edit/28dcde30-2258-11e8-82a3-af58d04b3c02?_g=()';

var url = 'http://kibana:5601/login?jwt=' + 
           jwtToken + 
           '&nextUrl=' + 
           encodeURI(absoluteKibanaPath);

console.log("Final JWT deep link: " + url)
```

The result may look something like this:

```text
http://localhost:5601/login?nextUrl=%2Fapp%2Fkibana%23%2Fvisualize%2Fedit%2F28dcde30-2258-11e8-82a3-af58d04b3c02%3F_g%3D%28%29&jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ
```

### Embedding Kibana Dashboard or Visualization with an iframe and JWT Authentication 
([PRO](https://readonlyrest.com/pro))

You have the option to embed visualizations and dashboards inside iframes. For more information, refer to the [official Elastic documentation](https://www.elastic.co/guide/en/kibana/current/reporting-getting-started.html#embed-code).

To add JWT authentication, modify the iframe `src` attribute as follows:

Original iframe `src`:

```html
<iframe src="https://localhost:5601/s/default/app/dashboards#/view/722b74f0-b882-11e8-a6d9-e546fe2bba5f?embed=true&_g=()&_a=()" height="600" width="800"></iframe>
```

Modified iframe `src` with JWT:

```html
<iframe src="https://localhost:5601/s/default/app/dashboards?jwt=<the-token>#/view/722b74f0-b882-11e8-a6d9-e546fe2bba5f?embed=true&_g=()&_a=()" height="600" width="800"></iframe>
```

Replace <the-token> with your actual JWT token to enable authentication.

{% hint style="info" %}
For a cross-domain iframe, you need to set the cookie sameSite: none and secure: true. You can do this via the kibana.yml configuration file by setting `readonlyrest_kbn.cookies.secure: true` and `readonlyrest_kbn.cookies.sameSite: 'none'`.
{% endhint %}


### SAML
([Enterprise](https://readonlyrest.com/enterprise))


ReadonlyREST Enterprise supports service provider-initiated via SAML. This connector supports both SSO (single sign-on) and SLO (single log out). Here is how to configure it.

#### Configure ReadonlyREST ES bridge

In order for the user identity information to flow securely from Kibana to Elasticsearch, we need to set up the two plugins with a shared secret, that is: an arbitrarily long string.

#### Elasticsearch side

Edit `readonlyrest.yml`

```yaml
readonlyrest:
    access_control_rules:

    - name: "::KIBANA-SRV::"
      auth_key: kibana:kibana

    # ... all usual blocks of rules...

    - name: "ReadonlyREST Enterprise instance #1"
      ror_kbn_authentication:
        name: "kbn1"

    ror_kbn:
    - name: kbn1
      signature_key: "my_shared_secret_kibana1_(min 256 chars)" # <- use environmental variables for better security!
```

There are three rule types available, depending on what you want to achieve:
- [ror_kbn_authentication](elasticsearch.md#ror_kbn_authentication) (handles only authentication)
- [ror_kbn_authorization](elasticsearch.md#ror_kbn_authorization) (handles only authorization)
- [ror_kbn_auth](elasticsearch.md#ror_kbn_auth) (authentication + authorization in a single rule)

**⚠️IMPORTANT** Basic HTTP auth credentials for the Kibana server are **still needed** for now, due to how Kibana works.

#### Kibana side

Edit `kibana.yml` and append:

```yaml
readonlyrest_kbn.auth:
  signature_key: "my_shared_secret_kibana1(min 256 chars)"
  saml_serv1:
    enabled: true
    type: saml
    issuer: ror
    buttonName: "Partner's SSO Login"
    entryPoint: 'https://my-saml-idp/saml2/http-post/sso' # <-- identity Provider's URL, to request to sign on
    kibanaExternalHost: 'my.public.hostname.com' # <-- public URL used by the Identity Provider to call back Kibana with the "assertion" message
    protocol: http # <-- is the Kibana server listening for "http" "https" connections? Default: http
    usernameParameter: 'nameID'
    groupsParameter: 'memberOf'
    logoutUrl: 'https://my-saml-idp/saml2/http-post/slo'
    cert: /etc/ror/integration/certs/dag.crt # <-- It can be also provided a string value 
    
    # OPTIONAL, advanced parameters
    # decryptionCert: /etc/ror/integration/certs/pub.crt
    # decryptionPvk: /etc/ror/integration/certs/decrypt_pvk.crt
    # issuer: saml_sso_idp
```

* `issuer`: issuer string to supply to identity provider during sign-on request. Defaults to 'ror'
* `disableRequestedAuthnContext`: if truthy, do not request a specific authentication context. This is known to help when authenticating against Active Directory (AD FS) servers.
* `decryptionPvk`: Service Provider Private Key. A private key will be used to attempt to decrypt any encrypted assertions that are received.
* `cert`: The downloadable certificate in IDP Metadata (file, absolute path) or single line string value

For advanced SAML options, see [passport-saml documentation](https://github.com/bergie/passport-saml).

#### Identity provider side

1. Enter the settings of your identity provider, and create a new app.
2. Configure it using the information found by connecting to `http://my.public.hostname.com/ror_kbn_saml_serv1/metadata.xml`

Example response:

```xml
<?xml version="1.0"?>
<EntityDescriptor xmlns="urn:oasis:names:tc:SAML:2.0:metadata" xmlns:ds="http://www.w3.org/2000/09/xmldsig#" entityID="onelogin_saml" ID="onelogin_saml">
  <SPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Location="http://my.public.hostname.com/ror_kbn/notifylogout"/>
    <NameIDFormat>urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress</NameIDFormat>
    <AssertionConsumerService index="1" isDefault="true" Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Location="http://my.public.hostname.com/ror_kbn/assert"/>
  </SPSSODescriptor>
</EntityDescriptor>
```

1. Create some users and some groups in the identity provider app
2. Check the user profile parameter names that the identity provider uses during the assertion callback ( **TIP**: set Kibana in debug mode so ReadonlyREST will print the user profile).
3. Match the name of the parameter used by the identity provider to carry the unique user ID (in the assertion message) to the `usernameParameter` kibana YAML setting.
4. If you want to use SAML for authorization, take care of matching also the `groupsParameter` to the parameter name found in the assertion message to the kibana YAML setting.

#### Usage with Active Directory Federation Services

To work properly with ADFS, ensure that you add the following to the configuration:

```yaml
readonlyrest_kbn:
   auth:
      saml_adfs:
              authnContext: "http://schemas.microsoft.com/ws/2008/06/identity/authenticationmethod/windows" # Name identifier format to request auth context.`
              identifierFormat: null # Name identifier format to request from identity provider.`
              [...]
```

#### Additional Parameters
When configuring SAML authentication in ReadonlyREST Enterprise, you can provide additional parameters to customize the behavior of the SAML service provider integration. 
These parameters allow for fine-tuning the SAML integration to work with various identity providers and specific configurations

You can find a list of all supported parameters in the [Passport-SAML Configuration Parameters documentation](https://github.com/node-saml/passport-saml/tree/3.x?tab=readme-ov-file#config-parameter-details)

```yaml
readonlyrest_kbn:
   auth:
      saml_serv1:
              audience: "https://sp.example.com/metadata"`
              [...]
```


### OpenID Connect (OIDC)
([Enterprise](https://readonlyrest.com/enterprise))

This feature will work in ReadonlyREST Enterprise.

ReadonlyREST Enterprise supports OpenID Connect for both authentication and authorization.

Here is how to configure it.

#### Configure ReadonlyREST ES bridge

This part is identical as seen in SAML connectors. In order for the user identity information to flow securely from Kibana to Elasticsearch, we need to set up the two plugins with a shared secret, that is: an arbitrarily long string.

#### Elasticsearch side

Edit `readonlyrest.yml`

```yaml
readonlyrest:
    access_control_rules:

    - name: "::KIBANA-SRV::"
      auth_key: kibana:kibana

    # ... all usual blocks of rules...

    - name: "ReadonlyREST Enterprise instance #1"
      ror_kbn_authentication:
        name: "kbn1"

    ror_kbn:
    - name: kbn1
      signature_key: "my_shared_secret_kibana1_(min 256 chars)" # <- use environmental variables for better security!
```

**⚠️IMPORTANT** the Basic HTTP auth credentials for the Kibana server are **still needed** for now, due to how Kibana works.

If you have configured OIDC with the `groupsParameter` ( _See below_ ), you can also restrict ACL to specific groups:

```yaml
readonlyrest:
    access_control_rules:

    - name: "::KIBANA-SRV::"
      auth_key: kibana:kibana

    # ... all usual blocks of rules...

    - name: "ReadonlyREST Enterprise instance #1 for group 1"
      ror_kbn_auth:
        name: "kbn1"
        groups_any_of: ["group1"]

    - name: "ReadonlyREST Enterprise instance #1 for group 2"
      ror_kbn_auth:
        name: "kbn1"
        groups_any_of: ["group2"]

    ror_kbn:
    - name: kbn1
      signature_key: "my_shared_secret_kibana1_(min 256 chars)" # <- use environmental variables for better security!
```

You may also use any custom claim from the OIDC `userinfo` token in ACL rules by using `{{jwt:assertion.<path_to_your_claim>}}` syntax. See the [Dynamic variables from JWT claims section](elasticsearch.md#usage-examples) for more information. ( **TIP** : Do not forget the `assertion` prefix in front of you jsonpath. )

#### Kibana side

We will assume the OpenID identity provider responds to port 8080 of localhost. In our example, we used Keycloak, an open-source implementation of OpenID Connect identity provide.

Edit `kibana.yml` and append:

```yaml
readonlyrest_kbn.auth:
  signature_key: "my_shared_secret_kibana1(min 256 chars)"
  oidc_kc: 
    buttonName: "KeyCloak OpenID"
    type: "oidc"
    issuer: 'http://localhost:8080/auth/realms/ror'
    authorizationURL: 'http://localhost:8080/auth/realms/ror/protocol/openid-connect/auth'
    tokenURL: 'http://localhost:8080/auth/realms/ror/protocol/openid-connect/token'
    userInfoURL: 'http://localhost:8080/auth/realms/ror/protocol/openid-connect/userinfo'
    clientID: 'ror_oidc'
    clientSecret: '9f1d39c8-a211-460a-84b6-0a4a1499c455'
    scope: 'openid profile roles role_list email'
    usernameParameter: 'preferred_username'
    groupsParameter: 'groups'
    kibanaExternalHost: 'localhost:5601'
    logoutUrl: 'http://localhost:8080/auth/realms/ror/protocol/openid-connect/logout'
    jwksURL: 'http://localhost:8080/auth/realms/ror/protocol/openid-connect/certs'
```

#### Identity provider side

1. Enter the settings interface of your identity provider, and create a new OpenID app.
2. The redirect URL should be configured as `http://localhost:5601/*` assuming Kibana is listening on localhost and on the default port.
3. Create some users and some groups in the identity provider if not present.
4. Check the user profile parameter names that the identity provider uses during the assertion callback ( **TIP**: set `readonlyrest_kbn.logLevel: debug` in kibana.yml, so you will see the user profile how it's received from the identity provider right in the logs).
5. Match the name of the parameter used by the identity provider to carry the unique user ID (in the assertion message) to the `usernameParameter` kibana YAML setting.
6. If you want to use OpenID for authorization, take care of matching also the `groupsParameter` to the parameter name found in the assertion message to the kibana YAML setting. ( **TIP**: the `groupsParameter` must be present in the `userinfo` token of your OIDC provider.)
7. If Kibana is accessed through a reverse proxy, kibanaExternalHost should be configured with the external hostname. if omitted, the default value is equal to `server.host:server.port` defined in kibana.yml. ( This parameter can be used also when Kibana is bound to 0.0.0.0, for example, if using docker.)

#### Client Authentication Methods

You can configure how the ReadonlyREST Kibana plugin sends `client_id` and `client_secret` to the identity provider using the option 

```yaml
readonlyrest_kbn:
   auth:
      oidc_kc:
         tokenEndpointAuthMethod: 'client_secret_post'  #Available options: client_secret_basic (default) or client_secret_post
              [...]
``` 

There are two available methods for authentication:

1. **client_secret_basic** (default): The `client_id` and `client_secret` are sent using the Authorization header, as specified in [RFC 6749, Section 2.3.1](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1). Before sending, the `client_id` and `client_secret` are encoded.
2. **client_secret_post**: The `client_id` and `client_secret` are included in the request body, following the guidelines in [RFC 6749, Section 2.3.1](https://datatracker.ietf.org/doc/html/rfc6749#section-2.3.1). In this method, the `client_id` and `client_secret` are not encoded before being sent. Choose this method when the OpenID Connect provider, such as [lemonLDAP::NG](https://lemonldap-ng.org/), cannot decode the encoded values.

The following description explains the available options for the setting:

#### User Info Source Methods

You can configure where the ReadonlyREST Kibana plugin obtains the OIDC user profile information using the `userInfoSource` option in the `readonlyrest_kbn.auth.oidc_kc` block. There are three available methods:

1. **user_info_endpoint** (default):  
   When set to `user_info_endpoint`, the plugin makes an additional call to the URL specified under `userInfoURL` to retrieve the most up-to-date user profile information from the OIDC provider.

2. **access_token**:  
   When set to `access_token`, the plugin extracts the user profile information directly from the access token.
3. **id_token**:  
   When set to `id_token`, the plugin extracts the user profile information directly from the ID token.

For example, you can configure it as follows:

```yaml
readonlyrest_kbn:
   auth:
      oidc_kc:
         userInfoSource: 'access_token'  # Available options: 'user_info_endpoint' (default), 'access_token', 'id_token'
```


#### Additional Parameters
When configuring OpenID Connect (OIDC) in ReadonlyREST Enterprise, you can provide additional parameters to customize the behavior of the OIDC client and issuer. These parameters allow for fine-tuning the OIDC integration to work with various providers and specific configurations.
These additional parameters allow you to solve complex authentication scenarios, work with non-standard OIDC providers, and fine-tune the security and performance characteristics of your OIDC integration.

##### Issuer Additional Parameters
You can find a list of all supported parameters:

For Kibana 7.12.0 and above: [documentation](https://github.com/panva/openid-client/tree/v5.7.1/docs#new-issuermetadata)

For Kibana below 7.12.0: [documentation](https://github.com/panva/openid-client/tree/v4.9.1/docs#new-issuermetadata)

```yaml
readonlyrest_kbn.auth:
   oidc_kc:
      [...]
      issuerAdditionalParameters:
         metadata:
            token_endpoint: 'https://custom-token-endpoint'
            jwks_uri: 'https://custom-jwks-uri'
```

#### Clock skew tolerance
You can configure the clock tolerance (in seconds) to account for potential time discrepancies between the Kibana server and the OpenID Connect provider. This setting helps prevent authentication failures due to minor time differences.

```yaml
readonlyrest_kbn.auth:
   oidc_kc:
      [...]
      clockToleranceSeconds: 5  # Default is 0 seconds
```

##### Client Additional Parameters
You can find a list of all supported parameters:

For Kibana 7.12.0 and above: [documentation](https://github.com/panva/openid-client/tree/v5.x/docs#new-clientmetadata-jwks-options)

For Kibana below 7.12.0: [documentation](https://github.com/panva/openid-client/tree/v4.x/docs#new-clientmetadata-jwks-options)

```yaml
readonlyrest_kbn.auth:
   oidc_kc:
      [...]
      clientAdditionalParameters:
        metadata:
          response_types: ['code']
          redirect_uris: ['https://my-app/callback']
        jwks:
           keys:
           - kty: 'RSA'
             use: 'sig'
             alg: 'RS256'
             kid: 'key1'
             n: 'PLACEHOLDER_TO_CHANGE_INTO_REAL_CERTIFICATE'
             e: 'AQAB'
        options:
          additionalAuthorizedParties: 'my-app'
```


### Impersonation

Impersonation lets you use Kibana as another user, so you can check what that user can see and do. The [impersonation guide](examples/impersonation/README.md) explains how it works and how to use it, and [Configuring impersonation](examples/impersonation/configuring-impersonation.md) describes the settings it depends on.


## Multi-tenancy

### Multi-tenancy Kibana 
([Enterprise](https://readonlyrest.com/enterprise))

ReadonlyREST Enterprise is capable of going beyond multi-user. Users or groups can be isolated into tenancies, so their dashboards and configurations won't mix. Behind each tenancy, there is a kibana index.

#### What is a kibana index?

In the vanilla Kibana, all the configuration objects are stored under an Elasticsearch index called `.kibana`, but with ReadonlyREST Enterprise installed, you can dynamically route Kibana into reading and writing to other indices entirely, for example `.kibana_tenancy1`. So when "tenancy1" is selected from the UI, Kibana hard reloads and all settings, dashboards, and visualizations are (potentially) different.

A user can be associated to multiple tenancies, and if so, will be presented with a tenancy switcher in the UI. ![image](https://github.com/beshu-tech/readonlyrest-docs/assets/1327189/b07d27d3-310c-4754-a5c5-21b0fe3f3d45)

Using this tool, they can hop between tenancies. Keep in mind that the ACL evaluation is slightly different when multi tenancy is activated: if a tenancy is selected, only blocks without `kibana.index` rule, or with the `kibana.index` [rule](https://docs.readonlyrest.com/elasticsearch#kibana) matching to the current teancy name will be evaluated.

In ReadonlyREST Enterprise, multi-tenancy is activated by default. But if you want it to behave as in PRO/Free editions, you can disable it by writing into `kibana.yml`:

```yml
readonlyrest_kbn.multiTenancyEnabled: false
```

### Configuring Multi-tenancy 
([Enterprise](https://readonlyrest.com/enterprise))

You can configure an ACL in multi tenancy mode by adding a few ACL blocks containing the `kibana.index` [rule](https://docs.readonlyrest.com/elasticsearch#kibana). See examples and further explanation under our [multi-tenancy guide](examples/multitenancy\_guide.md).

### Extending the Kibana API with the x-ror-tenancy-id header
([Enterprise](https://readonlyrest.com/enterprise))

To target a specific tenant when making a [Kibana API](https://www.elastic.co/guide/en/kibana/current/api.html) request, include the custom HTTP header `x-ror-tenancy-id`. The value of this header should match one of the [groups rules](elasticsearch.md#groups-rules) id defined in your ACL configuration. The first group defined in the ACL for a specific user is used as the default tenancy id.

example usage:

```bash
curl -X GET "http://localhost:5601/api/saved_objects/_find?type=dashboard" \
  -H "kbn-xsrf: true" \
  -H "x-ror-tenancy-id: marketing-team"
```

#### No authentication rule defined

The “problem with the configuration of authentication” error message is presented in ReadonlyREST Free/PRO/Enterprise when the login request is checked by the ACL and gets accepted by an ACL block with no authentication rule in it.

An example of this would be:

```yaml
readonlyrest:
   access_control_rules:
   - name: "LDAP Auth"
     ldap_authentication: ...
   
   - name: "Allow requests from localhost"
     hosts: ["127.0.0.1"]
```

Imagine you run Elasticsearch and Kibana on the same host:

* the Kibana user login request comes to Elasticsearch
* Credentials are wrong, and the first block does not match
* The second block is then evaluated, and the request is allowed because of its origin IP

As you can see, Elasticsearch has no user-related information (metadata) to return to Kibana, and the error “problem with the configuration of authentication ” is shown.

In general, we highly discourage implementing access control using origin IPs alone, users should set up SSL, Basic HTTP auth in their agents in any case, even on localhost. The `hosts` rule would then be an extra protection.

If this is not possible for very important reasons, then we would prevent any Kibana-originated request to match that rule by using the negated form of the [headers rule](elasticsearch.md#headers). I.e.

readonlyrest.yml

```yaml
- name: "Allow requests from localhost"
  hosts: ["127.0.0.1"]
  headers: [ "~x-from-kibana:true" ]
```

kibana.yml (append)

```yaml
elasticsearch.customHeaders:  {"x-from-kibana":"true"}
```

### Tenancy index templating 
([Enterprise](https://readonlyrest.com/enterprise))

This feature will work only with ReadonlyREST Enterprise

When a tenant logs in for the first time, ReadonlyREST Enterprise will create the kibana index associated to the tenancy as per ACL. For example, it will create and initialize the ".kibana\_user1" index, where the tenant "user1" will store all the ["saved objects"](https://www.elastic.co/guide/en/kibana/current/managing-saved-objects.html), that is: visualizations, dashboards, spaces, settings, data views, etc.

The problem is that user1, and any other new users would login for the first time in to a completely blank Kibana. This is a bigger problem for a read-only tenant (`kibana.access: ro`), because its users cannot create their own dashboards.

To fix this, ReadonlyREST Enterprise offers the possibility for administrators to create and curate a template kibana index from which all the Kibana objects will be copied over to the newly initialised tenancy. The objects in the templating index will be copied every time the user logs in (or changes tenancy with the tenancy selector), and **if the objects were already present, they will be overwritten**.

The object overwrite is desirable because administrators would like to improve and enrich the content of the template tenancy over time, and these enhancements need to be propagated to the tenants.

If the tenants were not read-only, and created other objects of their own (e.g. another space, another dashboard), these won't be deleted.

#### Reset tenancy to template

If you add `readonlyrest_kbn.resetKibanaIndexToTemplate: true` to `kibana.yml` your tenants will get their index deleted and reinitialized to the content in the kibana template index specified in `readonlyrest_kbn.kibanaIndexTemplate` every time they log in, or change tenancy using the tenancy selector.

The reset tenancy to template only works if a valid kibana index template is specified.

#### How to use tenancy templating

An administrator will need to create the template tenancy, populate it with the default Kibana objects (index-patterns, dashboards) and configure ReadonlyREST Enterprise to take the index template it in use. Let's see this step by step:

##### Create the template tenancy

Let's start to add to our access control list (found in $ES\_PATH\_CONF/config/readonlyrest.yml, or ReadonlyREST App in Kibana) a local user "administrator" that will belong to two tenancies: the default one (stored in .kibana index), and the template one (stored in .kibana\_template index).

```yaml
readonlyrest:
  audit:
    enabled: true
    outputs:
    - type: index

  access_control_rules:

  - name: "::KIBANA-SRV::"
    auth_key: kibana:kibana
    verbosity: error

  - name: "Admin Tenancy"
    groups_any_of: ["Admins"]
    verbosity: error
    kibana:
      access: admin
      index: ".kibana"

  - name: "Template Tenancy"
    groups_any_of: ["Template"]
    verbosity: error
    kibana:
      access: admin
      index: ".kibana_template"

  users:
  - username: administrator
    auth_key: administrator:dev
    groups: ["Admins", "Template"] # can hop between two tenancies with top-left drop-down menu
```

NB: If you know what you are doing, you can add a tenancy with kibana\_index: ".kibana\_template" adding a LDAP/SAML group to your administrative user.

#### Configure the template tenancy

Now login as administrator in Kibana, hop into the "Template" tenancy, and start configuring the default saved objects for your future tenants: add all the data views, create or import all the dashboards you want.

#### Configure the template tenancy index in ReadonlyREST Enterprise

Open kibana.yml and add the following line:

```yaml
readonlyrest_kbn.kibanaIndexTemplate: ".kibana_template"
```

Now, ReadonlyREST Enterprise will look for the ".kibana\_template" index, and try to copy over all its documents every time a new kibana index is initialised to support a new tenancy.

#### Try it out

Restart Kibana with the new setting. Add a new tenancy to the ACL:

```yaml
readonlyrest:
  audit:
    enabled: true
    outputs:
    - type: index

  access_control_rules:

  - name: "::KIBANA-SRV::"
    auth_key: kibana:kibana
    verbosity: error

  - name: "Admin Tenancy"
    groups_any_of: ["Admins"]
    verbosity: error
    kibana:
      access: admin
      index: ".kibana"

  - name: "Template Tenancy"
    groups_any_of: ["Template"]
    verbosity: error
    kibana:
      access: admin
      index: ".kibana_template"

  # Newly added tenant!
  - name: user1
    auth_key: user1:passwd
    kibana:
      access: rw
      index: ".kibana_user1"

  users:
  - username: administrator
    auth_key: administrator:dev
    groups: ["Admins", "Template"] # can hop between two tenancies with top-left drop-down menu

```

Now try to login as user1, and ReadonlyREST Enterprise should initialize the index ".kibana\_user1" with all the index patterns and dashboards contained in the template tenancy.


### Tenant index configuration

You can configure the `number_of_shards` and `number_of_replicas` for the tenant index via the `kibana.yml` file, allowing you to override the default index settings. This can be particularly useful in a single-node environment.
```yaml
readonlyrest_kbn.tenantIndex.number_of_shards: 1
readonlyrest_kbn.tenantIndex.number_of_replicas: 0
```

{% hint style="warning" %}
These settings will overwrite the index template settings.
{% endhint %}


## UI Customization

### Hiding Kibana Apps 
([PRO](https://readonlyrest.com/pro))


Previously we needed to keep track and document all Kibana app IDs, and you had to look them up all the time. Now we made it simpler by letting you type the apps and submenu titles exactly as you see them in the UI.

For example, this is how you hide the whole Enterprise Search submenu.

![kibana\_hide\_apps: \["Enterprise Search"\]](<.gitbook/assets/image (2).png>)

And this is how you hide only one app from the Enterprise Search menu:

![kibana\_hide\_apps: \["Enterprise Search|Workplace Search"\]](<.gitbook/assets/image (3).png>)

More generally, either of these two ways will work:

```yaml
kibana:
  hide_apps: [ "<submenu-title>" ]
```

```yaml
kibana:
  hide_apps: [ "<submenu-title|app-title>" ]
```

For example, the following is a valid rule:

```yaml
kibana:
  hide_apps: [ "Security", "Management|Stack Management", "Enterprise Search" ]
```

There is also a way to use regular expression as a `kibana.hide_apps` value

for example, you can hide all submenus except for the specific app

```yaml
kibana:
  hide_apps: [ "/^Analytics\\|(?!(Maps)$).*$/"]
```

In this case, all analytics apps will be hidden except `Maps`

**⚠️IMPORTANT** Pipe operator needs to be escaped correctly when it's declared in the regular expression `\\|`. The regular expression must be declared between double quote `"/<regular-expression/"`

You can also hide all submenus except specified values

```yaml
kibana:
  hide_apps: ["/^(?!(Analytics|Management).*$).*$/"]
```

In this case, everything except of `Analytics` and `Management`, will submenus will be hidden

**⚠️IMPORTANT** In this case `|` is treated as logical `or` operator, that's why it shouldn't be escaped

To check all regular expressions available options, check the [regular expressions syntax cheatsheet](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular\_Expressions/Cheatsheet)

#### Hiding Kibana management apps

There is an option to hide specific management apps. You can declare hide\_apps value like:

```yaml
hide_apps: [ "<submenu-title|app-title|management-submenu-title|management-app-title>" ]

```

* To hide a single management application, you can use:

```yaml
kibana:
  hide_apps: [ "Management|Stack Management|Kibana|Tags" ]
```

In this case, only the Stack Management Tags application will be hidden

* To hide all management Kibana section applications, you can use:

```yaml
kibana:
  hide_apps: [ "/^Management\\|Stack Management\\|(?!(Kibana)|$).*$/" ]
```

In this case, all Stack Management Kibana sections will be hidden

* To hide all management Kibana section applications except selected, you can use

```yaml
kibana:
  hide_apps: ["/^Management\\|Stack Management\\|Kibana\\|(?!(Data Views|Tags)$).*$/"]
```

In this case, all Stack Management Kibana section apps except Data Views and Tags will be hidden

* To hide all management applications except selected, you can use

```yaml
kibana:
  hide_apps: ["/^Management\\|Stack Management\\|(?!(Kibana)|$).*$/", "/^Management\\|Stack Management\\|Kibana\\|(?!(Data Views|Tags)$).*$/"]
```

In this case, all Stack Management apps except Data Views and Tags will be hidden

### Hiding ReadonlyREST menu elements

This feature will work in ReadonlyREST PRO and Enterprise.

To hide the `Manage Kibana` button for the specific user you need to provide `ROR Manage Kibana` value into a `kibana.hide_apps`

```yaml
kibana:
  hide_apps: [ "ROR Manage Kibana" ]
```

To hide the `Edit security settings` button for the specific user you need to provide `ROR Security Settings` or `readonlyrest_kbn` value into a `kibana.hide_apps`

```yaml
kibana:
  hide_apps: [ "ROR Security Settings" ]
```

![Hiding ReadonlyREST menu elements](.gitbook/assets/hiding\_readonlyrest\_menu\_elements.png)

### Login screen tweaking 
([PRO](https://readonlyrest.com/pro))

These features will work with ReadonlyREST PRO and Enterprise.

It is possible to customize the look of the login screen.

#### Two column layout

By default, the login form appears in a single-column view. ![one column](blob:https://imgur.com/f7514ca2-7f8f-4f96-aecd-09e7ea636b62)

But once the title and subtitle are configured, it will switch to two columns to make room for the new text.

```yaml
readonlyrest_kbn.login_title: "Some Title"
readonlyrest_kbn.login_subtitle: "Longer text <b>any HTML is supported<b/> including ifrmaes"
```

![two columns](https://i.imgur.com/Sqf1GIL.png)

#### Add your company logo

It's recommended to use a transparent PNG, negative logo. Ideally a white foreground, and transparent background.

Open `config/kibana.yml` and append the following:

```yaml
readonlyrest_kbn.login_custom_logo: 'https://.../logo.png'
```

To incorporate your personalized logo into the login page, place your image file within the `<YOUR_ROOT_DIRECTORY>/kibana/plugins/readonlyrestkbn/public/assets directory`. Then, proceed by appending the following code snippet to `kibana.yml`:

```yaml
readonlyrest_kbn.login_custom_logo: '/pkp/legacy/web/assets/<YOUR_LOGO>'
```

Your personalized logo can be in any format [supported by web browsers](https://developer.mozilla.org/en-US/docs/Web/Media/Formats/Image_types). The maximum file size varies depending on the browser you're using. We recommend keeping them smaller, with a maximum size of 500KB, to maintain optimal page load speed.

#### Add custom CSS/JS

##### Inject via HTML code

You have the opportunity to inject HTML code right before the closing head tag (`</head>`).

Open `config/kibana.yml` and append the following:

```yaml
readonlyrest_kbn.login_html_head_inject: '<style> * { color:red; }</style>'
```

##### Inject via JS file

There is an option to inject JavaScript file before the login screen is rendered.

Open `config/kibana.yml` and append the following:

```yaml
readonlyrest_kbn.login_html_head_inject: '<ABSOLUTE_PATH_TO_CUSTOM_JS_FILE>'
```

##### Inject via CSS file

There is an option to inject CSS file before the login screen is rendered.

```yaml
readonlyrest_kbn.login_custom_css_inject_file: '<ABSOLUTE_PATH_TO_CUSTOM_CSS_FILE>'
```


### Kibana UI tweaking 
([Enterprise](https://readonlyrest.com/enterprise))

This feature will work with ReadonlyREST Enterprise

It's possible to inject custom CSS and Javascript to achieve a customized user experience for your users/tenants.

#### Inject custom CSS in Kibana

Open `config/kibana.yml` and append the following:

```yaml
readonlyrest_kbn.kibana_custom_css_inject: '.global-nav, kbnGlobalNav { background-color: green }'
```

Alternatively, it's possible to load the CSS from a file in the filesystem:

```yaml
readonlyrest_kbn.kibana_custom_css_inject_file: '/tmp/custom.css'
```

**⚠️IMPORTANT** If you use relative paths, you end up pointing to kibana home, i.e. `readonlyrest_kbn.kibana_custom_css_inject_file: 'config/custom.css'` will refer to `$KBN_HOME/config/custom.css` which is the same directory where `kibana.yml` can normally be found.

#### Inject custom JS in Kibana

```yaml
readonlyrest_kbn.kibana_custom_js_inject: '$(".global-nav__logo").hide(); alert("hello!")'
```

Alternatively, it's possible to load the JS from a file in the filesystem:

```yaml
readonlyrest_kbn.kibana_custom_js_inject_file: '/tmp/custom.js'
```

**⚠️IMPORTANT** If you use relative paths, you end up pointing to kibana home, i.e. `readonlyrest_kbn.kibana_custom_js_inject: 'config/custom.js'` will refer to `$KBN_HOME/config/custom.js` which is the same directory where `kibana.yml` can normally be found.


### Custom middleware 
([Enterprise](https://readonlyrest.com/enterprise))

Sometimes, Enterprise users might need more flexibility and customize the plugin behavior to adjust the product to the business needs. There are two options to declare the custom middleware:

* JS file: `readonlyrest_kbn.custom_middleware_inject_file: '/path/to/your/file.js'` // You can also use a relative path here. It's relative to the kibana root folder
* Inline: `readonlyrest_kbn.custom_middleware_inject: 'function test(req, res, next) {logger.debug("custom middleware called"); next()}'`

Visit the [Custom middleware](examples/custom-middleware/) to know more.

Declare the middleware in one of these forms:

* Function declaration: `function NAME(req, res, next) { ... }`. You can also use `async function NAME(req, res, next) { ... }`.
* Function expression with `var`: `var NAME = function (req, res, next) { ... }`.

Do not declare the middleware with `const` or `let`. The plugin rejects these forms.

From ReadonlyREST version 1.74.0, if the plugin cannot load the middleware, or the middleware throws an error before it calls `next()` or sends a response, the plugin writes the error to the Kibana log. Then the request ends with an error response.

From ReadonlyREST version 1.74.0, the plugin runs the middleware code again for each request, in a new function scope. Thus, a top-level variable does not keep its value between requests. This applies to all Kibana versions. To keep a value between requests, for example a token cache or a counter, put it on `global`:

```javascript
global.myCache = global.myCache || {};

function myMiddleware(req, res, next) {
  // global.myCache keeps its content between requests
  next();
}
```

In this example, `var myCache = myCache || {};` gives an empty cache on each request.

Kibana 9.6.0 and later starts Node.js with the `--disallow-code-generation-from-strings` flag by default. On these Kibana versions, your middleware cannot use `eval`, `new Function`, or libraries that use them.



## Audit dashboard

This feature will work in all ReadonlyREST editions.

The Elasticsearch plugin audit feature is widely described in [📖docs for the Elasticsearch plugin](elasticsearch.md#audit). The Kibana plugin has a predefined dashboard representing collected audit data.

### Loading visualization

In the _Audit_ tab of the ReadonlyREST Kibana app, there is a button that automatically creates a dashboard with some audit log-specific visualizations.

![audit log tab](<.gitbook/assets/audit\_tab (1) (1).png>)

Click the _Load_ button to load the dashboard and visualizations. An _Override_ checkbox allows reloading the default dashboard and visualizations. It will override any previously loaded audit log dashboard.

![loading visualization](<.gitbook/assets/load\_audit\_dashboard (1) (1) (1) (1) (4) (6) (7) (10) (15).png>)

In detail, this feature creates three Kibana "saved objects":

* an index pattern for `readonlyrest_audit-*`
* a dashboard called `ReadonlyREST Audit Log`
* some visualizations

### Dashboard

The audit log dashboard, by default, has only a few basic visualizations. They cover security, access logs, and performance metrics.

