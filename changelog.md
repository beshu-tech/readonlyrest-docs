<!-- AUTO-GENERATED from changelog/*.yaml by ror-api — do not edit by hand; maintainers edit the per-version YAMLs in changelog/. -->

# Changelog

### (2026-12-23) What's new in **ROR 1.74.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-137199">CVE-2026-137199</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-140008">CVE-2026-140008</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-140238">CVE-2026-140238</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-137201">CVE-2026-137201</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-139876">CVE-2026-139876</a></summary>

This release addresses five security vulnerabilities affecting the Kibana side of the ROR plugin. We recommend upgrading the ROR Kibana plugin to 1.74.0 to stay protected.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES|KBN) ROR Docker images: <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-61801">CVE-2026-61801</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-47906">CVE-2025-47906</a>. The ROR Elasticsearch images also have a mitigation for <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-114938">CVE-2026-114938</a></summary>

The ROR Docker images for both Elasticsearch and Kibana have been rebuilt to fix CVE-2026-61801 and CVE-2025-47906. The Elasticsearch images additionally include a mitigation for CVE-2026-114938. If you deploy ROR via Docker, pull the updated 1.74.0 images.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-142441">CVE-2026-142441</a> to <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-142452">CVE-2026-142452</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147423">CVE-2026-147423</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147407">CVE-2026-147407</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147427">CVE-2026-147427</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147405">CVE-2026-147405</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147426">CVE-2026-147426</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147409">CVE-2026-147409</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147420">CVE-2026-147420</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-147431">CVE-2026-147431</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-142546">CVE-2026-142546</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-103617">CVE-2026-103617</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59171">CVE-2026-59171</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110879">CVE-2026-110879</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-113602">CVE-2026-113602</a></summary>

A batch of security vulnerabilities affecting the Elasticsearch side of the ROR plugin is fixed in this release. Upgrade the ROR Elasticsearch plugin to 1.74.0 to pick up these fixes.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) When Kibana logs out a user after a ROR settings change, it first logs the reason</summary>

When a ROR settings change forces Kibana to log a user out, the reason is now written to the Kibana log before the logout happens. This makes it easier to diagnose unexpected logouts in production.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) After an in-place Kibana upgrade, Kibana no longer runs a full saved objects migration for each request with basic auth</summary>

After upgrading Kibana in place, requests authenticated with basic auth could trigger a full saved objects migration on every call, causing severe slowdowns. ROR now avoids this, so basic auth requests are handled normally after an upgrade.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A DELETE, GET or OPTIONS request with a body to a path of <code>readonlyrest_kbn.whitelistedPaths</code> now reaches Kibana with its full body</summary>

Requests using DELETE, GET or OPTIONS that carry a body and target a path listed in `readonlyrest_kbn.whitelistedPaths` are now forwarded to Kibana with the body intact, instead of having it stripped.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Users with <code>ro</code> or <code>ro_strict</code> access can add and remove filters in the filter bar</summary>

Read-only users (`ro` and `ro_strict`) can now add and remove filters in Kibana's filter bar again, which was previously blocked.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) On Kibana 8.14.0 and later, the Dashboards app stays visible when <a href="https://docs.readonlyrest.com/kibana#hiding-kibana-apps"><code>hide_apps</code></a> allows <code>Analytics|Dashboard</code></summary>

On Kibana 8.14.0 and newer, the Dashboards app was being hidden even when `hide_apps` permitted `Analytics|Dashboard`. The app now stays visible as configured.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) For users with <code>ro</code> or <code>ro_strict</code> access, ROR no longer shows Kibana features that the Kibana Space turns off. For example, Observability no longer shows in the side navigation</summary>

For `ro` and `ro_strict` users, ROR now respects the features disabled in a Kibana Space, so apps turned off at the Space level (such as Observability) no longer appear in the side navigation.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Custom CSS and JS on the Kibana pages follow the current license. A license change applies without a Kibana restart</summary>

Custom CSS and JS injected into Kibana pages now reflect the current license, so a license change takes effect immediately without restarting Kibana.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana stops with a clear log message when ROR cannot open one of its ports</summary>

If ROR cannot bind one of its ports, Kibana now shuts down with an explicit log message instead of failing silently or with an unclear error.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) In an index, data stream, repository or snapshot pattern of the ROR settings, <code>?</code> now stands for exactly one character. It no longer matches a wildcard in a request</summary>

In index, data stream, repository and snapshot patterns in the ROR settings, `?` now matches exactly one character, as in standard wildcard semantics. Previously it could also match a wildcard character in the request, which could make rules match more broadly than intended.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) The <a href="https://docs.readonlyrest.com/elasticsearch#blocks_history-in-audit-logs"><code>blocks_history</code></a> field of an audit event lists the blocks in the order in which ROR checked them</summary>

The `blocks_history` field of an audit event now lists the ACL blocks in the order ROR evaluated them, making it easier to trace which rule matched or rejected a request.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ROR no longer logs a false <code>FlowControlHandler</code> warning for each new HTTPS connection. This affected ES 9.4.8 to 9.4.10, and ES 9.5.5 and later</summary>

A spurious `FlowControlHandler` warning was logged on every new HTTPS connection on Elasticsearch 9.4.8–9.4.10 and 9.5.5+. This noise is now gone.

</details>

### (2026-11-12) What's new in **ROR 1.73.1**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch#ldap-connector">LDAP connector</a> with LDAPS and <code>ssl_trust_all_certs: false</code> (the default): ROR did not check the host name in the server certificate. So a server with a trusted certificate for another name could act as the LDAP server. ROR now checks the host name.</summary>

Previously, when an LDAP connector used LDAPS with `ssl_trust_all_certs: false` (the default), ROR validated the server certificate chain but not the host name in it. This allowed a server holding a valid certificate issued for a different name to impersonate the LDAP server. ROR now verifies the host name, closing this man-in-the-middle gap.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) An LDAPS connector with <code>ssl_trust_all_certs: false</code> fails when the server certificate does not contain the configured host name. Fix the hostname or the certificate, or set <code>ssl_hostname_verification: false</code>.</summary>

Because host name verification is now enforced, an LDAPS connector with `ssl_trust_all_certs: false` will fail to connect if the server certificate does not match the configured host name. Align the configured host name with the certificate (or reissue the certificate), or explicitly set `ssl_hostname_verification: false` to opt out — note this weakens protection against impersonation.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) 9.6.0, 9.5.9, 9.5.8, 9.5.7, 9.4.10, 8.19.27, 8.19.26, 8.19.25 support</summary>

ReadonlyREST now supports these Kibana versions, so you can upgrade your Kibana deployment without losing plugin compatibility. This covers the 9.6, 9.5, 9.4 and 8.19 release lines.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.6.0, 9.5.9, 9.5.8, 9.5.7, 9.4.10, 8.19.27, 8.19.26, 8.19.25 support</summary>

ReadonlyREST now supports these Elasticsearch versions, so you can upgrade your cluster without losing plugin compatibility. This covers the 9.6, 9.5, 9.4 and 8.19 release lines.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A request with a session but no usable identity, for example, with a tenancy that is not one of the user's groups, no longer gets 500. A logged-in user gets 403 instead of being logged out, and a page with a stale tenancy loads again without it</summary>

Previously, a request carrying a valid session but no usable identity — e.g. a tenancy that isn't one of the user's groups — failed with a 500 error. Now a logged-in user receives a 403 instead of being logged out, and pages holding a stale tenancy reload successfully without it.

</details>

### (2026-11-09) What's new in **ROR 1.73.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-111181">CVE-2026-111181</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110306">CVE-2026-110306</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110095">CVE-2026-110095</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110180">CVE-2026-110180</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110725">CVE-2026-110725</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-109869">CVE-2026-109869</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-109924">CVE-2026-109924</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-109841">CVE-2026-109841</a>, <a href="https://github.com/advisories/GHSA-cg2g-xh64-v4q7">GHSA-cg2g-xh64-v4q7</a>, <a href="https://github.com/advisories/GHSA-mrv2-3pqr-j5jr">GHSA-mrv2-3pqr-j5jr</a>, <a href="https://github.com/advisories/GHSA-c6gr-qvv4-5v3f">GHSA-c6gr-qvv4-5v3f</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110816">CVE-2026-110816</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-116689">CVE-2026-116689</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-118764">CVE-2026-118764</a></summary>

The Kibana plugin's bundled frontend dependencies have been updated to resolve 14 known vulnerabilities, including several DOMPurify advisories that could allow HTML sanitization bypasses and DOM XSS in specific configurations. We recommend upgrading the ReadonlyREST Kibana plugin to 1.73.0 to pick up the patched dependency versions.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) An anonymous request with a large or compressed body can no longer exhaust the Kibana memory</summary>

Unauthenticated callers could previously send oversized or compressed request bodies that were buffered and decompressed before authentication, allowing a single anonymous request to consume large amounts of Kibana heap. Request bodies are now bounded before they are processed, closing this denial-of-service vector.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) Only a user with admin or unrestricted Kibana access can write to the Kibana app registry, or read all of it</summary>

The Kibana app registry was previously reachable by users with restricted Kibana access. It is now writable only by admins or users with unrestricted Kibana access, and non-privileged users can no longer read the full registry, preventing them from enumerating apps they are not allowed to use.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) A local process can no longer use the Kibana tech user through the ROR Kibana to Elasticsearch proxy</summary>

The ROR Kibana-to-Elasticsearch proxy could be abused by a local process on the Kibana host to act with the privileges of the Kibana technical (service) user. The proxy now refuses such requests, so local access to the Kibana port no longer grants cluster-level privileges.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-102554">CVE-2026-102554</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110257">CVE-2026-110257</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110258">CVE-2026-110258</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110259">CVE-2026-110259</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110260">CVE-2026-110260</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110261">CVE-2026-110261</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110263">CVE-2026-110263</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-110591">CVE-2026-110591</a></summary>

This release also fixes a set of Elasticsearch-side vulnerabilities tracked under the CVEs listed above. See the individual CVE records for details on each issue and its impact.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) The ACL history and the audit now show a rule error as RULE_ERROR (&lt;rule&gt;) and &lt;rule&gt;-&gt;error</summary>

When a rule throws an error instead of simply not matching, the ACL history and audit logs now report it explicitly as `RULE_ERROR (<rule>)` and `<rule>->error`. This makes it much easier to tell a genuine misconfiguration or runtime failure apart from a normal "rule did not match" outcome when troubleshooting access denials.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) An LDAP connector now limits its parallel calls to <code>connection_pool_size</code>, over up to 3 pools per ES node</summary>

The LDAP connector now caps concurrent LDAP calls at `connection_pool_size`, spread over up to three connection pools per Elasticsearch node. This keeps the load on your directory server predictable and bounded under bursts of authentication traffic, instead of growing with the number of concurrent requests.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) With sessions in the index, Kibana no longer stops answering logins and API calls after a failed first start of ReadonlyREST</summary>

If ReadonlyREST failed during its very first start with `store_sessions_in_index` enabled, the session index could be left in a state that made Kibana stop responding to logins and API calls. Startup now recovers cleanly from that condition.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Spurious 'Probe request timeout' warnings no longer appear after a rejected Elasticsearch host probe.</summary>

After an Elasticsearch host probe was rejected, the plugin could keep logging "Probe request timeout" warnings even though nothing was actually wrong. The probe state is now reset properly, so the logs stay clean.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Four timer settings now reject an invalid or sub-millisecond value: readonlyrest_kbn.sessions_cleanup_interval, sessions_refresh_after, license.activationKeyRefreshInterval and memoryDiagnostics.interval. These and the three elasticsearch and reporting timeouts now accept more than 24.8 days.</summary>

The four timer settings `readonlyrest_kbn.sessions_cleanup_interval`, `sessions_refresh_after`, `license.activationKeyRefreshInterval` and `memoryDiagnostics.interval` now fail fast on invalid or sub-millisecond values instead of silently misbehaving. All of these, plus the three Elasticsearch and reporting timeouts, now accept durations longer than 24.8 days, which previously overflowed.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A new tenancy index with a digit after an underscore, for example <code>.kibana_group_1</code>, now gets its own alias instead of a shared one</summary>

Tenancy index names containing a digit after an underscore (e.g. `.kibana_group_1`) were parsed incorrectly, so the new index was given an alias shared with another tenancy. Each tenancy index now gets its own distinct alias, keeping tenancy data properly isolated.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) With <a href="https://docs.readonlyrest.com/kibana#tenancy-index-templating">kibanaIndexTemplate</a>, a page reload no longer re-applies the template, which reverted the user's changes and, with <a href="https://docs.readonlyrest.com/kibana#reset-tenancy-to-template">resetKibanaIndexToTemplate</a>, deleted their saved objects</summary>

With `kibanaIndexTemplate` configured, a simple page reload could re-apply the template to the tenancy index, silently reverting the user's changes and — when `resetKibanaIndexToTemplate` was enabled — deleting their saved objects. The template is now applied only when it should be, so reloads are safe.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Hidden apps no longer open through in-app navigation (nav links, Global Search, back/forward)</summary>

Apps hidden with `hide_apps` were still reachable by navigating inside Kibana — via nav links, Global Search results, or browser back/forward. These navigation paths are now blocked as well, so hidden apps stay hidden regardless of how the user gets there.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana requests to Elasticsearch no longer fail at random with "socket hang up" (500) after an idle time</summary>

After a period of inactivity, Kibana's requests to Elasticsearch could randomly fail with a "socket hang up" error surfaced as a 500. Idle connections are now handled correctly, removing these intermittent failures.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The ROR user menu no longer closes by itself in the first seconds after a page load</summary>

The ReadonlyREST user menu could close on its own shortly after a page load, making it hard to use. It now stays open until the user closes it.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Starting or ending an impersonation no longer logs out every Kibana tab</summary>

Beginning or ending an impersonation session used to invalidate the session in all other open Kibana tabs, effectively logging the user out everywhere. Other tabs now keep their session when impersonation starts or stops.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The ReadonlyREST API no longer accepts credentials in the request body, and no longer parses the body before it checks them</summary>

The ReadonlyREST API now only accepts credentials via the standard authentication headers, not in the request body, and it authenticates before parsing any body content. This removes an unnecessary attack surface and prevents unauthenticated callers from triggering body parsing.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) When Kibana cannot reach Elasticsearch to read an index-based session, the open tabs keep their session</summary>

With `store_sessions_in_index`, a temporary inability to reach Elasticsearch while reading a session could invalidate it and log users out. Open tabs now retain their session through such transient failures.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) On Kibana 9.4.0 and later, <a href="https://docs.readonlyrest.com/kibana#hiding-kibana-apps"><code>hide_apps</code></a> hides the navigation link of a hidden app, and the category of a group with only hidden apps</summary>

On Kibana 9.4.0+, `hide_apps` now also removes the navigation link of a hidden app and hides the category of a nav group whose apps are all hidden, so no empty or dead entries remain in the side navigation.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) On Kibana 8.0 and later, the title of a category that links to a hidden app stays visible, and only opens or closes the category</summary>

On Kibana 8.0+, a category whose title links to a hidden app no longer disappears or navigates to that app. The title stays visible and now only expands or collapses the category.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A <a href="https://docs.readonlyrest.com/kibana#hiding-kibana-management-apps"><code>kibana.hide_apps</code></a> entry that names Saved Objects, Data Views, Index Patterns or Reporting now hides that page and its sub-pages</summary>

Entries in `kibana.hide_apps` that refer to Saved Objects, Data Views, Index Patterns or Reporting were not matched against the actual Kibana app IDs, so those pages stayed visible. They are now mapped correctly and hide the page together with its sub-pages.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://docs.readonlyrest.com/kibana#session-timeout"><code>session_timeout_minutes</code> now ends an idle session while a Kibana tab stays open: only user input keeps it open, not an auto-refreshing dashboard</a></summary>

`session_timeout_minutes` previously never fired while a Kibana tab was open, because background traffic such as an auto-refreshing dashboard kept the session alive. Only genuine user input now extends the session, so idle sessions end as configured.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) With server.basePath, ROR no longer hides an allowed Stack Management page from the menu when Stack Management is hidden</summary>

When `server.basePath` was set and Stack Management was hidden, ROR could also hide an individual Stack Management page the user was allowed to see. The menu now respects the per-page permissions correctly under a base path.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) With sessions in the index and several Kibana nodes, a stale session copy no longer logs out an active user</summary>

With `store_sessions_in_index` and multiple Kibana nodes, a node holding an outdated copy of a session could invalidate it and log out a user who was actively working on another node. Stale copies are no longer treated as authoritative.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) An API request with Basic auth and no ROR cookie no longer gets a random 403 during the session cleanup</summary>

API calls authenticated with Basic auth and no ROR cookie could intermittently receive a 403 if they landed while the session cleanup was running. Such requests are now handled consistently.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) In a non-English Kibana, hidden_apps now also hides a side nav group header when it hides every entry of the group.</summary>

In a non-English Kibana, the side nav group header was left behind after `hidden_apps` removed all of its entries, leaving an empty group in the menu. The header is now hidden too.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A busy Kibana no longer answers some of its first page requests with Internal Server Error</summary>

Under load, some of the first page requests after a Kibana start could return an Internal Server Error. Initialization is now handled so that early requests wait for it instead of failing.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Behind a reverse proxy, a POST to Kibana no longer fails at random with 502. The ROR proxy now holds an idle connection for <a href="https://www.elastic.co/docs/reference/kibana/configuration-reference/general-settings#server-keepalivetimeout"><code>server.keepaliveTimeout</code></a>, like Kibana</summary>

Behind a reverse proxy, POST requests to Kibana could randomly fail with a 502 when the proxy reused a connection the ROR proxy had already closed. The ROR proxy now keeps idle connections open for `server.keepaliveTimeout`, matching Kibana's own behaviour.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Non-ASCII user and group names from external authentication and authorization services</summary>

User and group names containing non-ASCII characters, as returned by external authentication and authorization services (e.g. LDAP), are now handled correctly instead of being mangled or failing to match ACL rules.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Clear error when a settings file is not valid UTF-8</summary>

A settings file that is not valid UTF-8 now produces a clear, actionable error message instead of a confusing failure during startup.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Closed indices on remote clusters (ES 6.7 to 7.8)</summary>

On Elasticsearch 6.7 to 7.8, closed indices on remote clusters are now handled correctly by the `indices` rule instead of causing errors or incorrect access decisions.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Case-insensitive user names and settings on a server with a Turkish locale</summary>

On servers running with a Turkish locale, case-insensitive comparisons of user names and settings could produce wrong results due to locale-specific casing rules. These comparisons are now locale-independent.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Wrong timestamps in the deprecated audit serializers</summary>

The deprecated audit serializers emitted incorrect timestamps. They now produce correct values, so audit records from those serializers can be trusted for correlation and compliance purposes.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Validation of the audit data stream name length</summary>

The audit data stream name is now validated for length, so an over-long name is rejected with a clear error instead of failing later when the data stream is created.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ror-tools: the patch could damage the ES security policy file, and --es-path changed the path case</summary>

`ror-tools` could corrupt the Elasticsearch security policy file while patching, and `--es-path` could alter the case of the supplied path. Both are fixed, so patching is now safe and the path is used exactly as given.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) The <code>fields</code> rule hides field names with regex characters, e.g. <code>price(usd)</code>. <code>*</code> is the only wildcard</summary>

The `fields` rule treated characters such as parentheses as regular-expression syntax, so field names like `price(usd)` were not matched and could not be hidden. Field names are now matched literally, with `*` as the only wildcard.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Slow requests when a pattern has many <code>*</code>, e.g. in the <code>indices</code> rule</summary>

Patterns containing many `*` wildcards (for example in the `indices` rule) could make matching very slow. Matching is now efficient, so such patterns no longer add noticeable latency to requests.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/index-restrictions-do-not-work-in-acl/3001/11">The indices rule follows each remote cluster's skip_unavailable setting (false before ES 8.15, true from 8.15), with a 10s timeout per remote call</a></summary>

The `indices` rule now respects each remote cluster's `skip_unavailable` setting — `false` before Elasticsearch 8.15 and `true` from 8.15 — with a 10-second timeout per remote call. This prevents an unreachable remote cluster from making index resolution fail and causing spurious 403 responses.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) The indices rule reads only * as a wildcard in the cluster part of a remote index name, as ES does</summary>

In the cluster part of a remote index name (e.g. `cluster:index`), the `indices` rule now treats only `*` as a wildcard, matching Elasticsearch's own semantics. Other characters are no longer interpreted as wildcards.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ROR no longer returns 403 in a selected Kibana tenancy when a user definition mixes a groups mapping with separate authentication and authorization rules (regression in 1.69.0)</summary>

A regression introduced in 1.69.0 caused 403 responses inside a selected Kibana tenancy when a user definition combined a groups mapping with separate authentication and authorization rules. This combination now works as before.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) An LDAP request no longer hangs when the server closes a pooled connection as ROR uses it</summary>

If the LDAP server closed a pooled connection at the moment ROR tried to use it, the request could hang indefinitely. Such a connection is now detected and retried, so authentication completes normally.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) A slow or unreachable LDAP server no longer blocks the processing of other requests (regression in 1.57.0)</summary>

A regression in 1.57.0 meant that a slow or unreachable LDAP server could block the processing of unrelated requests. LDAP calls no longer hold up other request processing, so a struggling directory server only affects the authentications that depend on it.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) A response no longer takes a header from a concurrent request. With <code>session_max_idle</code>, that could fail the user's next request with 403</summary>

Under concurrency, a response could pick up a header belonging to another request. With `session_max_idle` enabled this could cause the user's next request to fail with a 403. Response headers are now kept strictly per request.

</details>

### (2026-10-11) What's new in **ROR 1.72.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83610">CVE-2026-83610</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-82562">CVE-2026-82562</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-82417">CVE-2026-82417</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-84375">CVE-2026-84375</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-15603">CVE-2026-15603</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-85024">CVE-2026-85024</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-86472">CVE-2026-86472</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-17495">CVE-2026-17495</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-102276">CVE-2026-102276</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-101907">CVE-2026-101907</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-93748">CVE-2026-93748</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-90711">CVE-2026-90711</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-97058">CVE-2026-97058</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2022-24999">CVE-2022-24999</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-15284">CVE-2025-15284</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-75899">CVE-2026-75899</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-75931">CVE-2026-75931</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-75975">CVE-2026-75975</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-76172">CVE-2026-76172</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-84292">CVE-2026-84292</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-87859">CVE-2026-87859</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83605">CVE-2026-83605</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83607">CVE-2026-83607</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83608">CVE-2026-83608</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83611">CVE-2026-83611</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83613">CVE-2026-83613</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83614">CVE-2026-83614</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83615">CVE-2026-83615</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83616">CVE-2026-83616</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-83619">CVE-2026-83619</a></summary>

This release fixes a batch of security vulnerabilities in the ROR Kibana plugin, including several high-severity issues. We recommend upgrading to 1.72.0 as soon as possible. See the linked CVE records for the details of each issue.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) Kibana no longer sends the browser's <code>X-Forwarded-For</code> header to Elasticsearch, where a fake address could pass an <code>x_forwarded_for</code> rule. The new <a href="https://docs.readonlyrest.com/kibana#trusted-proxies-and-the-x-forwarded-for-header"><code>readonlyrest_kbn.trusted_proxies</code></a> setting gives the proxies that Kibana trusts.</summary>

Previously, a client could spoof its source address by sending a fake `X-Forwarded-For` header, which could satisfy an `x_forwarded_for` rule in Elasticsearch. Kibana now only forwards this header when it comes from a proxy listed in the new `readonlyrest_kbn.trusted_proxies` setting (accepting `none`, `all`, or a list of IPs/CIDRs).

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) A Kibana user can no longer send the internal ROR headers to Elasticsearch.</summary>

Internal headers used by the ROR Kibana plugin to communicate with Elasticsearch are now stripped from user-supplied requests, preventing a Kibana user from forging them to bypass access control.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) The ROR Kibana plugin now hides every secret in its logs, not only the <code>Authorization</code> header.</summary>

Log masking has been extended so that all sensitive values (such as credentials and tokens) are redacted, not just the `Authorization` header. This prevents secrets from leaking into Kibana logs.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-89044">CVE-2026-89044</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59990">CVE-2026-59990</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-61814">CVE-2026-61814</a></summary>

This release fixes three security vulnerabilities in the ROR Elasticsearch plugin. We recommend upgrading to 1.72.0 as soon as possible. See the linked CVE records for the details of each issue.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) SQL API: a user with an <code>indices</code> rule could read data outside the allowed indices, for example on a remote cluster. ROR now limits each SQL query to the allowed indices, and forbids the query when it cannot.</summary>

A user restricted by an `indices` rule could previously use the SQL API to read data from indices outside their allowed set, including on remote clusters. ROR now rewrites each SQL query to target only the allowed indices, and rejects the query outright when it cannot enforce that restriction.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) SQL API: a user with an <code>indices</code> rule could list the names and the columns of forbidden indices with <code>SHOW TABLES</code> or <code>SHOW COLUMNS</code>.</summary>

The SQL API's `SHOW TABLES` and `SHOW COLUMNS` commands could reveal the names and column structure of indices a user was not allowed to access. These commands now respect the `indices` rule and no longer expose forbidden metadata.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) When ROR could not read an ES|QL query, it sent the query to Elasticsearch unchanged. ROR now forbids such a query when the ACL limits the indices of the user.</summary>

If ROR failed to parse an ES|QL query, it previously forwarded it to Elasticsearch as-is, which could bypass index restrictions. ROR now rejects any unparseable ES|QL query when the user's ACL limits the indices they can access.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) Fixed an authorization bypass in ES|QL PROMQL queries on Elasticsearch 9.4 and newer: a query with no <code>index</code> parameter read every <code>metrics-*</code> index. ROR now writes the allowed indices into such a query.</summary>

On Elasticsearch 9.4 and newer, an ES|QL PROMQL query without an `index` parameter defaulted to reading all `metrics-*` indices, bypassing the user's index restrictions. ROR now injects the user's allowed indices into such queries.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) The <code>hosts</code>, <code>hosts_local</code> and <code>x_forwarded_for</code> rules no longer match other IPv6 addresses in the same /32 network. The logs and the audit events now show one IPv6 address as /128, not /32.</summary>

These rules previously treated an IPv6 address as a /32 network, so they could match unrelated addresses in the same range. They now match a single IPv6 address (/128), and logs and audit events display the address accordingly.

</details>
<details>
<summary><strong>⚠️Warning</strong> (KBN) Behind a load balancer or a reverse proxy, Elasticsearch now gets the address of the proxy, not of the user. <code>x_forwarded_for</code> rules for user networks then stop allowing requests, so <a href="https://docs.readonlyrest.com/kibana#trusted-proxies-and-the-x-forwarded-for-header">add the proxy addresses to <code>readonlyrest_kbn.trusted_proxies</code></a>.</summary>

As a consequence of the `X-Forwarded-For` security fix, Elasticsearch now sees the proxy's address instead of the end user's when Kibana sits behind a load balancer or reverse proxy. If you rely on `x_forwarded_for` rules for user networks, add your proxy addresses to `readonlyrest_kbn.trusted_proxies` to keep them working.

</details>
<details>
<summary><strong>⚠️Warning</strong> (KBN) ROR ignores the <code>xpack.reporting.kibanaServer</code> setting.</summary>

The `xpack.reporting.kibanaServer` setting is not honored by ROR. If you use it to configure reporting, review your setup to ensure reporting still works as expected.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) For a user with an <code>indices</code> rule, <code>SYS COLUMNS</code> and the JDBC/ODBC metadata queries now return 403. A BI tool that connects over JDBC/ODBC can then fail to show the index schema.</summary>

As part of the SQL API security fixes, `SYS COLUMNS` and JDBC/ODBC metadata queries now return 403 for users limited by an `indices` rule. BI tools connecting over JDBC/ODBC may therefore be unable to display the index schema.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) 9.5.6 9.4.9, 8.19.24 support</summary>

The ReadonlyREST Kibana plugin now ships builds for Kibana 9.5.6, 9.4.9 and 8.19.24, so you can keep your Kibana UI secured with ROR after upgrading to these patch releases. Use the build matching your exact Kibana version.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.5.6 9.4.9, 8.19.24 support</summary>

The ReadonlyREST Elasticsearch plugin now ships builds for Elasticsearch 9.5.6, 9.4.9 and 8.19.24, allowing you to upgrade your clusters to these patch releases without losing fine-grained access control. Use the build matching your exact Elasticsearch version.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#custom-audit-cluster">A remote audit cluster now supports the <code>failover</code> mode and an optional connectivity check at startup</a></summary>

A custom audit cluster can now use `failover` mode, which uses the first available node and skips failed nodes with exponential backoff (1s up to 30 min). An optional `connectivity_check` (`disabled`, `required`, or `best_effort`) verifies node reachability at startup and on settings reload.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#sending-audit-events-through-an-ingest-pipeline">An audit output of the <code>index</code> or <code>data_stream</code> type can now send its events through an Elasticsearch ingest pipeline</a></summary>

Audit outputs of type `index` and `data_stream` can now route their events through an Elasticsearch ingest pipeline, letting you enrich, transform, or filter audit events before they are stored.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Kibana sends <code>X-Forwarded-For</code> and the headers from <code>elasticsearch.requestHeadersWhitelist</code> to Elasticsearch as normal HTTP headers. A proxy between Kibana and Elasticsearch can use them.</summary>

Kibana now forwards `X-Forwarded-For` and the headers listed in `elasticsearch.requestHeadersWhitelist` to Elasticsearch as regular HTTP headers, so a proxy sitting between Kibana and Elasticsearch can act on them.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) An API request with no session and no credentials now gets 401 (not authenticated) instead of 403 (forbidden). Kibana then logs out, and the user returns to the same page after the next login.</summary>

Unauthenticated API requests now correctly return 401 instead of 403, so Kibana triggers a logout and, after the next login, returns the user to the page they were on.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A short Elasticsearch outage no longer logs out every Kibana tab. Kibana keeps the session when Elasticsearch does not answer, answers 429 or 5xx, or when ROR in Elasticsearch has not started yet.</summary>

Kibana now preserves the session during transient Elasticsearch problems — no response, 429, 5xx, or ROR not yet started — instead of logging out all open tabs.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana tabs no longer stop checking the session after an Elasticsearch error, so they detect when the session ends. This happened during impersonation, and with <code>readonlyrest_kbn.store_sessions_in_index</code> turned on.</summary>

An Elasticsearch error could cause Kibana tabs to stop polling the session, so they missed the end of the session. This affected impersonation and setups with `readonlyrest_kbn.store_sessions_in_index` enabled, and is now fixed.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) An API call after the session expires or times out now gets 401, not a redirect to the logout page. On Kibana 9.x the tab goes to the login page at that call, not at the next one.</summary>

API calls made after a session expires or times out now return 401 instead of redirecting to the logout page. On Kibana 9.x, the tab now redirects to the login page on that call rather than the following one.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) When the browser tab that checks the session closes, crashes or hangs, the other Kibana tabs keep checking it. A second logout or reload now reaches every tab.</summary>

If the tab responsible for session checking closed, crashed, or hung, the other tabs stopped checking the session. Session checking now continues, so a second logout or reload is propagated to every tab.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The session cleanup task deletes the expired sessions from the session index again. Two new <code>kibana.yml</code> settings set its pace: <code>readonlyrest_kbn.sessions_cleanup_batch_size</code> and <code>readonlyrest_kbn.sessions_cleanup_run_interval</code>.</summary>

The session cleanup task now removes expired sessions from the session index again. Its pace is configurable via the new `readonlyrest_kbn.sessions_cleanup_batch_size` and `readonlyrest_kbn.sessions_cleanup_run_interval` settings in `kibana.yml`.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A change of the session cleanup interval in <code>kibana.yml</code> now applies after a Kibana restart.</summary>

Changing the session cleanup interval in `kibana.yml` now takes effect after a Kibana restart; previously the new value was not applied.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) With more than one Kibana instance, a stopping instance no longer removes the session cleanup task for the others.</summary>

In a multi-instance Kibana deployment, an instance shutting down no longer deletes the session cleanup task used by the remaining instances.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) ROR now clears the Kibana session when the logout at the identity provider fails.</summary>

If the logout at the identity provider (SAML/OIDC) fails, ROR now still clears the local Kibana session, so the user is not left in a half-logged-out state.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) With more than one Kibana instance, a session that starts with a JWT now works on every instance.</summary>

Sessions initiated with a JWT are now recognized across all Kibana instances in a multi-instance deployment, instead of only on the instance that created them.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana no longer shows a blank page after a SAML or OIDC login. The browser asks for <code>/favicon.ico</code>, Kibana sent that request to <code>/logout</code>, and the logout ended the new session.</summary>

After a SAML or OIDC login, the browser's request for `/favicon.ico` was incorrectly routed to `/logout`, which terminated the freshly created session and left a blank page. This routing issue is now fixed.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The ROR security settings editor no longer shows a blank page when <code>kibana.yml</code> sets <code>server.basePath</code>.</summary>

The ROR security settings editor now loads correctly when Kibana is configured with a `server.basePath`; previously it rendered a blank page.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana now shows the error correctly when a request ends with the 403 status.</summary>

Kibana now displays the proper error message when a request returns a 403 status, instead of showing an incorrect or missing error.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The Rules and Connectors pages show the ROR alerting and reporting link again when you open them from another page in Kibana.</summary>

The ROR alerting and reporting link is now shown on the Rules and Connectors pages when they are reached via in-app navigation, not only on a direct load.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana no longer logs a warning that it ignores <code>kibana.index</code> when multi-tenancy is off and the user has the default Kibana index.</summary>

A spurious warning about ignoring `kibana.index` is no longer logged when multi-tenancy is disabled and the user uses the default Kibana index.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) For Kibana requests, including Dev Tools, the <code>hosts</code> and <code>x_forwarded_for</code> rules check the address of the user, not the address of Kibana.</summary>

For requests originating from Kibana (including Dev Tools), the `hosts` and `x_forwarded_for` rules now evaluate the end user's address rather than Kibana's own address.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana no longer stops at boot when one Elasticsearch call fails with a short network error, such as a socket hang up.</summary>

A transient network error (e.g. a socket hang up) during a single Elasticsearch call no longer prevents Kibana from starting up.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) ROR requests to Elasticsearch now stop after <code>elasticsearch.requestTimeout</code>. An Elasticsearch node that does not answer can no longer block a Kibana request forever.</summary>

ROR's requests to Elasticsearch now honor the `elasticsearch.requestTimeout` setting, so an unresponsive Elasticsearch node can no longer hang a Kibana request indefinitely.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A tenant now gets every object from the template index at login, when <code>readonlyrest_kbn.resetKibanaIndexToTemplate</code> is on. Before, some objects could be missing.</summary>

When `readonlyrest_kbn.resetKibanaIndexToTemplate` is enabled, a tenant now receives all objects from the template index at login; previously some objects could be omitted.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana in the ROR Docker image now stops gracefully on <code>docker stop</code> and <code>docker restart</code>.</summary>

Kibana in the ROR Docker image now shuts down gracefully when receiving `docker stop` or `docker restart`, instead of being killed abruptly.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ROR works again on Elasticsearch 7.4.x and 7.5.x. In 1.71.0, Elasticsearch stopped a few seconds after start on these versions (on 7.4.2 also in 1.66.0 to 1.69.0).</summary>

ROR is compatible again with Elasticsearch 7.4.x and 7.5.x, where version 1.71.0 caused Elasticsearch to stop a few seconds after startup. On 7.4.2 this also affected versions 1.66.0 through 1.69.0.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) On Elasticsearch 7.11.2 to 7.12.1, a search with a <code>match_phrase</code> query no longer fails when the <code>fields</code> rule applies to it.</summary>

On Elasticsearch 7.11.2 to 7.12.1, searches using a `match_phrase` query no longer fail when the `fields` rule applies to them.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Requests with a large body no longer hang when you turn on ROR SSL on Elasticsearch 9.1 and newer.</summary>

With ROR SSL enabled on Elasticsearch 9.1 and newer, requests carrying a large body no longer hang.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) SQL API: a query with no table, such as <code>SELECT 1 + 1</code>, now works. Before, it failed.</summary>

SQL queries that do not reference a table, such as `SELECT 1 + 1`, now execute correctly through the SQL API; previously they failed.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) SQL API: a query on an alias that points to several indices now works. Before, it failed or returned wrong values.</summary>

SQL queries against an alias that resolves to multiple indices now work correctly; previously they failed or returned incorrect values.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) SQL API: a query with a text value that holds an index name, or the word <code>FROM</code>, now works.</summary>

SQL queries containing a text value that happens to include an index name or the word `FROM` are now parsed correctly instead of being misinterpreted.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ROR now reads a header in the same way whatever the letter case of its name. Before, a rule could read the wrong value.</summary>

Header names are now matched case-insensitively, so a rule reads the correct value regardless of the letter case used in the request. Previously, a mismatched case could cause a rule to read the wrong value.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ROR reads no value from a header that the request sends with two different values. A rule that needs the header, such as <code>auth_key</code>, <code>jwt_auth</code> or <code>proxy_auth</code>, then does not match.</summary>

When a request sends the same header with two different values, ROR now treats it as having no value, so rules that depend on that header (e.g. `auth_key`, `jwt_auth`, `proxy_auth`) do not match. This prevents ambiguous headers from being used to bypass authentication.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) For <code>jwt_auth</code>, <code>ror_kbn_auth</code>, <code>token_authentication</code> and <code>proxy_auth</code>, the log says that the header holds more than one value. The <code>headers_and</code> and <code>headers_or</code> rules check each value of a repeated header.</summary>

For `jwt_auth`, `ror_kbn_auth`, `token_authentication`, and `proxy_auth`, the log now reports when a header carries more than one value. The `headers_and` and `headers_or` rules now evaluate every value of a repeated header.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) The <code>hosts</code> and <code>x_forwarded_for</code> rules check the first address of <code>X-Forwarded-For</code>, also when the request sends this header more than once.</summary>

The `hosts` and `x_forwarded_for` rules now consistently evaluate the first address in `X-Forwarded-For`, even when the request includes the header multiple times.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) The <code>@{header:&lt;header_name&gt;}</code> and <code>@explode{header:&lt;header_name&gt;}</code> variables now read all values of a header that the request sends more than once, joined by a comma.</summary>

The `@{header:<header_name>}` and `@explode{header:<header_name>}` variables now return all values of a repeated header, joined by a comma, instead of only one of them.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <code>prompt_for_basic_auth</code> now applies only to requests that do not come from the ROR Kibana plugin. You can use the setting and the plugin together, and every other client still gets the credentials prompt.</summary>

`prompt_for_basic_auth` is now skipped for requests originating from the ROR Kibana plugin, so the setting and the plugin can be used together. All other clients still receive the credentials prompt.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Elasticsearch now starts when you patch it with a restrictive umask, for example <code>sudo</code> with <code>umask 077</code>. Before, it did not start, and the error said that the installation is corrupted.</summary>

Patching Elasticsearch under a restrictive umask (e.g. `sudo` with `umask 077`) no longer prevents it from starting. Previously it failed with a misleading "installation is corrupted" error.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) When ROR cannot read its patch files, the error now tells you to check their permissions.</summary>

If ROR cannot read its patch files, the error message now advises checking their permissions, making the cause easier to diagnose.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) On Windows, <code>ror-tools</code> keeps the hidden and system flags of the files that it patches, backs up or restores.</summary>

On Windows, `ror-tools` now preserves the hidden and system attributes of files it patches, backs up, or restores.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) When patching fails, <code>ror-tools</code> now restores the original Elasticsearch files. Before, it removed the backup and left some files patched, and only a new Elasticsearch installation could fix that.</summary>

If patching fails, `ror-tools` now rolls back to the original Elasticsearch files. Previously it deleted the backup and left files partially patched, which could only be recovered by reinstalling Elasticsearch.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <code>ror-tools</code> now finds a corrupted patch also from the files that it patched before. Before, it reported such an Elasticsearch as not patched, and patched it again.</summary>

`ror-tools` now detects a corrupted patch by inspecting the files it previously patched. Previously it reported such an installation as unpatched and patched it again, potentially worsening the corruption.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) When <code>ror-tools</code> cannot read a file or a folder that it checks, it now tells you which one. Before, it showed an unexpected error with a stack trace.</summary>

When `ror-tools` cannot read a file or folder it needs to check, it now names the offending path instead of failing with an unexpected error and a stack trace.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Elasticsearch shows a clear error when the JVM is older than ROR needs.</summary>

If the installed JVM is older than ROR requires, Elasticsearch now reports a clear error instead of failing with an unclear message.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Elasticsearch in the ROR Docker image now stops gracefully on <code>docker stop</code> and <code>docker restart</code>.</summary>

Elasticsearch in the ROR Docker image now shuts down gracefully when receiving `docker stop` or `docker restart`, instead of being killed abruptly.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) The Elasticsearch 7.10.x Docker images now start.</summary>

The ROR Docker images for Elasticsearch 7.10.x now start correctly; previously they failed to boot.

</details>

### (2026-08-28) What's new in **ROR 1.71.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-12590">CVE-2026-12590</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-16221">CVE-2026-16221</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-13149">CVE-2026-13149</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59869">CVE-2026-59869</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59879">CVE-2026-59879</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59880">CVE-2026-59880</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-14257">CVE-2026-14257</a>, <a href="https://github.com/advisories/GHSA-r292-9mhp-454m">GHSA-r292-9mhp-454m</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-18446">CVE-2026-18446</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-69152">CVE-2026-69152</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-16728">CVE-2026-16728</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-13697">CVE-2026-13697</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-15157">CVE-2026-15157</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-14643">CVE-2026-14643</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-16729">CVE-2026-16729</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-67314">CVE-2026-67314</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-5078">CVE-2026-5078</a>, <a href="https://github.com/advisories/GHSA-cmwh-pvxp-8882">GHSA-cmwh-pvxp-8882</a></summary>

This release addresses multiple security vulnerabilities in Kibana and the dependencies bundled with it. Among them are a remotely triggerable denial-of-service in the `node-tar` package (GHSA-r292-9mhp-454m) and a stored XSS in the DOMPurify HTML sanitizer (GHSA-cmwh-pvxp-8882). We recommend upgrading to the latest ReadonlyREST for Kibana to get the patched dependencies.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59903">CVE-2026-59903</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-54512">CVE-2026-54512</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-54513">CVE-2026-54513</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-54514">CVE-2026-54514</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-54515">CVE-2026-54515</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-56819">CVE-2026-56819</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59901">CVE-2026-59901</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-8763">CVE-2026-8763</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-13506">CVE-2026-13506</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-14682">CVE-2026-14682</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-58059">CVE-2026-58059</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-58060">CVE-2026-58060</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-13586">CVE-2026-13586</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-58063">CVE-2026-58063</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-12802">CVE-2026-12802</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-59639">CVE-2026-59639</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-64607">CVE-2026-64607</a></summary>

This release addresses multiple security vulnerabilities in Elasticsearch and its bundled dependencies. We recommend upgrading to the latest ReadonlyREST for Elasticsearch to get the patched components.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) ROR now applies the ACL to the indices in an ESQL <code>LOOKUP JOIN</code>. Before, a user could read an index that the ACL does not permit.</summary>

ROR now enforces the ACL on the indices referenced in an ESQL `LOOKUP JOIN`. Previously, a user could read data from an index that the ACL did not permit them to access through this query path.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) The <code>_terms_enum</code> API now applies the <code>fields</code> rule. ROR rejects a <code>_terms_enum</code> request from a block that has a <code>filter</code> rule, because it cannot apply document-level security to this API.</summary>

The `_terms_enum` API now honors the `fields` rule. Because document-level security cannot be applied to this API, ROR rejects a `_terms_enum` request coming from a block that defines a `filter` rule.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) 9.5.5, 9.5.4, 9.5.3, 9.5.2, 9.4.8, 9.4.7, 9.4.6, 8.19.23, 8.19.22, 8.19.21 support</summary>

Official support for the ReadonlyREST Kibana plugin now covers Kibana 9.5.5, 9.5.4, 9.5.3, 9.5.2, 9.4.8, 9.4.7, 9.4.6, 8.19.23, 8.19.22, and 8.19.21. You can upgrade Kibana to any of these versions while keeping the same access control and authentication features.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.5.5, 9.5.4, 9.5.3, 9.5.2, 9.4.8, 9.4.7, 9.4.6, 8.19.23, 8.19.22, 8.19.21 support</summary>

Official support for the ReadonlyREST Elasticsearch plugin now covers Elasticsearch 9.5.5, 9.5.4, 9.5.3, 9.5.2, 9.4.8, 9.4.7, 9.4.6, 8.19.23, 8.19.22, and 8.19.21. You can upgrade your clusters to any of these versions while keeping the same fine-grained index, document, and field-level access control.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#block-level-audit-control">Give each audit output a name. A block can then send its events only to the outputs that you select, with <code>enabled_audit_outputs</code> or <code>disabled_audit_outputs</code></a></summary>

Audit outputs can now be given names, letting a block send its events only to the outputs you choose via the `enabled_audit_outputs` or `disabled_audit_outputs` options. This gives you fine-grained control over which blocks write to which audit destinations.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#the-default-acl-log">The built-in ACL log is now an audit output with the name <code>default_acl_log</code>. The new <code>audit.default_acl_log_enabled</code> setting turns it on and off</a></summary>

The built-in ACL log is now exposed as an audit output named `default_acl_log`, and can be toggled with the new `audit.default_acl_log_enabled` setting. This makes the ACL log manageable through the same audit configuration as other outputs.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#built-in-rolling-file-appender">A <code>log</code> audit output can now write to its own file and rotate it. Use the <code>file_appender</code> settings. You do not have to change <code>log4j2.properties</code></a></summary>

A `log` audit output can now write to its own dedicated file with rotation, configured through the `file_appender` settings. This removes the need to edit `log4j2.properties` to redirect audit events to a separate file.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#acl-serializer">A <code>log</code> audit output can now use the <code>acl</code> serializer. It writes the events in the format of the built-in ACL log</a></summary>

A `log` audit output can now use the `acl` serializer, which writes events in the same format as the built-in ACL log. This lets you keep the familiar ACL log format while routing it through your own audit output.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) In a block, <code>audit: {enabled: false}</code> now also stops the default ACL log. Before, it stopped only the audit outputs. To keep the ACL log for that block, write <code>audit: {enabled_audit_outputs: [default_acl_log]}</code>.</summary>

Behavior change: setting `audit: {enabled: false}` in a block now also disables the default ACL log, not just the audit outputs. If you want to keep the ACL log for that block, use `audit: {enabled_audit_outputs: [default_acl_log]}` instead.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) <a href="https://docs.readonlyrest.com/elasticsearch#kibana-related-rules">ROR now writes a warning to the log when a value in the <code>hidden_apps</code> rule matches no Kibana application</a></summary>

ROR now logs a warning when a value in the `hidden_apps` rule does not match any Kibana application. This helps you catch typos or stale application IDs in your configuration.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#backward-compatibility">In a block, <code>log_allowed_events</code> replaces <code>verbosity</code>. In a serializer, <code>allowed_events_serialization_mode</code> replaces <code>verbosity_level_serialization_mode</code>. The old keys still work</a></summary>

The `verbosity` key in a block is renamed to `log_allowed_events`, and `verbosity_level_serialization_mode` in a serializer is renamed to `allowed_events_serialization_mode`. The old keys still work, so existing configurations remain valid.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) ROR evaluates the ACL faster. The gain is largest for configurations with many blocks, static rule values, header rules, and JWT authentication.</summary>

ACL evaluation is now faster, with the largest gains for configurations that use many blocks, static rule values, header rules, and JWT authentication. This reduces request latency on access-controlled clusters.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) The Docker images of Elasticsearch with ReadonlyREST are smaller.</summary>

The Docker images of Elasticsearch with ReadonlyREST are smaller.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) A Docker image pull is faster when you use more than one Elasticsearch version.</summary>

A Docker image pull is faster when you use more than one Elasticsearch version.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) The plugin ZIP is smaller, so a download and an installation take less time.</summary>

The plugin ZIP is smaller, so a download and an installation take less time.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana now shows the ROR main settings when the test settings are active, and after you deactivate them.</summary>

Kibana now correctly shows the ROR main settings while the test settings are active, and after you deactivate them. Previously the main settings could be hidden in these situations.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) TSVB visualizations now show for a user with <code>kibana_access: ro</code> on Elasticsearch and Kibana 9.x.</summary>

TSVB visualizations now render correctly for a user with `kibana_access: ro` on Elasticsearch and Kibana 9.x. Previously such users could not see these visualizations.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A user who has a default Kibana index can now log in when <code>xpack.spaces.enabled</code> is set in <code>kibana.yml</code>.</summary>

A user who has a default Kibana index can now log in when `xpack.spaces.enabled` is set in `kibana.yml`. Previously the login could fail in this configuration.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) You can now log out from Kibana with an SSO provider when you use high availability without sticky sessions.</summary>

You can now log out from Kibana with an SSO provider when using high availability without sticky sessions. Previously logout could fail in this setup.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The OIDC login session now works when you use high availability without sticky sessions.</summary>

The OIDC login session now works correctly when you use high availability without sticky sessions. Previously the session could be lost across nodes.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) An SSO logout now writes an audit event. A usual logout already did.</summary>

An SSO logout now writes an audit event, matching the behavior of a usual logout. Previously SSO logouts were not audited.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/redirect-to-default-space-selector-after-login-via-external-link/3004">Kibana now opens the correct page when <code>nextUrl</code> contains a space. Before, it opened the home page</a></summary>

Kibana now opens the correct page when `nextUrl` contains a space. Previously it opened the home page instead of the intended destination.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana no longer shows a page-not-found error when you log in as a user with different groups and <code>rememberGroupAfterLogout</code> is on.</summary>

Kibana no longer shows a page-not-found error when you log in as a user with different groups and `rememberGroupAfterLogout` is on. Previously the login could land on an error page.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) ROR now enforces the <code>server.ssl.supportedProtocols</code> setting.</summary>

ROR now enforces the `server.ssl.supportedProtocols` setting from `kibana.yml`. Previously this setting was not applied to the ROR connection.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The static assets of the ROR Kibana plugin now carry the security headers from <code>server.securityResponseHeaders</code> in <code>kibana.yml</code>.</summary>

The static assets of the ROR Kibana plugin now carry the security headers defined in `server.securityResponseHeaders` in `kibana.yml`. Previously these headers were missing from the plugin's static assets.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) ROR now filters out the Kibana security API calls that it does not support. They caused errors in the browser console, in the network tab, and in the Kibana log.</summary>

ROR now filters out the Kibana security API calls it does not support. Previously these calls caused errors in the browser console, the network tab, and the Kibana log.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana no longer shows the delete report button to a user with the <code>ro</code> access type.</summary>

Kibana no longer shows the delete report button to a user with the `ro` access type. Previously read-only users could see a delete action they were not allowed to perform.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana no longer shows the <code>security</code> option in <code>solution view</code> when you create a space.</summary>

Kibana no longer shows the `security` option in `solution view` when you create a space. Previously the option appeared even when it was not applicable.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) A high watermark message from Elasticsearch no longer stops Kibana.</summary>

A high watermark message from Elasticsearch no longer stops Kibana. Previously such a message could halt the Kibana process.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/after-upgrade-some-curl-commands-does-not-work/3007">Direct Kibana and ReadonlyREST API requests now work when <code>xpack.reporting.queue.timeout</code> holds a Kibana duration, for example <code>2m</code>.</a></summary>

Direct Kibana and ReadonlyREST API requests now work when `xpack.reporting.queue.timeout` holds a Kibana duration such as `2m`. Previously such requests could fail after the setting was parsed.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) ROR now rejects a damaged or forged session as invalid. Before, the session caused an unhandled error.</summary>

ROR now rejects a damaged or forged session as invalid. Previously such a session caused an unhandled error.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The Kibana navigation customization no longer causes errors in the browser console and in the Kibana log. ROR cannot supply the user profile that this Kibana function needs, so ROR stops the call.</summary>

The Kibana navigation customization no longer causes errors in the browser console and the Kibana log. ROR cannot supply the user profile this Kibana function needs, so it now stops the call instead of failing.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ROR no longer denies a user at random when it calls an external authentication service or a groups provider service on a busy node.</summary>

ROR no longer denies a user at random when it calls an external authentication service or a groups provider service on a busy node. Previously load could cause intermittent denials.

</details>

### (2026-07-12) What's new in **ROR 1.70.3**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-54399">CVE-2026-54399</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-54428">CVE-2026-54428</a></summary>

This release addresses two denial-of-service vulnerabilities in Apache HttpComponents Core, which ROR's Elasticsearch plugin depends on. CVE-2026-54399 allows a remote attacker to exhaust memory via HTTP/1.1 messages with an excessive number of headers or excessive header length, while CVE-2026-54428 exploits the HTTP/2 HPACK decoder's missing resource limits to cause memory exhaustion. Both are classified as uncontrolled resource consumption (CWE-400) and are fixed by upgrading the bundled HttpComponents Core dependency.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) 9.5.2, 9.5.1, 9.5.0, 9.4.5, 9.4.4, 9.3.8, 8.19.20, 8.19.19 support</summary>

Added support for the latest Kibana versions: 9.5.2, 9.5.1, 9.5.0, 9.4.5, 9.4.4, 9.3.8, 8.19.20, and 8.19.19.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.5.2, 9.5.1, 9.5.0, 9.4.5, 9.4.4, 9.3.8, 8.19.20, 8.19.19 support</summary>

Added support for the latest Elasticsearch versions: 9.5.2, 9.5.1, 9.5.0, 9.4.5, 9.4.4, 9.3.8, 8.19.20, and 8.19.19.

</details>
<details>
<summary><strong>🚀New</strong> (ECK) 3.5.0 support</summary>

Added support for Elastic Cloud on Kubernetes (ECK) operator version 3.5.0.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed CSV report generation failing for users with <code>kibana.access</code>: <code>ro</code> or <code>ro_strict</code></summary>

Fixed an issue where CSV report generation failed for users whose Kibana access role was set to `ro` or `ro_strict`. These users can now generate CSV reports without errors.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed the Kibana usage counter, which is now stored per tenancy index instead of being shared across tenancies</summary>

Fixed the Kibana usage counter so it is now stored per tenancy index rather than being shared across tenancies. This ensures usage statistics are correctly attributed to each tenancy.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed a node rejecting all requests until restarted when ROR settings could not be read at startup. ROR now keeps retrying until they are available</summary>

Fixed a startup issue where a node would reject all requests until restarted if ROR settings could not be read at startup. ROR now keeps retrying to read the settings until they become available, avoiding the need for a manual restart.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) ROR no longer falls back to the local <code>readonlyrest.yml</code> when the in-index settings exist but cannot be read, which could start a node with different rules than the rest of the cluster</summary>

Fixed a fallback behavior where ROR would use the local `readonlyrest.yml` when in-index settings existed but could not be read. This could start a node with different rules than the rest of the cluster; ROR now no longer falls back in this scenario, ensuring consistent security rules across the cluster.

</details>

### (2026-06-21) What's new in **ROR 1.70.2**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-12143">CVE-2026-12143</a>, <a href="https://security.snyk.io/vuln/SNYK-JS-DOMPURIFY-17344526">CVE-2026-49458</a>, <a href="https://github.com/advisories/GHSA-76mc-f452-cxcm">GHSA-76mc-f452-cxcm</a>, <a href="https://github.com/advisories/GHSA-gvmj-g25r-r7wr">GHSA-gvmj-g25r-r7wr</a></summary>

🚨Security Fix (KBN) — This release addresses multiple security vulnerabilities in Kibana's bundled dependencies. CVE-2026-12143 is a CRLF injection in the `form-data` library (up to v4.0.5) that could allow header injection via crafted field names. GHSA-76mc-f452-cxcm and GHSA-gvmj-g25r-r7wr are DOMPurify vulnerabilities (up to v3.4.7) that could lead to XSS via hook-based mutation of allowed tags/attributes and template expression bypass inside `<template>` elements respectively. All dependencies have been updated to patched versions.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) 9.4.3, 9.3.7, 9.3.6, 8.19.18, 8.19.17 support</summary>

🚀New (KBN) — Added support for Kibana versions 9.4.3, 9.3.7, 9.3.6, 8.19.18, and 8.19.17. Users running these Kibana versions can now install and use the ReadonlyREST plugin.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.4.3, 9.3.7, 9.3.6, 8.19.18, 8.19.17 support</summary>

🚀New (ES) — Added support for Elasticsearch versions 9.4.3, 9.3.7, 9.3.6, 8.19.18, and 8.19.17. Users running these Elasticsearch versions can now install and use the ReadonlyREST plugin.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/ror-ent-1-70-1-9-4-2-lens-visualization-from-library-in-ro-mode-broken/2995">Visualizations not rendering for <code>kibana.access</code>: <code>ro</code>/<code>ro_strict</code> users on KBN 9.x</a></summary>

🐞Fix (KBN) — Resolved an issue where Lens visualizations from the library would fail to render for users with `kibana.access: ro` or `ro_strict` permissions on Kibana 9.x. This fix restores proper read-only visualization rendering for restricted users.

</details>

### (2026-06-12) What's new in **ROR 1.70.1**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42587">CVE-2026-42587</a></summary>

This release addresses a Netty vulnerability (CVE-2026-42587) where the HttpContentDecompressor's maxAllocation limit was silently ignored for Brotli, Zstd, and Snappy compression encodings, allowing an attacker to trigger unbounded memory allocation and denial of service via a crafted compressed payload. The fix updates the bundled Netty dependency to a patched version that properly enforces the decompression buffer limit for all supported content encodings.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/1-69-1-es9-4-2-unable-to-create-new-tenancy/2989">Fixed tenancy creation after in-place Kibana 8.x→9.x upgrade; stale tenancy indices are repaired automatically (reindex + atomic alias swap)</a></summary>

When upgrading Kibana in-place from 8.x to 9.x, existing tenancy indices could become stale and block the creation of new tenants. This fix automatically detects and repairs such stale indices by performing a reindex operation followed by an atomic alias swap, ensuring a seamless upgrade path without manual intervention.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed Grok Debugger and Painless Lab in DevTools forbidden error for <code>admin</code>, <code>RW</code>, and <code>RO</code>, <code>RO-strict</code> <code>kibana.access</code> levels</summary>

Users with admin, RW, RO, or RO-strict kibana.access levels were incorrectly receiving forbidden errors when trying to use the Grok Debugger and Painless Lab tools in DevTools. This fix ensures these built-in Kibana debugging tools are properly authorized for all standard access levels.

</details>

### (2026-06-03) What's new in **ROR 1.70.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) Fixed <code>kibana.allowed_api_paths</code> to only check Kibana and ReadonlyREST API calls, and to only be usable when <code>api_only</code> user access is configured</summary>

Fixed `kibana.allowed_api_paths` to only check Kibana and ReadonlyREST API calls, and to only be usable when `api_only` user access is configured. Previously, this setting could be misapplied to non-API requests, potentially allowing unintended access. The fix ensures it is scoped strictly to API-only user configurations.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-62718">CVE-2025-62718</a>, <a href="https://nvd.nist.gov/vuln/detail/cve-2026-41673">CVE-2026-41673</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-41907">CVE-2026-41907</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42264">CVE-2026-42264</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-6321">CVE-2026-6321</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-6322">CVE-2026-6322</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-8159">CVE-2026-8159</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-45149">CVE-2026-45149</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-8723">CVE-2026-8723</a>, <a href="https://security.snyk.io/vuln/SNYK-CHAINGUARDLATEST-WAZUHDASHBOARDFIPS-16807878">CVE-2026-46625</a></summary>

Updated Kibana plugin dependencies to patch 10 CVEs across libraries including Axios (proxy bypass, prototype pollution), xmldom (stack overflow DoS), uuid (buffer overflow), fast-uri (path normalization bypass), multiparty (regex DoS), brace-expansion (memory exhaustion), and qs (TypeError on null values). These fixes address vulnerabilities ranging from denial-of-service to credential leakage and request smuggling.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42582">CVE-2026-42582</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42583">CVE-2026-42583</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42587">CVE-2026-42587</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42584">CVE-2026-42584</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42580">CVE-2026-42580</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42585">CVE-2026-42585</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-42581">CVE-2026-42581</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-41417">CVE-2026-41417</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-34479">CVE-2026-34479</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-34480">CVE-2026-34480</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-40490">CVE-2026-40490</a></summary>

Updated Elasticsearch plugin dependencies to patch 11 CVEs across Netty (multiple DoS, request smuggling, and CRLF injection flaws), Apache Log4j (malformed XML output), and AsyncHttpClient (credential leakage on redirect). These fixes address high-severity vulnerabilities including denial-of-service via crafted packets, HTTP request smuggling, and sensitive credential exposure during cross-domain redirects.

</details>
<details>
<summary><strong>🚀New</strong> (ECK) 3.4.1 support</summary>

Added support for Elastic Cloud on Kubernetes (ECK) operator version 3.4.1, ensuring compatibility with the latest ECK release for managing Elasticsearch and Kibana deployments on Kubernetes.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Cleaned newer builds of ancient libraries to avoid false positive CVE scanner reports</summary>

Removed outdated bundled libraries from the Kibana plugin build to eliminate false positive CVE scanner alerts. This cleanup ensures security scanning tools no longer flag ancient dependencies that were present in the build artifacts but not actually used at runtime.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) <a href="https://forum.readonlyrest.com/t/log-files-rotations/2930/2">Added support for rolling-file logging</a></summary>

Added rolling-file logging support for the ROR Kibana plugin, addressing community requests for log file rotation. This prevents log files from growing unboundedly and makes log management easier for production deployments.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) ROR initialisation now retries automatically when Elasticsearch is not yet fully ready at Kibana startup</summary>

ROR initialization now automatically retries when Elasticsearch is not yet fully available during Kibana startup. This eliminates manual restarts in containerized or orchestrated environments where Kibana may start before Elasticsearch is ready to accept connections.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://forum.readonlyrest.com/t/issues-with-letsencrypt-certs-from-dehydrated-curl-error-60-ssl-certificate-problem-unable-to-get-local-issuer-certificate/2889">External SSL now supports EC private keys produced by dehydrated and similar ACME clients</a></summary>

External SSL configuration now supports EC (Elliptic Curve) private keys generated by dehydrated and similar ACME clients. This resolves compatibility issues where Let's Encrypt certificates obtained via these tools caused SSL handshake failures in ROR's external SSL layer.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Slashed ACL evaluation overhead for wildcard index patterns: 49x more throughput, 98% lower p99 latency, and 50% less CPU compared to the previous ROR version</summary>

Drastically optimized ACL evaluation for wildcard index patterns, delivering up to 49x more throughput, 98% lower p99 latency, and 50% less CPU usage compared to the previous ROR version. This is a significant performance improvement for clusters with complex index pattern rules.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) ROR bootstrap settings in <code>elasticsearch.yml</code> are now configured via proper nested YAML blocks under <code>readonlyrest.*</code> keys</summary>

ROR bootstrap settings in `elasticsearch.yml` can now be configured using proper nested YAML blocks under `readonlyrest.*` keys, providing a cleaner and more intuitive configuration structure compared to the previous flat key format.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Improved consistency of groups rule settings - the <code>users</code> section can only be present in the config when there is at least one groups rule that uses it</summary>

Improved configuration validation for groups rules: the `users` section is now only allowed in the configuration when at least one groups rule actually references it. This prevents orphaned user definitions and makes configuration errors easier to catch at startup.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/cannot-download-generated-report-for-kibana-8-19-7/2927/38">Fixed a problem with downloading reports when multitenancy is disabled for Kibana &gt; 8.13.x</a></summary>

Fixed a problem where downloading generated reports failed with a 404 error in Kibana versions above 8.13.x when multitenancy was disabled. The issue occurred when the `kibana.index` setting was omitted from `kibana.yml` and is now resolved.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed a bug with the <code>x-ror-tenancy-id</code> header not being respected in direct Kibana requests</summary>

Fixed a bug where the `x-ror-tenancy-id` header was not being properly respected when making direct requests to Kibana. This ensures that multi-tenant routing via the custom header works correctly in all request scenarios.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed a problem with the OIDC proxy where the Issuer cert endpoint wasn't passed through a proxy</summary>

Fixed an issue in the OIDC proxy where the Issuer certificate endpoint was not being passed through the configured proxy. This caused OIDC authentication failures in environments where all outbound traffic must go through a corporate proxy.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed a problem with correctly setting <code>nextUrl</code> when redirecting from OIDC with an external proxy</summary>

Fixed a problem where the `nextUrl` redirect parameter was not correctly set during OIDC authentication flows when an external proxy was involved. This ensures users are redirected to the correct page after successful OIDC login in proxied environments.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved a problem with the relative path for <code>readonlyrest_kbn.login_custom_logo</code></summary>

Resolved an issue where the `readonlyrest_kbn.login_custom_logo` setting did not correctly handle relative paths. Custom login page logos configured with relative paths now display properly.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/authorization-via-proxy-auth-does-not-work-correctly/2969/9">Fixed a problem with logging in to Kibana when proxy auth is enabled and the <code>x-forwarded-user</code> header is set</a></summary>

Fixed a login issue in Kibana when proxy authentication is enabled and the `x-forwarded-user` header is present. The proxy auth flow now correctly processes the forwarded user identity, resolving authentication failures reported by users in proxy-based deployments.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved a problem with the ROR KBN plugin loading when different plugin versions and non-sticky sessions are used</summary>

Resolved a plugin loading issue that occurred when different ROR plugin versions were deployed across Kibana instances behind a load balancer without sticky sessions. The fix ensures consistent plugin behavior regardless of which Kibana node handles the request.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed the user metadata response returning the same Kibana index for all of a user's groups when the index uses <code>@{acl:current_group}</code></summary>

Fixed a bug where the user metadata response returned the same Kibana index for all of a user's groups when the index pattern used the `@{acl:current_group}` variable. Each group now correctly resolves to its own Kibana index as intended.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed the <code>expand_wildcards</code> parameter being ignored during index resolution: ROR now correctly filters indices and aliases by their open/closed state when resolving wildcard patterns, preventing closed indices from leaking into rewritten requests</summary>

Fixed a critical issue where the `expand_wildcards` parameter was ignored during index resolution. ROR now correctly respects the open/closed state of indices when resolving wildcard patterns, preventing closed indices from being inadvertently included in rewritten requests and causing unexpected behavior.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed a missing Kibana access policy in the metadata response when a matched ACL block has no <code>kibana</code> section configured; the default unrestricted access is now always returned</summary>

Fixed a bug where the metadata response was missing the Kibana access policy when a matched ACL block had no `kibana` section configured. The default unrestricted access policy is now always returned, ensuring consistent Kibana behavior even when the ACL block doesn't explicitly define Kibana rules.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/global-checkpoint-sync-blocked/2870">The ES action <code>indices:admin/seq_no/global_checkpoint_sync</code> is now treated as an internal action and bypasses ACL evaluation. This action is dispatched by Elasticsearch internally after write operations and should never require explicit user permissions</a></summary>

The `indices:admin/seq_no/global_checkpoint_sync` action is now treated as an internal Elasticsearch action and bypasses ACL evaluation. This action is dispatched internally after write operations and should never require explicit user permissions. Previously, strict ACL rules could block this action, causing write operation failures.

</details>

### (2026-04-10) What's new in **ROR 1.69.1**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) Fixed vulnerability <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-2950">CVE-2026-2950</a></summary>

Fixed a prototype pollution vulnerability (CVE-2026-2950) in the Lodash library used by Kibana. The issue allowed attackers to bypass a previous fix (CVE-2025-13465) by using array-wrapped path segments in `_.unset` and `_.omit` functions, potentially deleting properties from built-in prototypes. The vulnerability is patched by upgrading Lodash to version 4.18.0.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) 9.4.2, 9.4.1, 9.4.0, 9.3.5, 9.3.4, 9.3.3, 9.2.8, 8.19.16, 8.19.15, 8.19.14 support</summary>

Added compatibility with the latest Kibana versions, including 9.4.x, 9.3.x, 9.2.8, and multiple 8.19.x releases. Users running these Kibana versions can now install and use ReadonlyREST without compatibility issues.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.4.2, 9.4.1, 9.4.0, 9.3.5, 9.3.4, 9.3.3, 9.2.8, 8.19.16, 8.19.15, 8.19.14 support</summary>

Added compatibility with the latest Elasticsearch versions, covering 9.4.x, 9.3.x, 9.2.8, and multiple 8.19.x releases. Users on these Elasticsearch versions can now deploy ReadonlyREST for access control.

</details>
<details>
<summary><strong>🚀New</strong> (ECK) 3.4.0 support</summary>

Added support for Elastic Cloud on Kubernetes (ECK) version 3.4.0, enabling ReadonlyREST deployment in Kubernetes environments running this ECK version.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed <code>jsonwebtoken-ancient</code> being stripped from Kibana builds earlier than 7.11.0</summary>

Fixed an issue where the `jsonwebtoken-ancient` dependency was incorrectly removed from Kibana builds for versions earlier than 7.11.0, which could cause JWT authentication failures on older Kibana deployments.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Filtered out Fleet-based apps from search results when Management is hidden in Kibana 8.x and 9.x</summary>

Fixed a search visibility issue where Fleet-based applications (e.g., Integrations, Fleet) would still appear in Kibana search results even when the Management section was hidden by security rules. These apps are now properly filtered out.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed <code>/pkp/session-probe</code> requests being blocked by browsers that enforce async-only calls</summary>

Fixed a compatibility issue where browsers enforcing async-only fetch calls would block the `/pkp/session-probe` requests used for session health checks. This ensures seamless session validation across all modern browsers.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed a problem with redirecting to the login form after a 401 error following a session probe check</summary>

Fixed a redirect loop issue where users would not be properly redirected to the login form after receiving a 401 error during a session probe check. Users are now correctly prompted to re-authenticate.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed a missing Kibana access policy in the metadata response when the matched ACL block has no <code>kibana</code> section configured</summary>

Fixed an issue where the Elasticsearch metadata response was missing the Kibana access policy when the matched ACL rule block did not explicitly define a `kibana` section. The policy is now properly included in the response metadata.

</details>

### (2026-04-02) What's new in **ROR 1.69.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-24001">CVE-2026-24001</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-69873">CVE-2025-69873</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-2391">CVE-2026-2391</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-25639">CVE-2026-25639</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-27904">CVE-2026-27904</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-3449">CVE-2026-3449</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-15599">CVE-2025-15599</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-33750">CVE-2026-33750</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2026-4867">CVE-2026-4867</a>, <a href="https://www.tenable.com/cve/CVE-2026-34601">CVE-2026-34601</a>, <a href="https://nvd.nist.gov/vuln/detail/cve-2022-31129">CVE-2022-31129</a></summary>

This release addresses eleven known vulnerabilities in the Kibana plugin's dependency tree, including CVE-2026-34601 (XML structure injection in `@xmldom/xmldom` via improper neutralization of the CDATA terminator). Upgrading to 1.69.0 is recommended for all Kibana plugin users; see the linked advisories for per-CVE details.

</details>
<details>
<summary><strong>🚀New</strong> (KBN/ES) <a href="https://docs.readonlyrest.com/elasticsearch/fleet">Added Fleet support via native API key and service account token authentication (ES 7.14+)</a></summary>

ReadonlyREST can now secure Elastic Fleet deployments. Fleet Server authenticates with the `elastic/fleet-server` service account token and each enrolled Elastic Agent with an API key — both created and rotated dynamically at runtime, so they can't be matched by static `auth_key` rules. The new `token_authentication` rule delegates validation of these credentials to Elasticsearch, meaning ROR never sees or stores the token values and agents can be enrolled or re-keyed without config changes.

</details>
<details>
<summary><strong>🚀New</strong> (KBN/ES) The ReadonlyREST Audit Dashboard available in the Kibana plugin now supports audit events written to data streams</summary>

The Audit Dashboard can now read audit events stored in data streams, not just regular indices, so you can keep using data-stream-based audit storage and still visualize it in Kibana.

</details>
<details>
<summary><strong>🚀New</strong> (KBN/ES) The ReadonlyREST Audit Dashboard provided by the Kibana plugin can now be used with the ECS (Elastic Common Schema) audit index</summary>

If you serialize audit events with the ECS serializer, the Audit Dashboard now understands that index layout and can visualize those events directly.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) <a href="https://forum.readonlyrest.com/t/multi-tenancy-and-link-sharing/1978/3">Added support for opening different tenancies in separate tabs</a></summary>

Kibana users can now work in multiple tenancies at once by opening each in its own browser tab, instead of switching back and forth in a single tab.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) <a href="https://forum.readonlyrest.com/t/multi-tenancy-and-link-sharing/1978/3">Added support for sharing links to Kibana visualizations for the selected tenancy</a></summary>

Shared Kibana links now carry the tenancy context, so a recipient opening a link to a visualization lands in the same tenancy it was created in rather than their default one.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) Added support for rolling upgrades when upgrading the ROR Elasticsearch plugin and ROR Kibana plugin in a cluster</summary>

You can now upgrade the ROR Elasticsearch and Kibana plugins node by node without taking the whole cluster down, keeping Kibana available during the upgrade window.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) All predefined audit serializers except the ECS serializer, and the custom serializers that extend them, now write the <code>blocks_history</code> field. With many ACL blocks, the audit events become much larger. To leave the field out, <a href="https://docs.readonlyrest.com/elasticsearch/audit#equivalents-of-the-predefined-serializers">use the configurable serializer</a>. In 1.69.x and 1.70.x, use <code>verbosity_level_serialization_mode: [INFO]</code> instead of <code>allowed_events_serialization_mode</code>.</summary>

Audit events produced by the non-ECS predefined serializers (and custom serializers extending them) now include `blocks_history`. With many ACL blocks this can make events substantially larger, so review your audit storage sizing. To omit the field, use the configurable serializer — in 1.69.x and 1.70.x use `verbosity_level_serialization_mode: [INFO]` rather than `allowed_events_serialization_mode`.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Removed the need for manual username input in the impersonation mechanism</summary>

Impersonation no longer requires typing the target username by hand, streamlining the admin workflow when acting on behalf of another user.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Fixed an error in Kibana caused by empty data streams in Kibana 8.18.0+</summary>

Kibana 8.18.0+ could throw an error when a data stream contained no documents; this is now handled gracefully.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Added a fallback for an empty <code>indices</code> field in the Audit Dashboard</summary>

Audit events without an `indices` field no longer break the Audit Dashboard; a fallback value is used instead.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) <a href="https://docs.readonlyrest.com/develop/examples/custom-middleware">Updated custom metadata examples to use the new method. <code>getIdentitySession</code> and <code>getAuthorizationHeaders</code> are now deprecated in favor of <code>getUserRequestIdentity</code>, <code>getIdentitySessionHeaders</code>, and <code>getWhitelistedHeaders</code></a></summary>

The custom middleware documentation examples now use the new identity API. `getIdentitySession` and `getAuthorizationHeaders` are deprecated in favor of `getUserRequestIdentity`, `getIdentitySessionHeaders`, and `getWhitelistedHeaders` — update your custom middleware accordingly.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch#token_authentication"><code>token_authentication</code> rule extended with <code>api_key</code> and <code>service_token</code> types</a></summary>

The `token_authentication` rule now accepts `api_key` and `service_token` types in addition to the existing ones, letting you match Elasticsearch API keys and service account tokens in ACL blocks. This is the building block behind the new Fleet support.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://forum.readonlyrest.com/t/distinguish-between-wrong-credentials-and-missing-permissions/2914">Audit log entries and ACL history now include a human-readable reason when a request is denied, making access-control troubleshooting significantly easier</a></summary>

Denied requests now record a human-readable reason, distinguishing cases such as authentication failures (e.g. invalid password vs. username mismatch), authorization failures, and group authorization failures — previously indistinguishable in the logs. This makes it much faster to tell "wrong credentials" apart from "missing permissions".

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Added the new <code>matched_block_names</code> field to audit entries created by audit log serializers other than ECS and custom serializers. The <code>reason</code> field is now deprecated.</summary>

Non-ECS predefined serializers now emit `matched_block_names`, listing which ACL blocks matched a request. The `reason` field is deprecated in favor of this new field.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Users defined with LDAP, external, and <code>ror_kbn</code> authentication are no longer treated as local users by the impersonation mechanism</summary>

Impersonation now correctly distinguishes externally authenticated users (LDAP, external, `ror_kbn`) from local users, so they are no longer handled as local accounts by the impersonation mechanism.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) The ROR Kibana plugin can no longer be used when the <code>prompt_for_basic_auth: true</code> setting is configured</summary>

The ROR Kibana plugin is now disabled when `prompt_for_basic_auth: true` is set, since the two authentication flows are incompatible.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved a memory leak related to direct calls via the Kibana API</summary>

Direct calls to the Kibana API no longer leak memory, improving long-term stability of the Kibana plugin.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) No longer shows the "Data Set Quality" and "Index management" applications to users with RO or RO_strict access</summary>

Users with read-only (RO) or RO_strict access no longer see the "Data Set Quality" and "Index management" applications, which they cannot meaningfully use.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed JWT token authorization when using embedded Kibana</summary>

JWT token authorization now works correctly when Kibana is embedded in another application.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed the styling of the page-not-found screen for Kibana 9.x</summary>

The page-not-found screen is now rendered correctly on Kibana 9.x.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Correctly displays the "Who uses what indices?" Audit Dashboard visualization when indices are not specified in the audit events</summary>

The "Who uses what indices?" visualization now renders correctly for audit events that don't specify indices, instead of failing or showing incomplete data.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/sending-logs-to-another-cluster/2925">Improved stability when sending audit logs to another cluster, so temporary remote cluster outages no longer affect the main cluster</a></summary>

Previously, an unreachable remote audit cluster could cause circuit-breaking exceptions and 429 errors on the ROR-protected cluster. Audit events are now dropped gracefully when the remote cluster is unavailable, while the local cluster keeps serving requests normally.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed Search Profiler being inactive in Kibana 8.18.0+</summary>

The Search Profiler is now available again for users on Kibana 8.18.0 and later.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <code>beshultd/elasticsearch-readonlyrest</code> images for ES 7.16.x, 7.17.0–7.17.6, and 8.0.x–8.4.x now ship with a patched JDK, replacing bundled JDK 17.0.0–17.0.4 / JDK 18, which crashes on cgroup v2 hosts due to JDK-8287073</summary>

Docker images for ES 7.16.x, 7.17.0–7.17.6, and 8.0.x–8.4.x now bundle a patched JDK instead of JDK 17.0.0–17.0.4 / JDK 18, which crashes on cgroup v2 hosts (JDK-8287073). If you run these versions on modern container hosts, pull the updated images.

</details>

### (2026-01-07) What's new in **ROR 1.68.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2024-51999">CVE-2024-51999</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-65945">CVE-2025-65945</a></summary>

This release addresses two Kibana-related security vulnerabilities. CVE-2024-51999 was a rejected CVE issued in error and has been removed. CVE-2025-65945 fixes an improper signature verification flaw in the auth0/node-jws library that could allow attackers to bypass HMAC signature verification when using user-provided data in the secret lookup process.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-67735">CVE-2025-67735</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-66453">CVE-2025-66453</a></summary>

This release patches two Elasticsearch-related security vulnerabilities. CVE-2025-67735 addresses a CRLF injection vulnerability in the Netty framework that could lead to HTTP request smuggling attacks. CVE-2025-66453 fixes a denial-of-service vulnerability in the Rhino JavaScript engine where crafted floating-point numbers could cause excessive CPU consumption.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) Audit outputs now use the round-robin strategy for custom audit clusters. <a href="https://docs.readonlyrest.com/elasticsearch/audit#custom-audit-cluster">Audit nodes must belong to the same Elasticsearch cluster; otherwise, audit events may be incomplete</a>  for configuration guidelines.</summary>

The audit system now uses round-robin distribution for custom audit clusters. Administrators must ensure all audit nodes belong to the same Elasticsearch cluster to prevent incomplete audit events. This change improves load distribution but requires proper cluster configuration.

</details>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 9.3.2, 9.3.1, 9.3.0, 9.2.7, 9.2.6, 9.2.5, 9.2.4, 9.1.10, 8.19.13, 8.19.12, 8.19.11, 8.19.10 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 9.3.2, 9.3.1, 9.3.0, 9.2.7, 9.2.6, 9.2.5, 9.2.4, 9.1.10, 8.19.13, 8.19.12, 8.19.11, 8.19.10 support
<details>
<summary><strong>🚀New</strong> (KBN) Added "Remember last picked tenant" feature for external identity providers</summary>

This feature enhances user experience by remembering the last selected tenant when using external identity providers. Users no longer need to reselect their preferred tenant on each login, streamlining the authentication process for multi-tenant environments.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) Introduced support for the Kibana Data Set Quality beta application</summary>

ROR now supports the Kibana Data Set Quality beta application, allowing administrators to manage and monitor data quality metrics within their secured Kibana environment. This integration ensures compatibility with Elastic's latest data management tools.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) Restyled ROR menu featuring searchable tenancy selector</summary>

The ROR menu interface has been redesigned with a modern look and includes a searchable tenancy selector. This improvement makes it easier for users to find and switch between tenants in environments with large numbers of tenants.

</details>
<details>
<summary><strong>🚀New</strong> (ES) Added new rules: <a href="https://docs.readonlyrest.com/elasticsearch#jwt_authentication"><code>jwt_authentication</code></a> and <a href="https://docs.readonlyrest.com/elasticsearch#jwt_authorization"><code>jwt_authorization</code></a>, as alternatives to the existing <code>jwt_auth</code> rule</summary>

Two new JWT rules provide more granular control over authentication and authorization processes. The `jwt_authentication` rule handles user identity verification, while `jwt_authorization` manages permission assignments, offering greater flexibility compared to the combined `jwt_auth` rule.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#using-ecs-serializer">New audit log serializer compliant with Elastic Common Schema (ECS)</a></summary>

A new ECS-compliant audit log serializer ensures audit events follow Elastic's standardized format. This improves compatibility with Elastic Stack tools and makes audit data easier to analyze using ECS-aware applications and dashboards.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#configuration">The audit can be enabled or disabled on the block level</a></summary>

Audit logging can now be controlled at the individual rule block level, providing finer-grained control over what gets logged. Administrators can enable or disable auditing for specific access control blocks while maintaining global audit settings.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Disabled caching in the Login CSRF protection mechanism.</summary>

Caching has been disabled in the Login CSRF protection to enhance security. This prevents potential CSRF token reuse and ensures each authentication request uses fresh, unique tokens for improved protection against cross-site request forgery attacks.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Made the tenant indicator always visible and improved its dropdown behavior</summary>

The tenant indicator is now always visible in the UI, providing constant awareness of the current tenant context. The dropdown behavior has been improved for better usability and smoother tenant switching experience.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Added stack traces to ReadonlyREST KBN plugin error logs for easier debugging</summary>

Error logs now include full stack traces, making it easier for administrators to diagnose and troubleshoot issues. This enhancement significantly improves debugging capabilities by providing detailed error context and call paths.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://forum.readonlyrest.com/t/ldap-connection-timeout-leads-to-authentication-error/2899">Added LDAP connection health checking to prevent stale connection authentication failures</a></summary>

Improved LDAP connection health checking prevents authentication failures caused by stale connections in the pool. This fix addresses issues where daily login attempts would fail after periods of inactivity, particularly in environments with network proxies like Kubernetes.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#using-configurable-serializer">Enable nested field definitions in the configurable audit log serializer for more flexible audit logging</a></summary>

The configurable audit log serializer now supports nested field definitions, allowing more complex and structured audit data. This provides greater flexibility in customizing audit event formats to match specific organizational requirements.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#predefined-serializers">The predefined audit log serializers</a> now include a new <code>logged_user</code> field, which contains a human-readable username</summary>

Predefined audit log serializers now include a `logged_user` field displaying human-readable usernames. This enhancement makes audit logs more readable and easier to interpret by showing actual user identities instead of technical identifiers.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved an issue causing the Kibana Search Sessions app to fail on Kibana 8.x</summary>

Fixed a compatibility issue that prevented the Kibana Search Sessions application from functioning properly on Kibana 8.x versions. This ensures full compatibility with Elastic's search session management features.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/errors-after-upgrade-kibana-7-17-29-to-8-19-7/2887">Fixed cluster resolution issues that caused Kibana errors and unexpected logouts in versions 8.19.x and above</a></summary>

Resolved cluster resolution problems that were causing Kibana errors and unexpected user logouts after upgrading to Elasticsearch 8.19.x and later versions. This fix addresses compatibility issues introduced in recent Elasticsearch releases.

</details>

### (2025-11-29) What's new in **ROR 1.67.3**
<details>
<summary><strong>🚀New</strong> (KBN) 9.2.3, 9.2.2, 9.1.9, 9.1.8, 8.19.9, 8.19.8 support</summary>

ReadonlyREST now officially supports Kibana versions 9.2.3, 9.2.2, 9.1.9, 9.1.8, 8.19.9, and 8.19.8. This ensures compatibility with the latest Kibana security patches and features, allowing administrators to secure their Kibana instances with the most recent releases.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.2.3, 9.2.2, 9.1.9, 9.1.8, 8.19.9, 8.19.8 support</summary>

This release adds official support for Elasticsearch versions 9.2.3, 9.2.2, 9.1.9, 9.1.8, 8.19.9, and 8.19.8. Users can now deploy ReadonlyREST with these Elasticsearch versions to benefit from the latest security updates and performance improvements while maintaining full access control functionality.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Resolved index resolution compatibility issue with Elasticsearch 9.1.7</summary>

Fixed a compatibility issue where ReadonlyREST had problems resolving index patterns and aliases correctly when running with Elasticsearch 9.1.7. This fix ensures proper index resolution and access control enforcement for users upgrading to or already using Elasticsearch 9.1.7.

</details>

### (2025-11-13) What's new in **ROR 1.67.2**
<details>
<summary><strong>🚀New</strong> (KBN) 9.2.1, 9.1.7, 8.19.7 support</summary>

ReadonlyREST now officially supports Kibana versions 9.2.1, 9.1.7, and 8.19.7. This ensures compatibility with the latest Kibana security patches and features, allowing users to upgrade their Kibana deployments while maintaining ReadonlyREST security functionality.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.2.1, 9.1.7, 8.19.7 support</summary>

ReadonlyREST now officially supports Elasticsearch versions 9.2.1, 9.1.7, and 8.19.7. This update provides compatibility with the latest Elasticsearch security updates and performance improvements, ensuring seamless integration of ReadonlyREST security features with these Elasticsearch releases.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed SAML/OIDC provider support behind a reverse proxy when <code>server.rewriteBasePath: false</code> is set in kibana.yml</summary>

This fix resolves an issue where SAML and OpenID Connect authentication providers would fail when Kibana is deployed behind a reverse proxy with `server.rewriteBasePath: false` configuration. The problem occurred because ReadonlyREST was incorrectly handling URL rewriting in this specific deployment scenario, preventing successful authentication through reverse proxy setups.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Delegated handling of certain internal exceptions to Elasticsearch, preserving native error responses</summary>

This fix improves error handling by allowing Elasticsearch to process certain internal exceptions natively instead of ReadonlyREST intercepting them. This ensures that error responses maintain their original Elasticsearch format and behavior, providing better compatibility with client applications that expect specific error response structures from Elasticsearch.

</details>

### (2025-11-03) What's new in **ROR 1.67.1**
<details>
<summary><strong>🚀New</strong> (KBN) 9.2.0, 9.1.6, 8.19.6 support</summary>

Ensures compatibility and full security functionality with the latest Kibana releases, allowing safe upgrades to versions 9.2.0, 9.1.6, and 8.19.6.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.2.0, 9.1.6, 8.19.6 support</summary>

Provides official support for Elasticsearch versions 9.2.0, 9.1.6, and 8.19.6, ensuring the plugin's security features work correctly across the latest stack releases.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Allow using the <code>actions</code> rule with the <code>kibana</code> rule in the same block when <code>kibana.access: unrestricted</code></summary>

Removes a previous restriction, granting administrators greater configuration flexibility to combine fine-grained action controls with Kibana access rules in unrestricted blocks.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed JWT handling for wrong license edition</summary>

Resolves an authentication failure where JWT validation incorrectly failed based on license type, ensuring reliable JWT authentication regardless of the Elastic license edition.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Suppressed “Forbidden” toast in Discover/Dashboard on Kibana 8.x–9.x</summary>

Eliminates confusing and unnecessary 'Forbidden' pop-up notifications in Kibana's Discover and Dashboard apps when access is correctly denied by ROR rules, improving the user experience.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/unable-to-download-reports-from-kibana/2859/2">Resolved report download failure on Kibana 9.1.x</a></summary>

Fixes a critical bug that blocked users from downloading reports (PDF, PNG, CSV) from Kibana 9.1.x dashboards and visualizations, restoring essential reporting functionality.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed timeout when saving Security settings</summary>

Addresses a configuration issue where attempts to save Security settings in Kibana would hang and eventually timeout, preventing administrators from applying critical security changes.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Restored visibility of reports when multiple data streams exist for a reporting index</summary>

Corrects an issue where generated reports became invisible in the Kibana UI if the reporting index was backed by multiple data streams, ensuring all reports are accessible.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed invisible reports for non-tenancy users on Kibana 9.1.x</summary>

Resolves a bug specific to Kibana 9.1.x where users not utilizing multi-tenancy features could not see their generated reports, effectively breaking the reporting interface for them.

</details>

### (2025-10-14) What's new in **ROR 1.67.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-58754">CVE-2025-58754</a></summary>

This fix addresses CVE-2025-58754, a Denial of Service vulnerability in the Axios HTTP client library (used by the Kibana plugin). When processing `data:` URIs on Node.js, Axios ignored `maxContentLength` and `maxBodyLength` limits, allowing an attacker to trigger unlimited memory allocation and crash the process. The Axios dependency has been updated to a patched version.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-58057">CVE-2025-58057</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-58056">CVE-2025-58056</a></summary>

Two Netty vulnerabilities have been patched in the Elasticsearch plugin. CVE-2025-58057 is a DoS flaw where the BrotliDecoder and other decompression decoders could allocate unlimited byte buffers, causing Out-of-Memory errors. CVE-2025-58056 is an HTTP request smuggling vulnerability caused by Netty incorrectly accepting standalone newline characters (LF) as chunk-size line terminators instead of requiring CRLF per HTTP/1.1 spec. The Netty dependency has been updated to a fixed version.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#using-configurable-serializer">Added support for defining a custom audit serializer directly in ROR settings (no code required)</a></summary>

Previously, customizing the format of audit log events required writing a Scala or Java serializer, compiling it into a JAR, and adding it to the plugin classpath. Now you can define a custom audit serializer directly in the ROR configuration using YAML — no coding or compilation needed. This makes it much easier to tailor audit event fields to your specific monitoring and compliance requirements.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#predefined-serializers">Introduced new predefined audit serializers: <code>ReportingAllEventsAuditLogSerializer</code>, <code>ReportingAllEventsWithQueryAuditLogSerializer</code></a></summary>

Two new built-in audit serializers have been added. `ReportingAllEventsAuditLogSerializer` logs all audit events regardless of verbosity settings, while `ReportingAllEventsWithQueryAuditLogSerializer` does the same but also captures the full request body. These complement the existing serializers and give administrators more granular control over audit logging without needing custom code.

</details>
<details>
<summary><strong>🚀New</strong> (ES) Added new rules: <a href="https://docs.readonlyrest.com/elasticsearch#ror_kbn_authentication"><code>ror_kbn_authentication</code></a> and <a href="https://docs.readonlyrest.com/elasticsearch#ror_kbn_authorization"><code>ror_kbn_authorization</code></a>, as alternatives to the existing <code>ror_kbn_auth</code> rule</summary>

The existing `ror_kbn_auth` rule combined both authentication and authorization into a single rule. The new `ror_kbn_authentication` and `ror_kbn_authorization` rules allow you to split these concerns into separate ACL blocks, giving you more flexibility to define different authentication methods and authorization logic independently in your security configuration.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) <a href="https://docs.readonlyrest.com/kibana#clock-skew-tolerance">Added OIDC <code>clock-skew-tolerance</code> configuration option in <code>kibana.yml</code></a></summary>

A new `clock-skew-tolerance` configuration option has been added for OIDC authentication in the Kibana plugin. This allows administrators to configure how much time drift (clock skew) is tolerated between the Kibana server and the OIDC identity provider when validating token timestamps, helping to avoid authentication failures in environments with slight clock discrepancies.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) <a href="https://docs.readonlyrest.com/kibana#terminate-kibana-on-es-high-watermark">Added option to disable Kibana termination on watermark errors in <code>kibana.yml</code></a></summary>

Previously, when Elasticsearch disk watermark thresholds were exceeded, the ROR Kibana plugin would terminate Kibana to prevent data loss. A new configuration option has been added to `kibana.yml` that allows administrators to disable this automatic termination behavior, giving them more control over how their cluster handles high watermark scenarios.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Logout did not invalidate the app session when the <code>ror_kbn_auth</code> rule was used with local group definitions</summary>

When using the `ror_kbn_auth` rule with locally defined groups, the logout action was not properly invalidating the Kibana application session. This meant that after logging out, the session could potentially remain active. This has been fixed so that logout correctly terminates the session regardless of how groups are defined.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/kibana-data-view-filter-not-working-with-keyword/2843">Restored keyword field value suggestions in Discover/Data View filters</a></summary>

After upgrading ROR to versions 1.60+, the Discover and Data View filter dropdowns in Kibana stopped showing value suggestions for keyword fields. This regression has been fixed, restoring the expected autocomplete behavior when filtering by keyword fields in Kibana's data exploration tools.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Integration-based options were visible in search results even when the app was marked as hidden</summary>

When certain Kibana apps were configured as hidden, their integration-based options (such as dashboards or visualizations) could still appear in Kibana's global search results. This fix ensures that when an app is marked as hidden, its associated integration options are also properly excluded from search results.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Index Management appeared in app search results even when the app was declared as hidden</summary>

The Index Management app in Kibana was still appearing in global search results even when administrators had explicitly marked it as hidden in the ROR security configuration. This has been corrected so that hidden apps are fully excluded from search results.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved an issue with CSRF token override when multiple browser tabs were open</summary>

When users had multiple Kibana browser tabs open simultaneously, CSRF token management could cause one tab's token to override another's, leading to unexpected request failures. This issue has been resolved to ensure proper CSRF token isolation across multiple tabs.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed OIDC compatibility for Kibana 7.10.2 and earlier</summary>

OIDC authentication was broken on older Kibana versions (7.10.2 and earlier) due to compatibility issues with the ROR Kibana plugin. This fix restores proper OIDC support for users running these legacy Kibana versions.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Restored backward compatibility for custom audit log serializer implementations extending the <code>DefaultAuditLogSerializer</code> class. Custom serializers compiled against ROR 1.65 or 1.66 that use <code>DefaultAuditLogSerializer</code> must be recompiled to work correctly</summary>

Custom audit log serializers that were compiled against ROR 1.65 or 1.66 and extended the `DefaultAuditLogSerializer` class stopped working due to internal API changes. Backward compatibility has been restored, though custom serializers compiled against those versions must be recompiled to work correctly with this release.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed a defect that broke the "Snapshot and Restore" functionality in Kibana</summary>

A defect in the Elasticsearch plugin was preventing the Snapshot and Restore functionality in Kibana from working correctly. This has been fixed, restoring the ability to create, manage, and restore snapshots through the Kibana UI when ROR security is active.

</details>

### (2025-09-03) What's new in **ROR 1.66.1**
<details>
<summary><strong>🚀New</strong> (KBN) 9.1.5, 9.1.4, 9.0.8, 9.0.7 8.19.5, 8.19.4, 8.18.7 support</summary>

ReadonlyREST now supports Kibana versions 9.1.5, 9.1.4, 9.0.8, 9.0.7, 8.19.5, 8.19.4, and 8.18.7. This ensures compatibility with the latest Kibana releases and allows users to upgrade their Kibana instances while maintaining ROR security features.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.1.5, 9.1.4, 9.0.8, 9.0.7, 8.19.5, 8.19.4, 8.18.8, 8.18.7 support</summary>

ReadonlyREST now supports Elasticsearch versions 9.1.5, 9.1.4, 9.0.8, 9.0.7, 8.19.5, 8.19.4, 8.18.8, and 8.18.7. This update provides compatibility with the latest Elasticsearch releases across multiple version branches, ensuring users can securely run ROR with current Elasticsearch deployments.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/ror-1-65-1-java-17/2841">Patching issue in Elasticsearch 9.x, 8.19.x, and 8.18.x that caused startup failures on Java 17</a></summary>

Fixed a compatibility issue that prevented Elasticsearch clusters from starting when using Java 17 with ROR. The patch resolves startup failures affecting Elasticsearch versions 9.x, 8.19.x, and 8.18.x, ensuring smooth operation with modern Java runtime environments.

</details>

### (2025-08-28) What's new in **ROR 1.66.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-7339">CVE-2025-7339</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-7783">CVE-2025-7783</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-54419">CVE-2025-54419</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-9288">CVE-2025-9288</a></summary>

🚨Security Fix (KBN) — Patched multiple CVEs affecting Kibana's Node.js dependencies: CVE-2025-7339 (response header manipulation via `on-headers`), CVE-2025-7783 (HTTP Parameter Pollution via `form-data`), CVE-2025-54419 (SAML assertion bypass in Node-SAML), and CVE-2025-9288 (input validation flaw in `sha.js`). These fixes address vulnerabilities ranging from data manipulation to authentication bypass, ensuring your Kibana instances remain secure.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/hidden-functions-are-available-through-the-search/2840/2">Prevented visibility of hidden functions through Kibana UI search</a></summary>

🚨Security Fix (KBN) — Fixed an issue where hidden functions (features restricted by ReadonlyREST rules) could still be discovered and accessed via the Kibana UI search bar. This patch ensures that restricted functionality remains fully hidden from users, closing a potential information disclosure and privilege escalation vector.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) Removed internal failure details from error responses to prevent unintended information disclosure</summary>

🚨Security Fix (ES) — Internal error messages previously exposed stack traces and implementation details in certain failure scenarios. This information is now stripped from error responses, preventing potential leakage of sensitive system internals that could aid an attacker.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) 9.1.3, 9.1.2, 9.0.6, 8.19.3, 8.18.6 support</summary>

🚀New (KBN) — Added compatibility with Kibana versions 9.1.3, 9.1.2, 9.0.6, 8.19.3, and 8.18.6. Users on these versions can now install and run ReadonlyREST Kibana plugin without compatibility issues.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.1.3, 9.1.2, 9.0.6, 8.19.3, 8.18.6 support</summary>

🚀New (ES) — Added compatibility with Elasticsearch versions 9.1.3, 9.1.2, 9.0.6, 8.19.3, and 8.18.6. The Elasticsearch plugin now fully supports these releases.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Refined user metadata selection logic during login to prioritize matched blocks associated with a defined Kibana index</summary>

🧐Enhancement (ES) — Improved the login flow so that when multiple ACL blocks match a user, the system now prioritizes the block that is associated with a defined Kibana index. This results in more predictable and correct user metadata assignment, especially in multi-block configurations.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Patching: improved handling of the consent flag when provided via environment variables for more reliable configuration</summary>

🧐Enhancement (ES) — Enhanced the patching mechanism to more reliably process the consent flag when it is supplied through environment variables. This reduces configuration errors and ensures smoother automated deployments.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved issue with index deletion in <strong>Index Management</strong> via Kibana UI</summary>

🐞Fix (KBN) — Fixed a bug where users with appropriate permissions were unable to delete indices through the Kibana Index Management interface. Index deletion now works correctly when authorized by ReadonlyREST rules.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Corrected document display in <strong>Discover</strong> when indices are defined in the user ACL block</summary>

🐞Fix (KBN) — Resolved an issue where documents were not displayed correctly in the Kibana Discover section when indices were explicitly defined in the user's ACL block. Document browsing now works as expected in restricted index configurations.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed an error preventing <strong>Spaces</strong> from being deleted in Kibana <strong>9.1.0</strong></summary>

🐞Fix (KBN) — Addressed a specific error that prevented users from deleting Kibana Spaces in version 9.1.0 when ReadonlyREST was active. Space management now functions correctly on this version.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Corrected handling of <code>readonlyrest_kbn.whitelistedPaths</code> in <code>kibana.yml</code> when <code>xpack.security.enabled: true</code></summary>

🐞Fix (KBN) — Fixed a configuration handling issue where the `readonlyrest_kbn.whitelistedPaths` setting in `kibana.yml` was not properly respected when `xpack.security.enabled` was set to `true`. Whitelisted paths now work reliably regardless of the xpack security setting.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved startup issues for Kibana versions <strong>7.9.0 → 7.10.2</strong></summary>

🐞Fix (KBN) — Fixed a compatibility regression that caused ReadonlyREST to fail during Kibana startup on versions 7.9.0 through 7.10.2. Users on these older Kibana releases can now run the plugin without startup errors.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed report generation when <code>xpack.security.enabled: true</code> and <code>xpack.encryptedSavedObjects.encryptionKey</code> is set in Kibana <strong>8.19.x</strong> and <strong>9.1.x</strong></summary>

🐞Fix (KBN) — Resolved an issue where report generation (e.g., PDF/CSV exports) would fail in Kibana 8.19.x and 9.1.x when both `xpack.security.enabled` and `xpack.encryptedSavedObjects.encryptionKey` were configured. Reports now generate successfully in these environments.

</details>

### (2025-07-15) What's new in **ROR 1.65.1**
<details>
<summary><strong>🚀New</strong> (KBN) 9.1.1, 9.1.0, 9.0.5, 9.0.4, 8.19.2, 8.19.1, 8.19.0, 8.18.5, 8.18.4, 8.17.10, 8.17.9 support</summary>

ReadonlyREST now supports the latest Kibana versions including 9.1.1, 9.1.0, 9.0.5, 9.0.4, 8.19.2, 8.19.1, 8.19.0, 8.18.5, 8.18.4, 8.17.10, and 8.17.9. This ensures compatibility with recent Kibana releases and their security patches, allowing users to upgrade their Kibana instances while maintaining ReadonlyREST security features.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.1.1, 9.1.0, 9.0.5, 9.0.4, 8.19.2, 8.19.1, 8.19.0, 8.18.5, 8.18.4, 8.17.10, 8.17.9 support</summary>

The plugin now supports Elasticsearch versions 9.1.1, 9.1.0, 9.0.5, 9.0.4, 8.19.2, 8.19.1, 8.19.0, 8.18.5, 8.18.4, 8.17.10, and 8.17.9. This update provides compatibility with the latest Elasticsearch releases, including security updates and performance improvements from Elastic.

</details>
<details>
<summary><strong>🚀New</strong> (ECK) 3.1.0 support</summary>

ReadonlyREST now supports Elastic Cloud on Kubernetes (ECK) version 3.1.0. This enables users running Elasticsearch on Kubernetes through ECK to leverage ReadonlyREST's security features in their containerized environments with the latest ECK release.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Docker images now start correctly when <code>I_UNDERSTAND_AND_ACCEPT_ES_PATCHING</code> is set.</summary>

Fixed an issue where Elasticsearch Docker images with ReadonlyREST would fail to start when the environment variable `I_UNDERSTAND_AND_ACCEPT_ES_PATCHING` was set. This variable is commonly used in Elasticsearch Docker deployments to acknowledge patching terms, and the fix ensures smooth container startup.

</details>

### (2025-07-10) What's new in **ROR 1.65.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-5889">CVE-2025-5889</a></summary>

A vulnerability in the `brace-expansion` library (up to versions 1.1.11, 2.0.1, 3.0.0, 4.0.0) could lead to inefficient regular expression complexity and potential denial of service. This fix addresses the issue by updating the affected dependency to a patched version.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/cve-2024-29857">CVE-2024-29857</a> (when FIPS SSL is used)</summary>

A high-severity vulnerability (CVSS 7.5) in the Bouncy Castle cryptographic library (before 1.78) could cause excessive CPU consumption and denial of service when importing an EC certificate with specially crafted F2m parameters. This fix updates the Bouncy Castle dependency and is relevant when FIPS-compliant SSL is configured.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) Added support for configuring <a href="https://www.elastic.co/docs/troubleshoot/kibana/using-kibana-server-logs">JSON log format</a> in <code>kibana.yml</code>.</summary>

Administrators can now enable structured JSON logging for Kibana, making it easier to parse, index, and analyze logs with centralized log management tools like Elasticsearch and Logstash.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch/audit#configuration">Added support for a new output type: <code>data_stream</code> in audit logging</a>.</summary>

Audit events can now be stored in Elasticsearch data streams instead of regular indices. Data streams offer better lifecycle management, automatic rollover, and simplified retention policies via ILM. If the specified data stream doesn't exist, ReadonlyREST creates it automatically along with the necessary component templates and index template.

</details>
<details>
<summary><strong>🚀New</strong> (ES) Included Elasticsearch node name and cluster name in the audit reports.</summary>

Audit log entries now contain the originating Elasticsearch node name and cluster name, providing better traceability and context when auditing requests across multi-node or multi-cluster deployments.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Logged detailed messages when the CSRF token has expired.</summary>

Improved logging now provides clearer, more descriptive messages when a CSRF token expires, helping administrators diagnose and troubleshoot authentication-related issues more efficiently.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) <a href="https://docs.readonlyrest.com/kibana#user-info-source-methods">Added <code>id_token</code> as a valid option for <code>userInfoSource</code></a>.</summary>

Administrators can now configure the `userInfoSource` setting to use the `id_token` directly as the source of user information, providing more flexibility in OIDC-based authentication workflows.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Improved handling of JVM properties related to ROR settings.</summary>

The way ReadonlyREST processes and applies JVM property-based configuration settings has been refined, resulting in more reliable behavior and better error handling when custom JVM options are used.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed OIDC logout redirection issue by switching <code>redirect_uri</code> to <code>id_token_hint</code> and using <code>post_logout_redirect_uri</code>.</summary>

The OIDC logout flow has been corrected to use the standard `id_token_hint` parameter instead of `redirect_uri`, along with proper `post_logout_redirect_uri` handling, ensuring users are correctly redirected after logout.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) The ReadonlyREST Kibana plugin now accepts custom appender names defined in <code>kibana.yml</code>.</summary>

Previously, the plugin would reject custom logging appender names configured in Kibana's logging configuration. This fix ensures compatibility with custom appender setups.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) When "Remember Group After Logout" is enabled, groups without access are correctly ignored during login.</summary>

Fixed a bug where previously remembered groups that no longer had access permissions could still be applied during re-authentication. Now only groups with valid access are considered.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed issue where the Kibana index template was not applied for Kibana versions ≥ 8.8.0.</summary>

A compatibility issue with Kibana 8.8.0 and newer prevented the ROR index template from being properly applied. This fix restores correct template application for these versions.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Resolved a bug with <code>readonlyrest_kbn.resetKibanaIndexToTemplate: true</code> for Kibana 7.x.</summary>

The index reset functionality, which restores the Kibana index to match the expected template, was not working correctly on Kibana 7.x. This fix ensures the setting behaves as intended.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed an issue where a custom session index name was not respected after Kibana restart.</summary>

When a custom session index name was configured, Kibana would revert to the default session index after a restart. This fix ensures the custom session index name is persisted and used correctly across restarts.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Fixed an issue preventing snapshots from being restored when no indices were specified.</summary>

Restoring a snapshot without explicitly specifying indices (i.e., restoring all indices) was failing under certain conditions. This fix ensures that snapshot restore operations work correctly even when no index list is provided.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) File ownership and permissions are now preserved during <code>ror-tools</code> patch and unpatch operations.</summary>

Previously, running `ror-tools` to patch or unpatch Elasticsearch could alter file ownership and permissions. This fix ensures that the original file attributes are maintained throughout the patching process.

</details>

### (2025-05-17) What's new in **ROR 1.64.2**
<details>
<summary><strong>🚀New</strong> (KBN) 9.0.3, 9.0.2, 8.18.3, 8.18.2, 8.17.8, 8.17.7, 7.17.29 support</summary>

ReadonlyREST now supports the latest Kibana versions including 9.0.3, 9.0.2, 8.18.3, 8.18.2, 8.17.8, 8.17.7, and 7.17.29. This ensures compatibility with recent Kibana releases and their security updates.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 9.0.3, 9.0.2, 8.18.3, 8.18.2, 8.17.8, 8.17.7, 7.17.29 support</summary>

ReadonlyREST now supports the latest Elasticsearch versions including 9.0.3, 9.0.2, 8.18.3, 8.18.2, 8.17.8, 8.17.7, and 7.17.29. This provides compatibility with recent Elasticsearch releases and their security patches.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/ror-1-64-0-for-es9-0-1-windows-setup/2778">Fixed an issue with Elasticsearch patching process on Windows operating systems</a></summary>

Resolved a Windows-specific error that occurred during the Elasticsearch patching process with ReadonlyREST. The issue was successfully reproduced by the support team and fixed to ensure smooth installation on Windows environments.

</details>

### (2025-05-13) What's new in **ROR 1.64.1**
<details>
<summary><strong>🐞Fix</strong> (ES) Correct patching verification in ROR Docker image entrypoint</summary>

This fix addresses an issue in the Docker image entrypoint script where patching verification was not functioning correctly. The entrypoint script, which handles the application of security patches and configuration updates, now properly validates that patches are applied successfully before proceeding with container startup, ensuring reliable deployment of ROR-secured Elasticsearch instances.

</details>

### (2025-05-11) What's new in **ROR 1.64.0**
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://nvd.nist.gov/vuln/detail/CVE-2024-53382">CVE-2024-53382</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-27789">CVE-2025-27789</a>, <a href="https://www.cve.org/CVERecord?id=CVE-2025-29774">CVE-2025-29774</a></summary>

This release addresses three security vulnerabilities affecting the Kibana plugin, tracked as CVE-2024-53382, CVE-2025-27789, and CVE-2025-29774. We recommend upgrading to 1.64.0.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2023-3894">CVE-2023-3894</a>, <a href="https://nvd.nist.gov/vuln/detail/CVE-2025-25193">CVE-2025-25193</a></summary>

This release addresses two security vulnerabilities affecting the Elasticsearch plugin, tracked as CVE-2023-3894 and CVE-2025-25193. We recommend upgrading to 1.64.0.

</details>
<details>
<summary><strong>⚠️Warning</strong> (KBN) The <code>x-ror-current-group</code> header is deprecated. To select a tenancy in a Kibana API request, use the <a href="https://docs.readonlyrest.com/kibana#extending-the-kibana-api-with-the-x-ror-tenancy-id-header"><code>x-ror-tenancy-id</code> header</a>.</summary>

The `x-ror-current-group` header is deprecated and will be removed in a future release. Use the `x-ror-tenancy-id` header instead to select a tenancy in a Kibana API request — see the linked documentation.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) Acknowledgement needs to be accepted before the Elasticsearch patching process. For scripts, you can <a href="https://docs.readonlyrest.com/elasticsearch#id-3.-patch-elasticsearch">set the flag</a> to automate the process.</summary>

The Elasticsearch patcher now requires explicit acknowledgement of the implications of patching before proceeding. For automated installs, scripts can set the `--I_UNDERSTAND_AND_ACCEPT_ES_PATCHING=yes` flag (or the equivalent environment variable) to accept it automatically.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) Added an endpoint to retrieve all user tenancies via the ReadonlyREST API. See the <a href="https://portal.readonlyrest.com/docs/swagger/master#/User's%20tenants/get_api_ror_user_tenants">ReadonlyREST API Documentation</a> for usage details.</summary>

A new ReadonlyREST API endpoint returns all tenancies available to the current user. See the linked ReadonlyREST API documentation for usage details.

</details>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Introduced support for passing `x-ror-tenancy-id` in direct Kibana requests. See the [ReadonlyREST API Documentation](https://portal.readonlyrest.com/docs/swagger/master#/Example%20ReadonlyREST%20headers%20usage%20with%20Kibana%20API/get_api__) for details.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Introduced support for passing `x-ror-impersonating` in direct Kibana requests. See the [ReadonlyREST API Documentation](https://portal.readonlyrest.com/docs/swagger/master#/Example%20ReadonlyREST%20headers%20usage%20with%20Kibana%20API/get_api__) for details.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Retains the currently selected group information after user logout. This setting is user-configurable and disabled by default.
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Displays <a href="https://docs.readonlyrest.com/elasticsearch#unauthorized-response-configuration">detailed "reason" messages from the ROR Elasticsearch</a> response in the login form instead of a generic "Wrong credentials" message.</summary>

The Kibana login form now shows the detailed "reason" message returned by the ReadonlyREST Elasticsearch unauthorized response (when configured) instead of the generic "Wrong credentials" message, giving users clearer feedback about rejected logins.

</details>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Added support for passing additional [SAML](https://docs.readonlyrest.com/kibana#additional-parameters) and [OIDC](https://docs.readonlyrest.com/kibana#additional-parameters) config parameters via `kibana.yml`.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Adjusted ReadonlyREST plugin UI styles for compatibility with Kibana 9.x.
<details>
<summary><strong>🧐Enhancement</strong> (ES) Username duplication check in the "users" section of ROR ES settings can <a href="https://docs.readonlyrest.com/elasticsearch#users_section_duplicate_usernames_detection">be optionally disabled</a>.</summary>

By default ReadonlyREST rejects duplicated usernames in the `users` section of its Elasticsearch settings; this check can now be optionally disabled. See the linked documentation for the corresponding setting.

</details>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Added support for [`readonlyrest.global_settings`](https://docs.readonlyrest.com/elasticsearch#global-settings) in Elasticsearch ROR settings.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Resolved an unhandled error when `logging.root.level` is set to `all` in `kibana.yml`.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fixed an issue with retrieving username and group information in AFDS OIDC.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fixed an issue with passing `x-ror-correlation-id` to the ReadonlyREST API request.

### (2025-03-12) What's new in **ROR 1.63.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) [CVE-2025-26791](https://www.cve.org/CVERecord?id=CVE-2025-26791), [CWE-772](https://cwe.mitre.org/data/definitions/772.html)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2024-57699](https://nvd.nist.gov/vuln/detail/CVE-2024-53990) [CVE-2025-25193](https://nvd.nist.gov/vuln/detail/CVE-2025-25193) [CVE-2025-24970](https://nvd.nist.gov/vuln/detail/CVE-2025-24970)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 9.0.1, 9.0.0, 9.0.0-rc1, 9.0.0-beta1, 8.18.1, 8.18.0, 8.17.6, 8.17.5, 8.17.4, 8.16.6 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 9.0.1, 9.0.0, 9.0.0-rc1, 9.0.0-beta1, 8.18.1, 8.18.0, 8.17.6, 8.17.5, 8.17.4, 8.16.6 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [Added `groups_not_any_of` and `groups_not_all_of` rules](https://forum.readonlyrest.com/t/support-kbn-ent-managing-forbidden-messages/2623)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [New unified and simplified syntax for groups rules](https://docs.readonlyrest.com/elasticsearch#groups-rules)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) For Kibana &gt;= 8.14.0: Added backward compatibility to hide the Dashboard app by declaring Analytics|Dashboard and Analytics|Dashboards in the `kibana.hide_apps` rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Added information about skipping patching confirmation prompt to the patching helper


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) [When Kibana is opened in multiple browser tabs, logging into Kibana in one tab automatically logs in all browser tabs]


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Don't terminate Kibana when disk reaches low watermark


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) For Kibana &gt;= 8.15.0: Added support for reporting data stream multitenancy


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Silenced "Error fetching fields for index pattern" toast messages due to forbidden response in Kibana Dashboard and Discover page


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) For Kibana &gt;= 8.17.0: Fixed Elasticsearch navigation header being visible when `kibana.hide_apps: [ "Elasticsearch" ]`


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [For Kibana &gt;= 8.5.0: Fixed Dev tools play buttons not being visible for RO users](https://forum.readonlyrest.com/t/ldap-multitenancy-with-no-group-name-to-index-name-relation/2742/8)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fixed an issue with hiding the dashboard app when using regular expressions in the kibana_hide_apps field


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Fixed various issues with restoring snapshot API


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Fixed data streams, index, and component templates being forbidden for RW users in stack management

### (2025-01-24) What's new in **ROR 1.62.0**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2024-53990">CVE-2024-53990</a></summary>

Fixes CVE-2024-53990: the bundled AsyncHttpClient library's automatically enabled cookie store could silently replace an explicitly set `Cookie` header with a same-named cookie, potentially leaking one user's session to another. Upgrading the affected dependency closes this authentication flaw.

</details>
<details>
<summary><strong>🚨Security Fix</strong> (KBN) <a href="https://www.cve.org/CVERecord?id=CVE-2024-21538">CVE-2024-21538</a>, <a href="https://www.cve.org/CVERecord?id=CVE-2024-47764">CVE-2024-47764</a>, <a href="https://www.cve.org/CVERecord?id=CVE-2024-52798">CVE-2024-52798</a></summary>

Patches three dependency vulnerabilities in the Kibana plugin: a Regular Expression Denial of Service (ReDoS) in `cross-spawn`, out-of-bounds characters in cookie name/path/domain handling in `cookie`, and a ReDoS in `path-to-regexp`. Updating removes these known attack vectors from the plugin's dependency tree.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) ReadonlyREST for Elasticsearch 6.7.x – 7.17.x now needs Java 11 or newer. Elasticsearch 6.x does not include a JDK, so set <code>JAVA_HOME</code> to Java 11. See <a href="https://docs.readonlyrest.com/elasticsearch#java-requirements">Java requirements</a>.</summary>

ReadonlyREST for Elasticsearch 6.7.x–7.17.x now requires Java 11 or newer (Elasticsearch 8.x requires Java 17). Because Elasticsearch 6.x doesn't bundle a JDK, set `JAVA_HOME` to a Java 11 installation before installing the plugin; Elasticsearch 7.0+ ships a compliant JDK in its `jdk/` directory.

</details>
<details>
<summary><strong>⚠️Warning</strong> (KBN) Updated <a href="https://forum.readonlyrest.com/t/restricting-access-to-some-spaces/2633/4"><code>readonlyrest_kbn: license: activationKeyRefreshInterval</code></a> - the maximum refresh interval is now set to 1 day.</summary>

The `readonlyrest_kbn: license: activationKeyRefreshInterval` setting is now capped, with a maximum refresh interval of 1 day. Adjust your configuration if you previously relied on a longer interval.

</details>
<details>
<summary><strong>🚀New</strong> (ES|KBN) Introduced support for <a href="https://www.elastic.co/observability/application-performance-monitoring">Elastic APM (Application Performance Monitoring)</a>.</summary>

ReadonlyREST now supports Elastic APM (Application Performance Monitoring), letting you send its performance and tracing data to an APM server for observability alongside your Elasticsearch and Kibana metrics.

</details>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.17.3, 8.17.2, 8.17.1, 8.16.5, 8.16.4, 8.16.3, 7.17.28 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.17.3, 8.17.2, 8.17.1, 8.16.5, 8.16.4, 8.16.3, 7.17.28 support
<details>
<summary><strong>🚀New</strong> (KBN) Added <a href="https://hub.docker.com/r/beshultd/kibana-readonlyrest">Kibana images with the preinstalled ReadonlyREST plugin for the arm64 platform</a> on Docker Hub.</summary>

Publishes Kibana Docker images with the ReadonlyREST plugin preinstalled for the arm64 platform on Docker Hub (`beshultd/kibana-readonlyrest`), which simplifies deployments on Apple silicon and ARM-based infrastructure.

</details>
<details>
<summary><strong>🚀New</strong> (ES) Added <a href="https://hub.docker.com/r/beshultd/elasticsearch-readonlyrest">Elasticsearch images with the preinstalled ReadonlyREST plugin for the arm64 platform</a> on Docker Hub.</summary>

Publishes Elasticsearch Docker images with the ReadonlyREST plugin preinstalled for the arm64 platform on Docker Hub (`beshultd/elasticsearch-readonlyrest`), which simplifies deployments on Apple silicon and ARM-based infrastructure.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://forum.readonlyrest.com/t/ror-1-57-3-es-8-13-2-double-usernames-allowed/2621/2">Introduced validation to prevent multiple username entries in the users section.</a></summary>

Adds configuration validation that rejects duplicate username entries in the `users` section, catching ambiguous definitions at startup instead of letting them pass unnoticed.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) <a href="https://forum.readonlyrest.com/t/restricting-access-to-some-spaces/2633/6">Resolved an issue with exit patching-based commands.</a></summary>

Fixes the `ror-tools` patching commands (`patch`, `verify`, `unpatch`), which completed their work but then hung without exiting and required a manual Ctrl-C. They now terminate cleanly.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Addressed a bug in Kibana 8.16.0 and later versions to hide the permissions tab in a space.</summary>

Fixes a regression in Kibana 8.16.0 and later that prevented the permissions tab from being hidden within a space, so it is now correctly hidden as intended.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Fixed a compatibility issue where OIDC and SAML didn't work in Kibana versions earlier than 7.11.0.</summary>

Fixes a compatibility issue that broke OIDC and SAML authentication on Kibana versions earlier than 7.11.0.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Ensured user settings are overridden only for the default space.</summary>

Restricts the user-settings override behavior to the default Kibana space only, so settings in other spaces are no longer affected.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Relaxed restrictions on snapshot restoration during index checks.</summary>

Relaxes the restrictions applied to snapshot restoration performed during index checks, avoiding unnecessary blocks on legitimate restore operations.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Resolved issue with Stack Monitoring access when <code>xpack.security.enabled: true</code> is configured.</summary>

Fixes an issue that blocked Stack Monitoring access when `xpack.security.enabled: true` is configured.

</details>

### (2024-11-20) What's new in **ROR 1.61.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [Data leak through the ESQL API](https://forum.readonlyrest.com/t/eql-requests-returns-data-even-though-they-aren-t-allowed/2679) (for ES &gt;= 8.11.0)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) [CVE-2024-21538](https://www.cve.org/CVERecord?id=CVE-2024-21538), [CVE-2024-47764](https://www.cve.org/CVERecord?id=CVE-2024-47764)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2024-47535](https://nvd.nist.gov/vuln/detail/CVE-2024-47535)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.17.0, 8.16.2, 8.16.1, 8.16.0, 8.15.5, 7.17.27, 7.17.26 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.17.0, 8.16.2, 8.16.1, 8.15.5, 7.17.27, 7.17.26 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) ESQL support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Elasticsearch red status shouldn't kill the Kibana process on initialization

### (2024-11-12) What's new in **ROR 1.61.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) [CVE-2024-47764](https://www.cve.org/CVERecord?id=CVE-2024-47764)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**⚠️Warning** (KBN) Acknowledgement needs to be accepted before a Kibana patching process. For scripts, you can [set a flag](https://docs.readonlyrest.com/kibana#patching-kibana) to automate a process (edited)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.15.4 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.16.0, 8.15.4 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) There is an option to define [a custom response for users in ACL block with the 'forbid' policy](https://docs.readonlyrest.com/elasticsearch#unauthorized-response-configuration)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Set-Cookie is not returned with KBN API response


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Reduce the amount of ReadonlyREST session updates


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Kibana plugin won't start until the connection with Elasticsearch is established


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) API and activation key tabs in the Security settings are visible only for the admin or unrestricted access users


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) detecting issues related to high disk watermark warning


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) License expiration info only for admin and unrestricted access users


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) index exclusion (dash) syntax support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Don't stop Kibana when correlationId is not available in the session


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Provide additional [SAML configuration options](https://docs.readonlyrest.com/kibana#usage-with-active-directory-federation-services) to handle Active Directory Federation Services (ADFS) properly


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) login page customization should be a PRO feature instead of an Enterprise


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Logging to file doesn't work for Kibana 8.x


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Snapshot Status API - forbidden response while checking the status of all snapshots of the given repository


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Snapshot API - misc issues for ES 6.x

### (2024-09-15) What's new in **ROR 1.60.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.15.3, 8.15.2, 7.17.25 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.15.3, 8.15.2, 7.17.25 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN|ES) [ECK support documentation](https://docs.readonlyrest.com/eck)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) configurable ROR YAML settings max size


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**⚠️Warning** (ES) The prompt for basic authorization is disabled by default. To keep the previous behavior, set `readonlyrest.prompt_for_basic_auth` to `true` in the ROR configuration


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) There is an option to define [client authentication methods](https://docs.readonlyrest.com/kibana#client-authentication-methods) in the `kibana.yml` via `readonlyrest_kbn.auth.<YOUR_OIDC_CONFIG>.tokenEndpointAuthMethod`, 'client_secret_post' or ''client_secret_basic'


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Stop Kibana when enabled features are not available


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) HTTP 400 (bad request) issue when there is a Nginx proxy server between es and Kibana


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fix for the problem with correctly hiding Management features `ROR Manage Kibana` defined in the readonlyrest.yml `kibana_hide_apps` property


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) ROR KBN docker image: passing ROR settings as ENVs fixes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Data stream backing indices access issue with the indices rule](https://forum.readonlyrest.com/t/requested-index-doesnt-exist/2573)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Fix for the problem with remote access to data stream aliases](https://forum.readonlyrest.com/t/requested-index-doesnt-exist/2573)

### (2024-08-01) What's new in **ROR 1.59.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.15.1, 8.15.0, 7.17.24, 7.17.23, 6.7.x support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.15.1, 8.15.0, 7.17.24, 7.17.23 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Replace a broken Alert and Connectors applications with the link to our [new tool](https://anaphora.it) for Reports and alerting for Kibana &gt; 8.6.0 (edited)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Handling reporting URL for report generation


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Embedding with inline JWT is a feature available only in ReadonlyREST PRO and Enterprise


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Patcher `UnsupportedOperationException` issue on Windows](https://forum.readonlyrest.com/t/ror-1-58-0-for-es8-14-3-windows-setup/2577)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) for the problem with `_async_search` on ES 8.14.x

### (2024-06-30) What's new in **ROR 1.58.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) [CVE-2022-39353](https://www.cve.org/CVERecord?id=CVE-2022-39353), [CVE-2020-7753](https://www.cve.org/CVERecord?id=CVE-2020-7753), [CVE-2022-37616](https://www.cve.org/CVERecord?id=CVE-2022-37616), [CVE-2024-29041](https://www.cve.org/CVERecord?id=CVE-2024-29041), [CVE-2022-0691](https://www.cve.org/CVERecord?id=CVE-2022-0691), [CVE-2021-3801](https://www.cve.org/CVERecord?id=CVE-2021-3801), [CVE-2022-25883](https://www.cve.org/CVERecord?id=CVE-2022-25883), [CVE-2022-0512](https://www.cve.org/CVERecord?id=CVE-2022-0512), [CVE-2022-0686](https://www.cve.org/CVERecord?id=CVE-2022-0686), [CVE-2022-0639](https://www.cve.org/CVERecord?id=CVE-2022-0639), [CVE-2022-25881](https://www.cve.org/CVERecord?id=CVE-2022-25881), [CVE-2023-0842](https://www.cve.org/CVERecord?id=CVE-2023-0842), [CVE-2017-16137](https://www.cve.org/CVERecord?id=CVE-2017-16137), [CVE-2022-33987](https://www.cve.org/CVERecord?id=CVE-2022-33987), [CVE-2022-23647](https://www.cve.org/CVERecord?id=CVE-2022-23647), [CVE-2022-36083](https://www.cve.org/CVERecord?id=CVE-2022-36083), [CVE-2024-28176](https://www.cve.org/CVERecord?id=CVE-2024-28176)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) [Kibana images with preinstalled ReadonlyREST plugin in Docker Hub](https://hub.docker.com/r/beshultd/kibana-readonlyrest)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.14.3, 8.14.2 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.14.3, 8.14.2 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) ["structured groups" feature](https://github.com/beshu-tech/readonlyrest-docs/blob/develop/details/structured-groups.md) (authorization rules group names and group IDs can be defined separately)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) New `readonlyrest_kbn.cookies.secure` and `readonlyrest_kbn.cookies.sameSite` cookie settings via kibana.yml


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) improved error logging on the creation of LDAP connectors


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Patcher - invalid state after patching detection improvements


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Impersonation and session probe logout issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [Problem with the number of replicas and index template, where the number of replicas was always set to 1. Now, the default value will be the same, as in the case of the Kibana index](https://forum.readonlyrest.com/t/0-replicas-for-single-node-clusters/2530)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fix problem with multi-tenancy features when xpack.security.enabled: true

### (2024-05-18) What's new in **ROR 1.57.3**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2024-34447](https://nvd.nist.gov/vuln/detail/CVE-2024-34447)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.14.1, 8.14.0, 7.17.22 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.14.1, 8.14.0, 7.17.22 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) The CSRF cookie name issue that caused the "Wrong credentials" error during login


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Automatic migration issue for Kibana &gt;= 8.8.0 that caused the "mapping set to strict, dynamic introduction of... error

### (2024-05-05) What's new in **ROR 1.57.2**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.13.4, 8.13.3, 7.17.21 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.13.4, 8.13.3, 7.17.21 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Kibana &lt;= 7.2.1 doesn't run


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Provides a way to migrate an existing session index to the new session


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Patching issue for Elasticsearch installed from packages](https://forum.readonlyrest.com/t/bootstrap-error-es/2574)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Patching issue for Elasticsearch OSS versions

### (2024-04-29) What's new in **ROR 1.57.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) configuration parsing regression: one group definition can be a string

### (2024-04-28) What's new in **ROR 1.57.0**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2024-29025">CVE-2024-29025</a></summary>

This vulnerability affects the Netty `HttpPostRequestDecoder`, which could be exploited to accumulate unlimited data from chunked POST requests containing many small fields, potentially leading to a denial of service. The fix addresses this by properly limiting the accumulated data in the decoder.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch#configuration-notes">LDAP Connector</a> feature: groups server-side filtering</summary>

The LDAP connector now supports filtering groups directly on the LDAP server side, reducing the amount of data transferred and improving performance when dealing with large directories.

</details>
<details>
<summary><strong>🚀New</strong> (ES) <a href="https://docs.readonlyrest.com/elasticsearch#configuration-notes">LDAP Connector</a> feature: skip user search option when user attribute is <code>cn</code></summary>

A new configuration option allows skipping the user search phase when the user attribute is set to `cn` (Common Name), streamlining authentication for LDAP setups where the bind DN directly matches the user's CN.

</details>
<details>
<summary><strong>⚠️Warning</strong> (KBN|ES) Internal API incompatibilities (to take advantage of rolling update capabilities, upgrade ROR ES first)</summary>

Due to internal API changes, it is recommended to upgrade the ROR Elasticsearch plugin first before upgrading the Kibana plugin. This order allows you to leverage rolling update capabilities and minimize downtime during the upgrade process.

</details>
<details>
<summary><strong>⚠️Warning</strong> (ES) Support for ES &lt; 6.8.0 was dropped</summary>

This release no longer supports Elasticsearch versions older than 6.8.0. Users running older versions should plan an upgrade to a supported Elasticsearch version before updating ROR.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) User settings available for all access type users</summary>

User settings in the Kibana plugin are now accessible to all user access types, not just administrators, giving end users more control over their experience.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Add option to change the Default Route and Time zone in User settings</summary>

Users can now configure their default landing page (route) and time zone directly from the user settings interface in Kibana, improving personalization.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Provide correlation ID to Kibana logs</summary>

A correlation ID is now included in Kibana logs, making it easier to trace requests across the system and troubleshoot issues by correlating log entries.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Rich, context-based debug logging in the LDAP connector and LDAP-related rules</summary>

Debug logging has been significantly improved for the LDAP connector and related authentication/authorization rules, providing more detailed and contextual information to help administrators diagnose LDAP integration issues.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) Additional <a href="https://docs.readonlyrest.com/elasticsearch#configuring-an-acl-with-filter-fields-rules-when-using-kibana">validations</a>: <code>kibana</code> rule should not be used with some other rules in the same block</summary>

New configuration validations have been added to warn when the `kibana` rule is combined with incompatible rules (such as `fields` or `filter`) in the same ACL block, helping prevent misconfigurations that could lead to unexpected behavior.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Sometimes reports are not generated correctly for Kibana &lt; 8.0.0 and the "Max attempt reached" error appears</summary>

A bug causing report generation failures in Kibana versions prior to 8.0.0 has been fixed. The issue previously resulted in a "Max attempt reached" error, preventing successful report creation.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Adjust interactive API swagger dark mode colors</summary>

The color scheme for the interactive Swagger API documentation in dark mode has been adjusted to improve readability and visual consistency.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) CSRF problem when multiple ECK Kibana instances</summary>

A Cross-Site Request Forgery (CSRF) issue that occurred when running multiple Kibana instances managed by ECK (Elastic Cloud on Kubernetes) has been resolved, ensuring secure communication between instances.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Plugin doesn't run for a version Kibana &lt; 7.11.0 when the OIDC proxy is enabled</summary>

A compatibility issue has been fixed where the ROR Kibana plugin would fail to start on Kibana versions older than 7.11.0 when an OIDC proxy was enabled.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Session probe should log out the user when empty metadata was returned from ES ROR</summary>

The session probe now properly logs out the user when the Elasticsearch ROR plugin returns empty metadata, preventing stale or invalid sessions from persisting.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Misc issues when <code>xpack.security.enabled: true</code> is set</summary>

Various miscellaneous issues that occurred when X-Pack security was enabled alongside ReadonlyREST have been resolved, improving interoperability between the two security layers.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Patched files permission issue</summary>

A file permission issue affecting patched Elasticsearch files has been fixed, ensuring that the patching process correctly sets the appropriate permissions for all modified files.

</details>

### (2024-03-15) What's new in **ROR 1.56.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Provide a way to switch light/dark mode per user


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.13.2, 8.13.1, 8.13.0, 7.17.20, 7.17.19 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.13.2, 8.13.1, 8.13.0, 7.17.20, 7.17.19 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**⚠️Warning** (ES) [for ES &gt; 6.5 patching is required since this version of ROR](https://docs.readonlyrest.com/elasticsearch#id-5.-patch-elasticsearch)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) The activation key will be revalidated in the interval


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide a way to define Activation key [retrieval mode](https://docs.readonlyrest.com/v/develop/universal-builds#change-activation-key-retrieval-mode-via-kibana.yml)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Sometimes reports are not generated correctly for Kibana &gt;= 8.0.0 and "Max attempt reached" error  appears


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) The OIDC scope configuration property was not applied and the default configuration was used instead.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) The OIDC proxy parameter was not handled properly in case of HTTPs connection over HTTP proxy server


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Missing information when Kibana is not patched


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Repositories and Snapshots handling by ES coordinating nodes](https://forum.readonlyrest.com/t/snapshot-status-cannot-modify-incoming-request/2471)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Internode SSL `certificate_verification: true` was causing problems with nodes discovery](https://forum.readonlyrest.com/t/upgrade-elasticsearch-8-2-to-8-x-leads-to-ssl-problems/2480)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Missing `x-elastic-product` header in the response when `fields` and `filter` rules were used


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Proper `forbid` policy handling during processing ROR login request


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) `application/nd-json` media type handling (in case of ES `7.x` versions)

### (2024-01-29) What's new in **ROR 1.55.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2023-51074](https://nvd.nist.gov/vuln/detail/CVE-2023-51074)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.12.2 ,8.12.1, 7.17.18, 7.17.17 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.12.2, 8.12.1, 7.17.18 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [Elasticsearch images with preinstalled ReadonlyREST plugin in Docker Hub](https://hub.docker.com/r/beshultd/elasticsearch-readonlyrest)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Optional `readonlyrest_kbn.auth.oidc_kc.proxyURL` kibana.yml configuration for the OIDC connection which allows declaring your proxy URL


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Upon successful activation and edition changes all sessions are cleared and users are logged out


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Saved objects are not visible for the users on Kibana &gt;= 8.8.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [LDAP nested group IDs are properly escaped](https://forum.readonlyrest.com/t/support-kbn-ent-ldap-and-parentheses/2466)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Logout when a user with restricted `kibana.access` tried to see a restoration status of snapshots in Kibana

### (2023-12-17) What's new in **ROR 1.54.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [Scroll API: protected data could leak when the `fields` rule was used with `fls_engine` set to `es` or `es_with_lucene`](https://forum.readonlyrest.com/t/field-rule-not-working-when-exceeding-a-certain-no-of-docs/2415/7)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.12.0, 8.11.4 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.12.0, 8.11.4, 7.17.17 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide automatic [cleaning of stale sessions](https://docs.readonlyrest.com/kibana#automatic-session-cleanup)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide automatic cleaning of stale CSRF cookies


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Adjust the ROR API POST license endpoint body to the contract to respect the `license` body parameter instead of a `token`


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) `CorelationId`` is changed on every session refresh


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) ["missing authorization info" problem in some situations when `xpack.security.enabled` was configured to be `true`](https://forum.readonlyrest.com/t/diana-eck/2298/75)

### (2023-11-20) What's new in **ROR 1.53.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2023-4586](https://nvd.nist.gov/vuln/detail/CVE-2023-4586), [CVE-2023-5072](https://nvd.nist.gov/vuln/detail/CVE-2023-5072)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.11.3, 8.11.2, 8.11.1, 8.11.0, 7.17.16 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.11.3, 8.11.2, 8.11.1, 8.11.0, 7.17.16 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide Activate license endpoint to the ReadonlyREST API


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) [when the `kibana` rule and the `indices` rule are defined in the same block](https://github.com/beshu-tech/readonlyrest-docs/blob/master/elasticsearch.md#index), there is no need to explicitly allow kibana-related indices


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) problem with reports generation when `kibana.index` in kibana.yml is used


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) crash loop during license service initialization


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) problem with logging in in KBN 7.17.13 (and above) and 8.10.4 (and above) when deployed using ECK


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [problem with multi-tenancy and ECK](https://forum.readonlyrest.com/t/multi-tanancy-issue/2427)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) problem with forbidden `/_create/config` response on Login to the Kibana


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [patching fix, when a non-default ES path is used (e.g. on K8s)](https://forum.readonlyrest.com/t/getting-java-lang-illegalargumentexception-when-initializing-ror-in-es-8-10-4/2441)

### (2023-10-09) What's new in **ROR 1.52.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2023-4586](https://access.redhat.com/security/cve/cve-2023-4586)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.10.4, 8.10.3, 7.17.15, 7.17.14 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.10.4, 8.10.3, 7.17.15, 7.17.14 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [New `token_authentication` rule](https://docs.readonlyrest.com/elasticsearch#token_authentication)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Permanently hide Kibana|ES features that are impossible to support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) [License expiration reminder](https://forum.readonlyrest.com/t/license-expiration-reminder/2417)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Make `kibana.index` setting from kibana.yml an invalid property for an Enterprise user


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Issue with not adding `elasticsearch.customHeaders` setting from kibana.yml to ROR requests


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Logout after opening Stack management Upgrading assistant


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Problem with logging in of two users in two tabs when two Kibana instances are used


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Problem with logging in when multi-tenancy is enabled and the `indices` rule is defined in the ROR settings

### (2023-09-25) What's new in **ROR 1.51.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [`fields` rule didn't work well in the case of ES 7.10.0 and later and more than 10 documents in the response](https://forum.readonlyrest.com/t/field-rule-not-working-when-exceeding-a-certain-no-of-docs/2415)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) issue with Observability Overview-based applications hiding


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Correct `kibana.index` handling for KBN &gt;= 7.9.0 when multi-tenancy is disabled or unavailable


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Unrestricted Kibana Access on the tenancy switch when a selected tenant is not available anymore


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Unhandled error during login when `multiTenancyEnabled: false`


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) LDAP connectivity improvements

### (2023-09-10) What's new in **ROR 1.51.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) the issue with [api_only](https://docs.readonlyrest.com/elasticsearch#kibana-related-rules) access level user and accessing via Kibana UI


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.10.2, 8.10.1, 8.9.2, 7.17.13 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.10.2, 8.10.1, 8.10.0, 8.9.2, 7.17.13 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [Dynamic variables transformation support](https://docs.readonlyrest.com/elasticsearch#variables-functions)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Expose interactive Swagger as a new Security settings tab


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide detailed information about the invalid activation key


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) additional `hide_apps` validation in the `kibana` rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) the issue with the persistence of an activation key provided via UI when `readonlyrest_kbn.cookiePass` was not provided. The [readonlyrest_kbn.cookiePass](https://docs.readonlyrest.com/kibana#configuring-kibana) is required `kibana.yml` property


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) issues for Kibana versions between 7.9.0 and 7.10.2, related to the activation key, Spaces, and readonlyREST menu crash


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) The issue with a logout from Kibana when the link to the Kibana is open from a third-party application like `Gmail`


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [getting data streams when not full names of backing indices are declared in the `indices` rule](https://forum.readonlyrest.com/t/forbidden-for-creating-component-templates/2372/7)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) stack-management screen fix in case of `xpack.security.enabled: true`

### (2023-07-25) What's new in **ROR 1.50.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN/ES) ECK support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.9.1, 8.9.0, 7.17.12 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.9.1, 8.9.0, 7.17.12 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Introduce the new ReadonlyREST API


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Remove application item info from URL on the tenant switch to avoid a 404 not found message


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide Reordering available tenancies for proxy auth authentication


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide information about granted/rejected log-in users to debug logs

### (2023-06-27) What's new in **ROR 1.49.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2023-2976](https://nvd.nist.gov/vuln/detail/CVE-2023-2976)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2023-34462](https://github.com/advisories/GHSA-6mjq-h674-j845)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.8.2, 8.8.1, 8.8.0, 7.17.11 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.8.2, 7.17.11 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [LDAP nested groups support](https://docs.readonlyrest.com/elasticsearch#ldap-connector)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) [Allow setting default tenancy via `/login?defaultGroup` query param. To be used with "Custom Middleware" feature for reordering available tenancies in the ROR menu](https://docs.readonlyrest.com/examples/custom-middleware/reordering-available-tenancies)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Fix for ES warnings in logs about custom action names (ROR internal actions)](https://forum.readonlyrest.com/t/invalid-action-name-cluster-ror-audit-event-put/2186)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [kibana access `rw` and `admin` should allow to manage component templates](https://forum.readonlyrest.com/t/forbidden-for-creating-component-templates/2372)

### (2023-05-28) What's new in **ROR 1.49.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.8.1 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Handle `elasticsearch.serviceAccountSupport` configuration property


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide a way to Hidden apps Stack management items hiding


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide an automated migration of tenancy indices on major Kibana version upgrade


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) external group ID patterns support in the external to local groups mapping


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) the issue with the replica number being set to 0 on tenant index creation


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) users won't log out from Kibana on the 500 status error


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) the issue with Kibana keystore not being read by the Kibana plugin


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN &lt; 7.9.0) logging issue when two Kibanas are handled by one browser at the same time


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) resolving ENVs to YAML number in ROR settings

### (2023-04-15) What's new in **ROR 1.48.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2022-45688](https://nvd.nist.gov/vuln/detail/CVE-2022-45688)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.7.1, 7.17.10 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.8.0, 8.7.1, 7.17.10 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN/ES) [Introducing "Custom Middleware" functionality](https://docs.readonlyrest.com/kibana#custom-middleware)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN/ES) [`allowed_api_paths` support in the `kibana` ACL rule](https://docs.readonlyrest.com/elasticsearch#kibana-related-rules)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Add CSRF protection in the login form


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Restore deprecated "kibana.index" support for Kibana &gt; 8.x


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [all Kibana-related rules are gathered in one, new `kibana` ACL rule](https://docs.readonlyrest.com/elasticsearch#kibana-related-rules)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [audit supports a new output type: `log`](https://docs.readonlyrest.com/elasticsearch/audit)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Provide a way to disable multi-tenancy in ROR Enterprise


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Realign index templates behaviour to the old platform


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Error logs when SAML obtains an unusable username from the assertion


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Test configuration warnings improvement


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) [Added support to override default response code for not started ROR](https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin/issues/794)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Security card not hidden by default


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Hidden apps regex with two "or" operators don't hide all kibana apps


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fix Alerting Rules resulting in logout issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fix audit dashboard


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Stop handling 500 error from `api/lens/existing_fields`


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fix lens app


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN &lt; 7.9.x) using a custom kibana index in cooperation with ROR Free

### (2023-02-13) What's new in **ROR 1.47.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) "/" endpoint was not protected for ES 8.x


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) "/_cat" endpoint was not protected for all ES versions


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.7.0, 8.6.2 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.7.0, 8.6.2 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [the `data_streams` rule](https://docs.readonlyrest.com/v/develop/elasticsearch#data_streams)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) optimisation in hidden apps feature


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Opening index management mappings tab forces logout


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Fix dark mode in the ROR menu


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) YAML editor updates and fixes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Data streams support in the `indices` rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) NPE when `_search` with aggregations (script) and the `fields` rule were used together

### (2023-01-02) What's new in **ROR 1.46.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2022-1471](https://nvd.nist.gov/vuln/detail/CVE-2022-1471), [CVE-2022-41915](https://nvd.nist.gov/vuln/detail/CVE-2022-41915), [CVE-2022-36944](https://nvd.nist.gov/vuln/detail/CVE-2022-36944) in [audit Scala 2.13 jar](https://mvnrepository.com/artifact/tech.beshu.ror/audit)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.6.1, 8.6.0, 7.17.9 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.6.1, 8.6.0, 7.17.9 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Activation key management UI


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Less verbose logging in info mode


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) "Stack management" kibana compatibility


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Test settings pop up won't show


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) hide apps behaviour when "Management" is hidden


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Data view with a ":" symbol forces logout from a kibana


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Session probe causes constant refresh when no `kibana_access` defined


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) large report generation using data from a remote cluster with enabled x-pack security

### (2022-12-05) What's new in **ROR 1.45.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.5.3, 7.17.8 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.5.3, 7.17.8 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) ROR KBN patching script

### (2022-11-29) What's new in **ROR 1.45.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2022-42003](https://nvd.nist.gov/vuln/detail/CVE-2022-42003), [CVE-2022-45146](https://nvd.nist.gov/vuln/detail/CVE-2022-45146)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Activation Key API: read AK from ROR_ACTIVATION_KEY.txt


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Activation Key API: submit AK via POST /pkp/license (Basic auth)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Inject CSS/JS files in login page


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Add user metadata to &lt;body&gt; for extra UI customization


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Added groups_and mode to [groups_provider_authorization](https://docs.readonlyrest.com/elasticsearch#groups_provider_authorization) rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) all authorization rules support wildcards in group IDs


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) connections in the LDAP pool should not be closed unnecessarily


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Deterministic reporting index detection


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Move free type impersonation to the local users area


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) don't logout when initial JWT token expires


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Direct Kibana API requests not aware of kibana_index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) RO and RO_strict kibana accesses


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [when `fls_engine: es` is configured and `fields` rule is used, aggregations should be available only for allowed fields](https://forum.readonlyrest.com/t/field-level-security-and-aggregations/2133)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Data streams creation issue fix](https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin/issues/829)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Unknown structure of index settings issue fix


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) resolving index names with wildcards should take into consideration the current index state and request indices options

### (2022-10-09) What's new in **ROR 1.44.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2022-25857](https://nvd.nist.gov/vuln/detail/CVE-2022-25857)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.5.2, 8.5.1, 8.5.0, 7.17.7 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.5.2, 8.5.1, 8.5.0, 7.17.7 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) **plugin packages are now [universal](https://docs.readonlyrest.com/universal-builds)**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) **Manage your activation keys through the [customer portal](https://readonlyrest.com/customer)**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Added support for certificates in PEM format


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) SAML groups list duplication made header size exceed limits


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) kibana_access: admin has now privileges to manage a Kibana cluster


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) added distributed and persistent Test Settings &amp; Auth Mocks configuration for the Impersonation Feature


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) handling high load when LDAP rules are used


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) `client_authentication` settings in internode SSL configuration


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) `acl:available_groups` dynamic variable can be used in a single value context


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) SNI handling (internode SSL)

### (2022-08-22) What's new in **ROR 1.43.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 8.4.3, 8.4.2, 8.4.1, 8.4.0, 7.17.6 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 8.4.3, 8.4.2, 8.4.1, 8.4.0, 7.17.6 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) `kibana_custom_js_inject_file` feature


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [`ror-tools` fix for Windows OS (patching ES 3.x issue)](https://forum.readonlyrest.com/t/ror-plugin-for-es-8-x-patch-error/2115)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) resolving indices in the remote x-pack cluster


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN|PRO) ROR menu title wraps when version text is too short (cosmetic)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) infinite loading when kibana_access not defined for user


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) transient error with randomly choosing off range bind port on localhost


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) 404 on login when `xpack.spaces.enabled: false`

### (2022-07-25) What's new in **ROR 1.42.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN|ES) 8.3.3, 8.3.2, 8.3.1, 8.3.0, 7.15.5 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Search box in tenancy switcher (when #tenancies &gt; 5)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) added configuration warnings in the Impersonation Feature


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Logout didn't delete the SAML session on the IdP


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) 5xx errors from Elasticsearch break Kibana users' session unrecoverably


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) ROR node cooperation with X-pack nodes

### (2022-06-21) What's new in **ROR 1.41.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Added `groups_and` mode to [`ror_kbn_auth`](https://docs.readonlyrest.com/elasticsearch#ror_kbn_auth) and [`jwt_auth`](https://docs.readonlyrest.com/elasticsearch#jwt_auth) rules


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Prevent native credentials dialogue to appear in Kibana when ES responds 401


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Logging in after logout shows the same page you last visited


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) x-ror-correlation-id header lets you audit a whole Kibana session


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES|KBN) tenancy selector didn't work well with `jwt_auth` and `ror_kbn_auth` rules


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Support for special characters in tenancy names


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) OIDC logout flow redirecting to bad request error


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) OIDC connector not working in Kibana &lt; 7.12.0

### (2022-05-24) What's new in **ROR 1.40.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2022-25647](https://nvd.nist.gov/vuln/detail/CVE-2022-25647) &amp; [CVE-2022-24823](https://nvd.nist.gov/vuln/detail/CVE-2022-24823) &amp; [CVE-2020-13956](https://nvd.nist.gov/vuln/detail/CVE-2020-13956) &amp; [CVE-2020-36518](https://nvd.nist.gov/vuln/detail/CVE-2020-36518) &amp;  [CVE-2020-13956](https://nvd.nist.gov/vuln/detail/CVE-2020-13956) &amp; [CVE-2020-36518](https://nvd.nist.gov/vuln/detail/CVE-2020-36518)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) "Security" app not entirely hidden in 8.2.x


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 8.2.3, 8.2.2, 8.2.1, 7.17.4


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) New Support for 8.2.2 8.2.1, 7.17.4


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES &amp; KBN) [The Impersonation feature](https://docs.readonlyrest.com/kibana#impersonation)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [FIPS compliant SSL mode](https://docs.readonlyrest.com/elasticsearch/fips)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) SAML cert is now required


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) moved OIDC to better library


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) OIDC jwksURL is now required


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) `indices: ["1"]` interpreted as integer and fails to parse


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) /login?jwt=xxx authorization now works again


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) OIDC/SAML assertion claims were not forwarded to ES


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) include whitelisted headers while logging


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) basepath handling fixes (too many redirects)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Make ROR default space the actual default one


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) OIDC connection error

### (2022-03-19) What's new in **ROR 1.39.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) XSS sanitize path requested


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2020-36518](https://nvd.nist.gov/vuln/detail/CVE-2020-36518) &amp; [CVE-2022-21653](https://nvd.nist.gov/vuln/detail/CVE-2022-21653)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) New Support for 8.2.0 8.1.3, 8.1.2, 8.1.1, 8.1.0, 8.0.0, 8.0.1, 7.17.3, 7.17.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 8.2.0, 8.1.3, 8.1.2, 8.1.1, 8.1.0, 8.0.0, 8.0.1 ([required additional patching step](https://docs.readonlyrest.com/elasticsearch#3.-patch-es))


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.17.3, 7.17.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [New `groups_and` ACL rule](https://docs.readonlyrest.com/elasticsearch#groups_and)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Stop inlining whitelisted headers into Authorization header


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Log additional errors and info related to HA


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Misc internal dependencies upgrades


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Mandatory elasticsearch credentials in kibana.yml


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [Reporting page redirect on refresh when kibana_hide_apps: ["Stack Management"]](https://forum.readonlyrest.com/t/when-hiding-stack-management-a-redirect-appears-with-report/2088)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) whitelistedPaths: log errors when 404 occurs


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [Issue uploading large payload](https://forum.readonlyrest.com/t/issue-uploading-large-payload/2091)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) `elasticsearch.requestHeadersWhitelist` should be case insensitive


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Issue with handling data streams by `indices` rule](https://forum.readonlyrest.com/t/ror-1-37-0-indices-rule-and-alias-within-kibana/2078)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) X-Pack SSL nodes cooperation with ROR SSL nodes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) _msearch issue when filter rules was used in matched block

### (2022-01-17) What's new in **ROR 1.38.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.17.0, 7.17.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) New Support for 7.17.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [Configuration for custom audit cluster](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.38.x/elasticsearch.md#custom-audit-cluster)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Separate "audit" section for all audit settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Editor rendering issue with kibana basePath enabled

### (2021-12-14) What's new in **ROR 1.37.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2021-43797](https://nvd.nist.gov/vuln/detail/CVE-2021-43797)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.16.3, 7.16.2, 6.8.23, 6.8.22


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) New Support for 7.16.3, 7.16.2, 7.16.1, 7.16.10, 6.8.23, 6.8.22, 6.8.21


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) fields rule handling in the context of x-Pack SQL requests


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) filter rule handling in the context of x-Pack SQL requests


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) POST / bulk cause an 400 error in devtools console


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) More robust Kibana patcher + better logs messages

### (2021-11-21) What's new in **ROR 1.36.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.16.1, 7.16.0, 6.8.21


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Support Kibana 7.15.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [Added support for setting up cluster containing ES with ROR (with disabled XPack security) and ES with XPack security enabled](https://forum.readonlyrest.com/t/ssl-internode-with-elk-cluster/1916)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) kibana_hide_apps: [ror|kibana] to remove kibana mgmt button


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [/_snapshot/_status should return only running snapshots](https://github.com/sscarduzio/elasticsearch-readonlyrest-plugin/issues/756)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Adding policy to index template bug](https://forum.readonlyrest.com/t/forbidden-by-readonlyrest-es-plugin-with-add-policy-to-index-template-action-in-kibana/1969)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Index management tabs result in "forbidden" error


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [corrupted patch file for Kibana 7.9.x](https://forum.readonlyrest.com/t/ror-1-35-1-kibana-7-9-3-unable-to-patch/2018)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [YAML editor not working in air-gapped environments](https://forum.readonlyrest.com/t/readonlyrest-security-settings-editor-loading/2014/5)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [Devtools not working](https://forum.readonlyrest.com/t/kibana-devtools-error-does-not-support-having-a-body/2027)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) [Monitoring not working in multi-tenancy](https://forum.readonlyrest.com/t/kibana-alerting-not-working-with-readonlyrest/1986)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Regression in Kibana &lt; 6.8.x front end crash


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Kibana &lt; 7.8.x prevent navigation to hidden apps from home links


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Kibana &lt; 7.8.x implicitly hide kibana:dashboard when kibana:dashboards is hidden (and viceversa)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Kibana &lt; 7.8.x broken `clearSessionOnEvents: [tenancyHop]`

### (2021-10-17) What's new in **ROR 1.35.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2021-21409](https://nvd.nist.gov/vuln/detail/CVE-2021-21409) &amp; [CVE-2021-27568](https://nvd.nist.gov/vuln/detail/CVE-2021-27568)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Support Kibana 7.15.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.15.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Support "server.ssl.supportedProtocols" settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Support "server.ssl.cipherSuites"


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Always honor SSL cipher order


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Don'thide "Add/Remove field as column" in Discover app for RO users


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) More alerting fixes (only for main tenancy)

### (2021-10-12) What's new in **ROR 1.35.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Support Kibana 7.15.0, 7.14.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.15.1, 6.8.19, 6.8.20


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) [local-&gt;external groups detailed mapping for groups rule](https://github.com/beshu-tech/readonlyrest-docs/blob/master/details/groups-rule-mapping.md)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) when ROR is starting any request is going to end up with HTTP 403 response, instead of HTTP 503


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) "server.basePath" kibana option implementation


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Support full regex in kibana_hidden_apps rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Crash if Kibana is not patched


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Honour kibana setting "logging.dest"


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Confirm before overwriting audit log dashboard


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) verbosity: error fix in case of ROR KBN login request


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Make alerting work on primary tenancy


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) OIDC fix sameSite / secure cookie options


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Login form is stretched when long error


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Login form is stretched when long error


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN-PRO) [Don't send x-ror-currentgroup in PRO](https://forum.readonlyrest.com/t/upgrading-6-7-w-1-18-to-7-14-w-1-33-ldap-from-ms-active-directory-no-longer-understands-multiple-ad-group-memberships/1973/6)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Resolve browser console errors on a popover close

### (2021-09-24) What's new in **ROR 1.34.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.15.0, 7.14.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) VS Code style YAML editor


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Skip rendering hidden app groups entirely


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Redesigned ROR Menu


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Dark theme awareness


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Broken Kibana Spaces


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Support Kibana's undocumented "server.ssl.*" settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) cookiePass config parsing broke load balancing

### (2021-08-14) What's new in **ROR 1.33.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New Support for 7.14.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Error in patching for 7.14.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) clearSessionOnEvents now works as expected


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) login form font loads correctly

### (2021-08-09) What's new in **ROR 1.33.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) xml-crypto dependency update


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) New Support for 7.14.0, 6.8.18


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Parse credentials in /api/* requests, no need for valid cookie. Supersedes whitelistedPaths


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Caching issues switching tenancies with dark/light theme


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Newly created Space shows in all tenancies when using default kibana index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN &lt; 7.9.x) nextUrl works again with SAML and OIDC

### (2021-07-25) What's new in **ROR 1.32.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [Apache Commons Codec vulnerability](https://forum.readonlyrest.com/t/security-vulnerability-for-common-codec-1-10/1906)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) upgraded dependencies due to security fixes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) disable x-powered-by to avoid fingerprinting


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Support for ES 7.14.0 &amp; 6.8.18


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Support for Kibana 7.13.x series


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) honor configurations coming from ENV and CLI options


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) when metadata has no username, login must be denied


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) audit tab ported to new platform


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) improved ES resources cleaning when ROR returns FORBIDDEN response


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN &lt; 7.9.x) auto clean-up dangling SAML/OIDC cookies


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [incomplete response for request GET */_alias](https://forum.readonlyrest.com/t/ror-return-incomplete-response-for-request-get-alias/1872)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) not allowed aliases should not present in a response for a Get Index API request


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) fix dev-tools and import saved object not working


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) honor `requestHeadersWhitelist` in user metadata request (login)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN &lt; 7.9.x) do not crash on invalid metadata

### (2021-06-29) What's new in **ROR 1.31.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) prevent direct navigation to hidden apps


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.13.4, 7.13.3, 7.13.2, 6.8.17 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) new minimal Kibana Management menu when "Management" app is hidden


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) logout active Kibana session if key metadata/permissions change in ACL


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) better port number validation


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) improved cluster indices handling


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [Kibana access rule regression fix](https://forum.readonlyrest.com/t/es7-11-2-1-30-0-enterprise-two-contexts-rw-ro-issue/1855)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) search template API handling with `filter` and `fields` rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) multi-tenancy issue when groups_provider_authorization is used


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) `x_forwarded_for` rule: wrong handling of / request


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Issue with handling ResizeRequest which made it unable to upgrade Kibana to version 7.12.0+


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) some Kibana requests arrive to ES without credentials


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) inconsistent read after write in session storage lead to issues with round robin load balancing


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) bad multipart POST handling leads to saved object import errors

### (2021-05-26) What's new in **ROR 1.30.1**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2021-27568">CVE-2021-27568</a></summary>

This release addresses CVE-2021-27568, a vulnerability in the json-smart library (used by Elasticsearch) where an uncaught exception (e.g., NumberFormatException) could cause crashes or potentially expose sensitive information. ROR users are advised to update to mitigate this risk.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 7.13.0, 7.13.1 support</summary>

ReadonlyREST now supports Elasticsearch versions 7.13.0 and 7.13.1, ensuring compatibility with the latest features and improvements in those releases.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Regression in multi-tenancy handling</summary>

A regression introduced in a previous release that affected multi-tenancy behavior has been resolved. Multi-tenant configurations should now work as expected without unintended access restrictions or errors.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) Proper handling of _snapshot/_status endpoint</summary>

Fixed an issue where the `_snapshot/_status` endpoint was not being handled correctly by the security plugin. This ensures that snapshot status requests are properly authorized and processed.

</details>

### (2021-05-16) What's new in **ROR 1.30.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 7.12.x compatibility


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [LDAP connector circuit breaker](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.30.x/elasticsearch.md#circuit-breaker)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) [Username with wildcard support in users section](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.30.x/elasticsearch.md#groups) and [groups mapping](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.30.x/elasticsearch.md#group-mapping)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN &lt; 7.9.x) OIDC errors visibility


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN &lt; 7.9.x) Smarter session probe algorithm


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN &gt;= 7.9.x) [Load CertificateAuthorities as an array if not specified as an array](https://forum.readonlyrest.com/t/kibana-crash-at-startup-with-the-new-7-10-2-version/1840)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN &lt; 7.9.x) Don't hide visualizations list search box in RO mode

### (2021-04-09) What's new in **ROR 1.29.0**
<details>
<summary><strong>🚨Security Fix</strong> (ES) Security Fix (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2021-21409">CVE-2021-21409</a></summary>

This release addresses CVE-2021-21409, a Netty vulnerability (versions before 4.1.61.Final) that allows HTTP request smuggling via improper validation of the content-length header when a single Http2HeaderFrame with endStream set to true is used. The ROR plugin has been updated to use a patched version of Netty, eliminating the risk.

</details>
<details>
<summary><strong>🚀New</strong> (KBN) support 7.9.0, 7.9.1, 7.10.0, 7.10.1, 7.10.2, 7.11.0, 7.11.1, 7.11.2 (<a href="https://beta.readonlyrest.com/">with ROR new platform</a>)</summary>

ReadonlyREST now supports Kibana versions 7.9.0 through 7.11.2, powered by the new ROR platform. This expands compatibility for teams running older Kibana instances who still need enterprise-grade security for their Elasticsearch stack.

</details>
<details>
<summary><strong>🚀New</strong> (ES) 7.12.1 support</summary>

ReadonlyREST now supports Elasticsearch 7.12.1, ensuring users on this version can benefit from the plugin's fine-grained access control, field- and document-level security, and YAML-based rule configuration.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) logout if the credentials/metadata of the current user change in the ACL</summary>

Kibana sessions are now automatically terminated when the authenticated user's credentials or metadata are modified in the ACL configuration. This prevents stale sessions from persisting after access rights have been updated, improving security and ensuring that policy changes take effect immediately.

</details>

### (2021-04-01) What's new in **ROR 1.28.2**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2021-21295">CVE-2021-21295</a></summary>

This release addresses CVE-2021-21295, an HTTP request smuggling vulnerability in Netty's `netty-codec-http2` module (versions before 4.1.60.Final). The flaw occurs when an HTTP/2 request containing a `Content-Length` header is converted to HTTP/1.1 objects and proxied to a remote peer, potentially allowing an attacker to smuggle requests within the body. The underlying Netty dependency has been updated to the patched version to mitigate this risk.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) prevent SAML/OIDC initiated Kibana sessions from expiring after <code>session_timeout_minutes</code> despite continued interaction</summary>

Fixed a bug where Kibana sessions authenticated via SAML or OIDC would expire after the configured `session_timeout_minutes` even when the user was actively interacting with the application. The session timeout now properly resets on user activity, ensuring that active users are not unexpectedly logged out.

</details>

### (2021-03-24) What's new in **ROR 1.28.1**
<details>
<summary><strong>🐞Fix</strong> (ES) Getting index templates issue when no <code>indices</code> rule was used in matched block</summary>

Fixed an issue where retrieving index templates would fail when a matched block in the ROR configuration did not include an `indices` rule. This ensures that index template operations work correctly even in configurations where access control is defined without explicit index-level restrictions.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/cannot-put-index-template-template-1/1681/25">NPE on getting template aliases</a></summary>

Resolved a NullPointerException that occurred when fetching template aliases in Elasticsearch. This fix addresses the issue reported by users who were unable to perform `PUT _index_template/template_1` operations due to the NPE, restoring proper handling of index template aliases in secured clusters.

</details>

### (2021-03-14) What's new in **ROR 1.28.0**
<details>
<summary><strong>🚀New</strong> (ES) 7.12.0, 7.11.2 support</summary>

ReadonlyREST now supports Elasticsearch versions 7.12.0 and 7.11.2, ensuring compatibility with the latest Elasticsearch releases in the 7.x line.

</details>
<details>
<summary><strong>🚀New</strong> (ES) full <a href="https://www.elastic.co/guide/en/elasticsearch/reference/7.9/index-templates.html">Index and Component Templates API</a> support</summary>

ReadonlyREST now fully supports Elasticsearch's composable index templates and component templates API (introduced in ES 7.8). This allows administrators to define fine-grained access control rules for both index templates (which configure indices/data streams upon creation) and component templates (reusable building blocks for mappings, settings, and aliases), ensuring security policies extend to template management operations.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (ES) <a href="https://forum.readonlyrest.com/t/ldap-based-user-authentication/1667">Username case sensitivity settings</a></summary>

Added a configurable flag to handle username case sensitivity in authentication backends like LDAP. When enabled, this setting allows case-insensitive username matching — useful when the LDAP server treats usernames case-insensitively but the ROR configuration requires an exact case match. Administrators can now apply string transformations (e.g., toLower, toUpper) to usernames during authentication.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/kibana-plugin-software-licensing-and-expiration/1808/5">Kibana logout event storing fix</a></summary>

Fixed an issue where Kibana logout events were not being properly stored or handled, which could interfere with session tracking and audit logging. This ensures that logout actions are correctly recorded and processed.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://forum.readonlyrest.com/t/reindex-index-not-found-exception/1708/20">Fixed remote reindex operation with "type" parameter</a></summary>

Resolved an issue where remote reindex operations failed with an "index not found" exception when the request included a "type" parameter. This fix ensures that cross-cluster reindexing works correctly even when legacy type parameters are present in the request.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Prevent cookie expiration deadlock in browsers when using SAML/OIDC</summary>

Fixed a browser-side deadlock scenario where cookie expiration could cause authentication loops when using SAML or OIDC single sign-on. This ensures a smoother login experience and prevents users from getting stuck in an infinite redirect cycle.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) When credentials change in the ACL, make it possible to login again</summary>

Fixed an issue where users could not log in again after their credentials were updated in the ACL configuration. Previously, cached or stale authentication states could prevent re-authentication with the new credentials.

</details>
<details>
<summary><strong>🐞Fix</strong> (KBN) Kibana management app ID changed from "kibana:management" to "kibana:stack_management"</summary>

Updated the Kibana management application identifier from the legacy "kibana:management" to the current "kibana:stack_management" to align with changes in newer Kibana versions. This ensures that access control rules targeting the management section work correctly.

</details>

### (2021-02-27) What's new in **ROR 1.27.1**
<details>
<summary><strong>🚨Security Fix</strong> (ES) <a href="https://nvd.nist.gov/vuln/detail/CVE-2021-21290">CVE-2021-21290</a></summary>

This release addresses CVE-2021-21290, a security vulnerability in Netty (versions before 4.1.59.Final) affecting Unix-like systems. The issue involves insecure temporary file creation when multipart decoders store uploads to disk — files created via `File.createTempFile` in shared temporary directories have default permissions (`-rw-r--r--`), making them readable by other local users and potentially leading to local information disclosure. ROR has updated its Netty dependency to the patched version to mitigate this risk.

</details>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.11.1 support

### (2021-02-16) What's new in **ROR 1.27.0**
<details>
<summary><strong>🚀New</strong> (ES) 7.11.0, 7.10.2, 6.8.14 support</summary>

Added support for Elasticsearch versions 7.11.0, 7.10.2, and 6.8.14, ensuring compatibility with the latest patch releases across these major version lines.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) X-Forwarded-For copied from incoming request (or filled with source IP) before forwarding to ES</summary>

Kibana now properly propagates the X-Forwarded-For header from the incoming request to Elasticsearch. If the header is absent, it is populated with the source IP address, improving audit trail accuracy and enabling proper client IP tracking in multi-tier proxy setups.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) Kibana logout event generates a special audit log entry in ROR audit logs index</summary>

When a user logs out of Kibana, ROR now generates a dedicated audit log entry in the ROR audit logs index. This provides better visibility into user session lifecycles and helps with security auditing and compliance requirements.

</details>
<details>
<summary><strong>🧐Enhancement</strong> (KBN) ROR panel shows "reports" button if kibana:management app is hidden</summary>

The ROR panel in Kibana now displays a "Reports" button even when the kibana:management application is hidden. This ensures users can still access reporting features regardless of their Kibana management visibility settings.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) <a href="https://github.com/beshu-tech/readonlyrest-docs/blob/master/elasticsearch.md#fields">blocks containing filter and/or fields won't match internal kibana requests, so kibana_* rules won't have to be placed in such blocks</a></summary>

Fixed an issue where ACL blocks containing `filter` and/or `fields` rules could incorrectly match internal Kibana requests. With this fix, internal Kibana requests bypass such blocks, meaning `kibana_*` rules no longer need to be placed inside blocks that also define field-level or document-level security rules. This simplifies ACL configuration and prevents unintended access restrictions on Kibana's internal operations.

</details>
<details>
<summary><strong>🐞Fix</strong> (ES) SQL API - better handling of invalid query</summary>

Improved error handling for the Elasticsearch SQL API when an invalid query is submitted. Instead of potentially returning unclear or inconsistent responses, ROR now handles malformed SQL queries more gracefully, providing better feedback and stability.

</details>

### (2021-01-11) What's new in **ROR 1.26.1**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) wrong behaviour of `kibana_access` rule for ROR actions when ADMIN value is set

### (2021-01-02) What's new in **ROR 1.26.0**


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2020-35490](https://nvd.nist.gov/vuln/detail/CVE-2020-35490) &amp; [CVE-2020-35490](https://nvd.nist.gov/vuln/detail/CVE-2020-35491) (removed Jackson dependency from ROR core)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [New response\_fields rule](https://forum.readonlyrest.com/t/ror-1-18-9-enterprise-es-7-2-0-enable-cluster-health-without-authentication/1567)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [Support for LDAP server discovery using \_ldaps.\_tcp SRV record](https://forum.readonlyrest.com/t/does-ror-support-dc-locator/1211)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [New configuration option allowing to ignore LDAP connectivity problems](https://forum.readonlyrest.com/t/ror-cannot-start-if-ldap-is-not-available/1748)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Full support for ILM API


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Enforce read-after-write consistency between kibana nodes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN ENT) OIDC custom claims incorporated in "assertion" claim


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN ENT) OIDC support for configurable kibanaExternalHost (good for Docker)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN ENT) ROR adds "ror-user\_" class to "body" tag for easy per-user CSS/JS


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN ENT/PRO) ROR adds "ror-group\_" class to "body" tag for easy per-group CSS/JS


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [ROR authentication endpoint action](https://forum.readonlyrest.com/t/es-7-4-2-ror-1-18-9-rradmin-refreshsettings-by-block-default/1388)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) "username" in audit entry when request is rejected ### What's new in 1.25.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [removed verbose logging](https://forum.readonlyrest.com/t/elastic-message-cannot-extract-fields-for-query-after-readonlyrest-installation/1749) ### What's new in 1.25.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [CVE-2020-25649](https://nvd.nist.gov/vuln/detail/CVE-2020-25649)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.10.1 support ### What's new in 1.25.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) [Common Vulnerabilities and Exposures (CVE)](https://forum.readonlyrest.com/t/update-of-jackson-databind-2-9-6-jar/176)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.10.0 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [auth\_key\_pbkdf2 rule](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.25.x/elasticsearch.md#auth_key_pbkdf2)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) [Introduced configuration property defining FLS engine used by fields rule](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.25.x/elasticsearch.md#fields)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Fields rule performance improvement


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Resolved index API support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) ["username" in audit entry when user is authenticated via proxy\_auth](https://forum.readonlyrest.com/t/ror-audit-not-logging-user-id)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) index resolve action should be treated as readonly action


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) /\_snapshot and /\_snapshot/\_all should behave the same ### What's new in 1.24.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) search template handling fix


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.9.3 &amp; 6.8.13 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) full support for ES Snapshots and Restore APIs


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) fix crash in error handling


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) don't remove ES response warning headers


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) issue when entropy of /dev/random could have been exhausted when using JwtToken rule ### What's new in 1.23.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.9.2 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) fix code 500 error on login in Kibana ### What's new in 1.23.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) introduced must\_involve\_indices option for indices rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) negation support in headers rules


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) [x-pack rollup API handling](https://forum.readonlyrest.com/t/actions-still-forbidden-to-unrestricted-user/1659)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) deep links query parameters are now handled


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) make sure default kibana index is always discovered (fixes reporting in 6.x)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [settings file permission issue with JDK 1.8.0 25.262-b10](https://forum.readonlyrest.com/t/readonlyrest-for-elastic-wont-start-1-18-8-es6-8-1/1652)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) /\_cluster/allocation/explain request should not be forbidden if matched block doesn't have indices rules


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) remote address extracting issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [fixed TYP audit field for some request types](https://forum.readonlyrest.com/t/match-wrong-index-in-forbid-block/1653/2) ### What's new in 1.22.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) missing handling of aliases API for ES 7.9.0 ### What's new in 1.22.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.9.0 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) aliases API handling


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) dynamic variables support in fields rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [adding aliases issue](https://forum.readonlyrest.com/t/actions-still-forbidden-to-unrestricted-user/1659)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) potential memory leak for ES 7.7.x and above


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) cross cluster search issue fix for X-Pack \_async\_search action


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) XFF entry in audit issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) SAML certificate loading


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) SAML loading groups from assertion


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) fix reporting in pre-7.7.0 ### What's new in 1.21.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) [cluster API support improvements](https://forum.readonlyrest.com/t/settings-problems/1616)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) X-Pack \_async\_search support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) \_rollover request handling


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [handling numeric ssl configuration properties](https://forum.readonlyrest.com/t/numeric-passphrases-invalid-ssl-config/1512)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) multitenancy+reporting regression fix (for 7.6.x and earlier)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) "x-" headers should be forwarded in /login route when proxy passthrough is enabled


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) [(KBN) Logout now redirects to login screen when using proxy](https://forum.readonlyrest.com/t/kibana-ror-1-19-5-issue/1576/24)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) SAML metadata.xml endpoint not responding


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) NAT/reverse proxy support for SAML


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) SAML login redirect error


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) \_readonlyrest/metadata/current\_user should be always allowed by filter/fields rule ### What's new in 1.20.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) 7.7.1, 7.8.0 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) tidy up audit page


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN FREE) clearly inform when features are not available


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) ship license report of libraries


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) filter rule performance improvement


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) proxy\_auth: avoid logout-login loop


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) 404 error on font CSS file


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [wildcard in filter query issue](https://forum.readonlyrest.com/t/wildcard-in-dls-filter-gives-error/1551)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [forbidden /\_snapshot issue](https://forum.readonlyrest.com/t/get-snapshot-permission-issue/1594)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) /\_mget handling by indices rule when no index from a list is found


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) available groups order in metadata response should match the order in which groups appear in ACL


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) .readonlyrest and audit index - removed usage of explicit index type


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [tasks leak bug](https://forum.readonlyrest.com/t/lots-of-active-tasks-in-cat-tasks/1593) ### What's new in 1.19.5


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) 7.7.0, 7.6.2, 6.8.9, 6.8.8 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES/KBN) kibana\_access can be explicitly set to unrestricted


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) [LDAP connection pool improvement](https://forum.readonlyrest.com/t/losing-connections-to-ldap-servers/1485)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) [better LDAP request timeout handling](https://forum.readonlyrest.com/t/losing-connections-to-ldap-servers/1485)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) remote indices searching bug


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) cross cluster search support for \_field\_caps request


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (ES) create and delete templates handling


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Regression in proxy\_auth\_passthrough


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) whitelistedPaths now accepts basic auth credentials


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Dump logout button, [new ROR Panel](https://forum.readonlyrest.com/t/new-logout-button-design-new-ror-panel/1476)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) removed ROR from Kibana sidebar. Admins have a link in new panel.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) avoid show login form redirecting from SAML IdP


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) [OpenID Connect (OIDC) authentication connector](https://github.com/beshu-tech/readonlyrest-docs/blob/master/kibana.md#openid-connect-oidc)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) [login\_title, login\_subtitle enable 2 column login page](https://forum.readonlyrest.com/t/ror-enterprise-show-support-contact-on-login-page/1508/2)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚨Security Fix** (KBN) server-side navigation prevention to hidden apps ### What's new in 1.19.4


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Interpolating config with environment variables in SSL section


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN Ent 6.x) Fixed default space creation in


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN 6.x) Fixed error toast notification not showing


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN Ent) Fixed missing Axios dependency


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN Ent) Fixed SAML connector


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Toast notification overlap with logout bar


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Restyled logout bar


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Configurable periodic session checker ### What's new in 1.19.3


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES/KBN) 7.6.1 compatibility


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) customizable name of settings index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) configurable ROR cookie name


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES/KBN) handling of encoded ROR headers in Authorization header values


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) user feedback on why login failed


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) support for multiple header values


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) releasing LDAP connection pool on reloading ROR settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) multitenancy issue with 7.6.0+


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) creation of default space for new tenant


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN 6.x) in RO mode, don't hide add/remove over fields in discovery


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN 6.x) index template &amp; in-index session manager issues ### What's new in 1.19.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) 7.6.0 support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) less verbose info logging


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) start up time semantic check for settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN Free) missing logout button


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) error message creating internal proxy


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN 6.x) add field to filter button invisible in RO mode ### What's new in 1.19.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**&lt;unknown&gt;** (KBN) [Launched ReadonlyREST Free for Kibana!](https://forum.readonlyrest.com/t/provide-kibana-login-page-for-ror-oss-version/1441/2?u=sscarduzio)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) 7.6.0 support, Kibana support coming soon


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Audit log dashboard


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Template index can now be declared per tenant instead of globally


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) custom trust store file and password options in ROR settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) When "prompt\_for\_basic\_auth" is enabled, ROR is going to return 401 instead of 404 when the index is not found or a user is not allowed to see the index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) literal ipv6 with zone Id is acceptable network address


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) LDAP client cache improvements


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) /\_all/\_settings API issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Index stats API &amp; Index shard stores API issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) readonlyrest.force\_load\_from\_file setting decoding issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) allowing user to be logged in in two tabs at the same time


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) logging with JWT parameter issue


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) parsing of sessions fetched from ES index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) logout issue ### What's new in 1.19.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Configurable option to delete docs from tenant index when not present in template


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Less verbose logging of blocks history


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Enriched logs and audit with attempted username


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Better settings validation - only one authentication rule can be used in given block


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES/KBN) Plugin versions printing in logs on launch


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) When user doesn't have access to given index, ROR pretends that the index doesn't exist and return 404 instead of 403


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Searching for nonexistent/forbidden index with wildcard mirrors default ES behaviour instead of returning 403


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Switching groups bug ### What's new in 1.18.10


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES/KBN) Support v6.8.6, v7.5.0, v7.5.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Group IDs can now be mapped to aliases


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) New, more robust and simple method of creating custom audit log serializers


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Example projects with custom audit log serializers


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**&lt;unknown&gt;** (KBN) Prevent index migration after kibana startup


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) If default space doesn't exist in kibana index then copy from default one


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Crypto improvements - store init vector with encrypted data as base64 encoded json.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Better settings validation - prevent duplicated keys in readonlyrest.yml ### What's new in 1.18.9


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES/KBN) Support v7.4.1, v7.4.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Kibana sessions stored in ES index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**&lt;unknown&gt;** (ES) issue with in-index settings auto-reloading


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**&lt;unknown&gt;** (ES) \_cat/indices empty response when matched block doesn't contain 'indices' rule ### What's new in 1.18.8


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES/KBN) Support v7.4.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Elasticsearch SQL Support


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Internode ssl support for es5x, es60x, es61x and es62x


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) new runtime variable @{acl:current\_group}


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) namespace for user variable and support for both versions: @{user} and @{acl:user}


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) support for multiple values in uri\_re rule


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) more reliable in-index settings loading of ES with ROR startup


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) less verbose logs in JWT rules


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Better response from ROR API when plugin is disabled


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Splitting verification ssl property to client\_authentication and certificate\_verification


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) issue with backward compatibility of proxy\_auth settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) /\_render/template request NPE


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) \_cat/indices API bug fixes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) \_cat/templates API return empty list instead of FORBIDDEN when no indices are found


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) updated regex for kibana access rule to support 7.3 ES


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) proper resolving of non-string ENV variables in readonlyrest.yml


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) lang-mustache search template handling ### What's new in 1.18.7


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Field level security (FLS) supports nested JSON fields


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Authorization headers appeared in clear in logs


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Don't logout users when they are not allowed to search a index-pattern


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Headers obfuscation is now case insensitive ### What's new in 1.18.6


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES/KBN) Support v7.3.1, v7.3.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Configurable header names whose value should be obfuscated in logs


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (KBN) Dynamic variables from user identity available in custom\_logout\_link


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Richer logs for JWT errors


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ENT) nextUrl works also with SAML now


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ENT) SAML assertion object available in ACL dynamic variables


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Validate LDAP server(s) before accepting new YAML settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Ensure a read-only UX for 'ro' users in older Kibana


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) Fix memory leak from dependency (snakeYAML) ### What's new in 1.18.5


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) indices rule can now properly handle also the templates API


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Array dynamic variables are serialized as CSV wrapped in double quotes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Cleaner debug logs (no stacktraces on forbidden requests)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) LDAP debug logs fire also when cache is hit


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES/KBN) Support v7.2.1, v7.3.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO) PRO plugin crashing for some Kibana versions


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ENT) SAML library wrote a too large cookie sometimes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ENT) SAML logout not working


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ENT) JWT fix exception "cannot set requestHeadersWhitelist"


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/ENT) Hide more UI elements for RO users


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/ENT) Sometimes not all the available groups appear in tenancy selector


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/ENT) Feature "nextUrl" broke


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/ENT) prevent user kick-out when APM is not configured and you are not an admin


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (PRO/ENT) Kibana request path/method now sent to ES (good for policing dev-tools) ### What's new in 1.18.4


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) User impersonation API


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) Support latest 6.x and 5.x versions


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) filter/fields rules leak


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN/ENT) allow more action for kibana\_access, prevent sudden logout


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN/ENT) temporarily roll back "support for unlimited tenancies" ### What's new in 1.18.3


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support added for ES/Kibana 6.8.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Crash ES on invalid settings instead of stalling forever


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Better logging on JWT, JSON-paths, LDAP, YAML errors


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Block level settings validation to user with precious hints


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) If force\_load\_from\_file: true, don't poll index settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) Order now counts declaring LDAP Failover HA servers


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) "EsIndexJsonContentProvider" had a null pointer exception


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) "es.set.netty.runtime.available.processors" exception


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Collapsible logout button


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) ROR App now uses a HA http client


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Automatic logout for inactivity


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (KBN) Support unlimited amount of tenancies


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN/ENT) concurrent multitenancy bug


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (KBN) Avoid sporadic errors on Save/Load buttons ### What's new in 1.18.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support for Elasticsearch &amp; Kibana 7.2.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (ES) restore indices ("IDX") in audit logging


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (ES) New algorithm of setting evaluation order


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) JWT claims as dynamic variables. I.e. "@{jwt:claim.json.path}"


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (ES) "explode" dynamic variables. I.e. indices: \["@explode{x-indices}"\]


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) preserve comments and formatting in YAML editor


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) Print error message when session is expired


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) Redirect to original link after login


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) Broken CSV reporting


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (PRO/Enterprise) Prevent navigating away from YAML editor w/ unsaved changes


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Exception when SAML connectors were all disabled


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Concurrent tenants could mix up each other kibana index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Cannot inject custom JS if no custom CSS was also declared


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Injected JS had no effect on ROR logout button


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) On narrow screens, the YAML editor showed buttons twice ### What's new in 1.18.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Elasticsearch) Reindex requests failed for a regression in indices extraction


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Elasticsearch) Groups rule erratically failed


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Elasticsearch) JWT claims can now contain special characters


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Elasticsearch) Better ACL History logging


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Elasticsearch) QueryLogSerializer and old custom log serializers work again


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) ReadonlyREST icon in Kibana was white on white


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) SAML connectors could not be disabled


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) SAML connector "buttonName" didn't work ### What's new in 1.18.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support for Elasticsearch &amp; Kibana 7.0.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Elasticsearch) empty array values in settings are invalid


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Elasticsearch) arbitrary x-cluster search referencing local cluster


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Elasticsearch) ArrayOutOfBoundException on snapshot operations


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (PRO/Enterprise) History cleaning can now be disabled ("clearSessionOnEvents") ### What's new in 1.17.7


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support for Elasticsearch 7.0.0 (Kibana is coming soon)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Elasticsearch) rewritten LDAP connector


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Elasticsearch) new core written in Scala is now GA


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) devtools requests now honor the currently selected tenancy


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise/PRO) Fix "connectorsService" error in installation ### What's new in 1.17.5


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support for Kibana/Elasticsearch 6.7.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Enterprise &gt;= Kibana 6.6.0) Multiple SAML identity provider


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise/PRO) Don't pass auth headers back to the browser


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise/PRO) Missing null check caused error in reporting (CSV)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Don't reject requests if SAML groups are not configured


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) filter/fields rules not working in msearch (in 6.7.x)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Print whole LDAP search query in debug log ### What's new in 1.17.4


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support for Kibana/Elasticsearch 6.7.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (PRO/Enterprise) JWT query param is the preferred credentials provider


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (PRO/Enterprise) admin users can use indices management


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (PRO/Enterprise) ro users can dismiss telemetry form


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) Audit logging in 5.1.x now works again


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) unpredictable behaviour of "filter" and "fields" when using external auth


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) LDAP ConcurrentModificationException


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) Audit logging in 5.1.x now works again


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) JWT deep-link works again ### What's new in 1.17.3 1.17.2 went unreleased, all changes have been merged in 1.17.3 directly


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Tenancy selector showing if user belonged to one group


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) RW buttons not hiding for RO users in React Kibana apps


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Tenancy templating now works much more reliably


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Missing tenancy selector icon after switching tenancy


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) barring static files requests caused sudden logout


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) Numerous fixes to better support Kibana 6.6.x


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) Critical fixes in new Scala core


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) Exception in reindex requests caused tenancy templating to fail


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Bypass cross-cluster search logic if single cluster ### What's new in 1.17.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) SAML now works well in 6.6.x


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) "undefined" authentication error before login


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Default space creation failures for new tenants


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Icons/titles CSS misalignment in sidebar (Firefox)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Enterprise) UX: Larger tenancy selector


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Privilege escalation when changing tenancies under monitoring


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Elasticsearch) compatibility fixes to support new Kibana features


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Elasticsearch) New core and LDAP connector written in Scala is finished, now under QA. ### What's new in 1.17.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support for Kibana/Elasticsearch 6.6.0, 6.6.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Internode SSL (ES 6.3.x onwards)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (PRO/Enterprise) UI appearence


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Made HTTP Connection configurable (PR \#410)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) slow boot due to SecureRandom waiting for sufficient entropy


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) Enable kibana\_access:ro to create short urls in es6.3+ (PR \#408) ### What's new in 1.16.34


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) X-Forwarded-For header in printed es logs ("XFF")


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) kibana_index: ".kibana_@{user}" when user is "John Doe" becomes .kibana\_john\_doe


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enteprise) parse SAML groups from assertion as array of strings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enteprise) SAMLRequest in location header was URLEncoded twice, broke on some IdP


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enteprise) "cookiePass" works again, no more need for sticky cookies in load balancers!


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enteprise) fix redirect loop with JWT deep linking when JWT token expires


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (PRO/Enteprise) fix audit demo page CSS


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Enteprise) SAML more configuration parameters available


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (PRO/Enteprise) set ROR to debug mode (readonlyrest\_kbn.logLevel: "debug") ### What's new in 1.16.33


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enteprise) compatibility problems with older Kibana versions


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enteprise) compatibility problems with OSS Kibana version ### What's new in 1.16.32


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) "kibanaIndexTemplate": default dashboards and spaces for new tenants


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Support for ES/Kibana 6.5.4


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Upgraded LDAP library


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Enterprise) Now tenants save their CSV exports in their own reporting index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enteprise) Support passwords that start and/or end with spaces


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) Now reporting works again ### What's new in 1.16.31


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Support for ES/Kibana 6.5.2, 6.5.3


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**&lt;unknown&gt;** (unspecified) : Laid out the foundation for LDAP HA support ### What's new in 1.16.29


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Support for ES/Kibana 6.4.3


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (PRO/Enterprise) configurable server side session duration


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) \[LDAP\] High Availability: Round Robin or Failover ### What's new in 1.16.28


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Support for ES/Kibana 6.4.2


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) Multi tenancy: sometimes changing tenancy would not change kibana index


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise/PRO) Avoid echoing Base64 encoded credentials in login form error message


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Enterprise/PRO) Remove latest search/visualization/dashboard history on logout


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Enterprise/PRO) Clear transient authentication cookies on login error to avoid authentication deadlocks


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) : External JWT verification may throw ArrayOutOfBoundException


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**&lt;unknown&gt;** (unspecified) : Laid out the foundation for internode SSL transport (port 9300) ### What's new in 1.16.27


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) \[JWT\] external validator: it's now possible to avoid storing the private key in settings


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Support for ES/Kibana 6.4.1


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Rewritten big part of ES plugin [documentation](https://github.com/beshu-tech/readonlyrest-docs/blob/master/elasticsearch.md)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) SAML Single log out flow


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise/PRO) [cookiePass](https://github.com/beshu-tech/readonlyrest-docs/blob/master/kibana.md#common-cookie-encryption-secret) works again, but only for Kibana 5.x. Newer Kibana needs sticky sessions in LB.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (Enterprise/PRO) much faster logout ### What's new in 1.16.26


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) bugs during plugin packaging and installation process ### What's new in 1.16.25


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Users rule: easily restrict external authentication to a list of users


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Support for ES 5.6.11


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise/PRO) Error 404 when logging in with older versions of Kibana ### What's new in 1.16.24


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (Enterprise) SAML Authentication


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Support for Elasticsearch and Kibana 6.4.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Headers rule now split in headers\_or and headers\_and


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Headers rule now allows wildcards


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (Enterprise) Multi-tenancy now works also with JSON groups provider


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) Multi-tenancy (Enterprise) incoherent initial kibana\_index and current group ### What's new in 1.16.23


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) Support for Elastic Stack 6.3.1 and 5.6.10


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (Enterprise) Custom CSS injection for Kibana


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (Enterprise) Custom Javascript injection for Kibana


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (PRO/Enterprise) access paths without need to login (i.e. /api/status)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) Navigating to X-Pack APM caused hidden Kibana apps to reappear ### What's new in 1.16.22


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) map LDAP groups to local groups (a.k.a. role mapping)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Elasticsearch) wildcard aliases resolution not working in "indices" rule.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) it is now possible now to use JDK 9 and 10


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) wait forever for login request (i.e.  slow LDAP servers)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) add spinner and block UI if login request is being sent


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) if user is logged out because of LDAP cache expiring + slow authentication, redirect to login.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (PRO/Enterprise) let RO users delete/edit search filters ### What's new in 1.16.21


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) Introducing support for Elasticsearch and Kibana v6.3.0


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (Enterprise) multi tenancy - switching tenancy does not always switch kibana index ### What's new in 1.16.20 ## ReadonlyREST PRO/Enterprise for Kibana


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) : when login, forward "elasticsearch.requestHeadersWhitelist" headers. (useful for "headers" rule  and "proxy\_auth" to work well.) ## ReadonlyREST for Elasticsearch


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) : DLS (with dynamic variables suppoort) Thanks [DataSweet](http://www.datasweet.fr/)!


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) : Field level security


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🚀New** (unspecified) : Snapshot, Repositories, Headers


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🧐Enhancement** (unspecified) : custom audit serializers: the request content is available


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) readonlyrest.yml path discovery


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) LDAP available groups discovery (tenancy switcher) corner cases


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) : auth\_key\_sha1, auth\_key\_sha256 hashes in settings should be case insensitive


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**🐞Fix** (unspecified) : LDAP authentication didn't work with local group
### (2021-01-02) What's new in **ROR 1.26.0**
* **🚨Security Fix** (ES) [CVE-2020-35490](https://nvd.nist.gov/vuln/detail/CVE-2020-35490) &amp; [CVE-2020-35490](https://nvd.nist.gov/vuln/detail/CVE-2020-35491) (removed Jackson dependency from ROR core)
* **🚀New** (ES) [New response\_fields rule](https://forum.readonlyrest.com/t/ror-1-18-9-enterprise-es-7-2-0-enable-cluster-health-without-authentication/1567)
* **🚀New** (ES) [Support for LDAP server discovery using \_ldaps.\_tcp SRV record](https://forum.readonlyrest.com/t/does-ror-support-dc-locator/1211)
* **🚀New** (ES) [New configuration option allowing to ignore LDAP connectivity problems](https://forum.readonlyrest.com/t/ror-cannot-start-if-ldap-is-not-available/1748)
* **🧐Enhancement** (ES) Full support for ILM API
* **🧐Enhancement** (KBN) Enforce read-after-write consistency between kibana nodes
* **🧐Enhancement** (KBN ENT) OIDC custom claims incorporated in "assertion" claim
* **🧐Enhancement** (KBN ENT) OIDC support for configurable kibanaExternalHost (good for Docker)
* **🧐Enhancement** (KBN ENT) ROR adds "ror-user\_" class to "body" tag for easy per-user CSS/JS
* **🧐Enhancement** (KBN ENT/PRO) ROR adds "ror-group\_" class to "body" tag for easy per-group CSS/JS
* **🐞Fix** (ES) [ROR authentication endpoint action](https://forum.readonlyrest.com/t/es-7-4-2-ror-1-18-9-rradmin-refreshsettings-by-block-default/1388)
* **🐞Fix** (ES) "username" in audit entry when request is rejected ### What's new in 1.25.2
* **🐞Fix** (ES) [removed verbose logging](https://forum.readonlyrest.com/t/elastic-message-cannot-extract-fields-for-query-after-readonlyrest-installation/1749) ### What's new in 1.25.1
* **🚨Security Fix** (ES) [CVE-2020-25649](https://nvd.nist.gov/vuln/detail/CVE-2020-25649)
* **🚀New** (ES) 7.10.1 support ### What's new in 1.25.0
* **🚨Security Fix** (ES) [Common Vulnerabilities and Exposures (CVE)](https://forum.readonlyrest.com/t/update-of-jackson-databind-2-9-6-jar/176)
* **🚀New** (ES) 7.10.0 support
* **🚀New** (ES) [auth\_key\_pbkdf2 rule](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.25.x/elasticsearch.md#auth_key_pbkdf2)
* **🚀New** (ES) [Introduced configuration property defining FLS engine used by fields rule](https://github.com/beshu-tech/readonlyrest-docs/blob/v1.25.x/elasticsearch.md#fields)
* **🧐Enhancement** (ES) Fields rule performance improvement
* **🧐Enhancement** (ES) Resolved index API support
* **🐞Fix** (ES) ["username" in audit entry when user is authenticated via proxy\_auth](https://forum.readonlyrest.com/t/ror-audit-not-logging-user-id)
* **🐞Fix** (ES) index resolve action should be treated as readonly action
* **🐞Fix** (ES) /\_snapshot and /\_snapshot/\_all should behave the same ### What's new in 1.24.0
* **🚨Security Fix** (ES) search template handling fix
* **🚀New** (ES) 7.9.3 &amp; 6.8.13 support
* **🧐Enhancement** (ES) full support for ES Snapshots and Restore APIs
* **🐞Fix** (KBN) fix crash in error handling
* **🐞Fix** (ES) don't remove ES response warning headers
* **🐞Fix** (ES) issue when entropy of /dev/random could have been exhausted when using JwtToken rule ### What's new in 1.23.1
* **🚀New** (ES) 7.9.2 support
* **🐞Fix** (KBN) fix code 500 error on login in Kibana ### What's new in 1.23.0
* **🚀New** (ES) introduced must\_involve\_indices option for indices rule
* **🧐Enhancement** (ES) negation support in headers rules
* **🧐Enhancement** (ES) [x-pack rollup API handling](https://forum.readonlyrest.com/t/actions-still-forbidden-to-unrestricted-user/1659)
* **🐞Fix** (KBN) deep links query parameters are now handled
* **🐞Fix** (KBN) make sure default kibana index is always discovered (fixes reporting in 6.x)
* **🐞Fix** (ES) [settings file permission issue with JDK 1.8.0 25.262-b10](https://forum.readonlyrest.com/t/readonlyrest-for-elastic-wont-start-1-18-8-es6-8-1/1652)
* **🐞Fix** (ES) /\_cluster/allocation/explain request should not be forbidden if matched block doesn't have indices rules
* **🐞Fix** (ES) remote address extracting issue
* **🐞Fix** (ES) [fixed TYP audit field for some request types](https://forum.readonlyrest.com/t/match-wrong-index-in-forbid-block/1653/2) ### What's new in 1.22.1
* **🐞Fix** (ES) missing handling of aliases API for ES 7.9.0 ### What's new in 1.22.0
* **🚀New** (ES) 7.9.0 support
* **🧐Enhancement** (ES) aliases API handling
* **🧐Enhancement** (ES) dynamic variables support in fields rule
* **🐞Fix** (ES) [adding aliases issue](https://forum.readonlyrest.com/t/actions-still-forbidden-to-unrestricted-user/1659)
* **🐞Fix** (ES) potential memory leak for ES 7.7.x and above
* **🐞Fix** (ES) cross cluster search issue fix for X-Pack \_async\_search action
* **🐞Fix** (ES) XFF entry in audit issue
* **🐞Fix** (KBN) SAML certificate loading
* **🐞Fix** (KBN) SAML loading groups from assertion
* **🐞Fix** (KBN) fix reporting in pre-7.7.0 ### What's new in 1.21.0
* **🧐Enhancement** (ES) [cluster API support improvements](https://forum.readonlyrest.com/t/settings-problems/1616)
* **🐞Fix** (ES) X-Pack \_async\_search support
* **🐞Fix** (ES) \_rollover request handling
* **🐞Fix** (ES) [handling numeric ssl configuration properties](https://forum.readonlyrest.com/t/numeric-passphrases-invalid-ssl-config/1512)
* **🐞Fix** (KBN) multitenancy+reporting regression fix (for 7.6.x and earlier)
* **🐞Fix** (KBN) "x-" headers should be forwarded in /login route when proxy passthrough is enabled
* **🐞Fix** (unspecified) [(KBN) Logout now redirects to login screen when using proxy](https://forum.readonlyrest.com/t/kibana-ror-1-19-5-issue/1576/24)
* **🐞Fix** (KBN) SAML metadata.xml endpoint not responding
* **🐞Fix** (KBN) NAT/reverse proxy support for SAML
* **🐞Fix** (KBN) SAML login redirect error
* **🐞Fix** (ES) \_readonlyrest/metadata/current\_user should be always allowed by filter/fields rule ### What's new in 1.20.0
* **🚀New** (unspecified) 7.7.1, 7.8.0 support
* **🧐Enhancement** (KBN) tidy up audit page
* **🧐Enhancement** (KBN FREE) clearly inform when features are not available
* **🧐Enhancement** (KBN) ship license report of libraries
* **🧐Enhancement** (ES) filter rule performance improvement
* **🐞Fix** (KBN) proxy\_auth: avoid logout-login loop
* **🐞Fix** (KBN) 404 error on font CSS file
* **🐞Fix** (ES) [wildcard in filter query issue](https://forum.readonlyrest.com/t/wildcard-in-dls-filter-gives-error/1551)
* **🐞Fix** (ES) [forbidden /\_snapshot issue](https://forum.readonlyrest.com/t/get-snapshot-permission-issue/1594)
* **🐞Fix** (ES) /\_mget handling by indices rule when no index from a list is found
* **🐞Fix** (ES) available groups order in metadata response should match the order in which groups appear in ACL
* **🐞Fix** (ES) .readonlyrest and audit index - removed usage of explicit index type
* **🐞Fix** (ES) [tasks leak bug](https://forum.readonlyrest.com/t/lots-of-active-tasks-in-cat-tasks/1593) ### What's new in 1.19.5
* **🚀New** (unspecified) 7.7.0, 7.6.2, 6.8.9, 6.8.8 support
* **🧐Enhancement** (ES/KBN) kibana\_access can be explicitly set to unrestricted
* **🧐Enhancement** (ES) [LDAP connection pool improvement](https://forum.readonlyrest.com/t/losing-connections-to-ldap-servers/1485)
* **🐞Fix** (ES) [better LDAP request timeout handling](https://forum.readonlyrest.com/t/losing-connections-to-ldap-servers/1485)
* **🐞Fix** (ES) remote indices searching bug
* **🐞Fix** (ES) cross cluster search support for \_field\_caps request
* **🚨Security Fix** (ES) create and delete templates handling
* **🐞Fix** (KBN) Regression in proxy\_auth\_passthrough
* **🧐Enhancement** (KBN) whitelistedPaths now accepts basic auth credentials
* **🧐Enhancement** (KBN) Dump logout button, [new ROR Panel](https://forum.readonlyrest.com/t/new-logout-button-design-new-ror-panel/1476)
* **🧐Enhancement** (KBN) removed ROR from Kibana sidebar. Admins have a link in new panel.
* **🧐Enhancement** (KBN) avoid show login form redirecting from SAML IdP
* **🚀New** (KBN) [OpenID Connect (OIDC) authentication connector](https://github.com/beshu-tech/readonlyrest-docs/blob/master/kibana.md#openid-connect-oidc)
* **🚀New** (KBN) [login\_title, login\_subtitle enable 2 column login page](https://forum.readonlyrest.com/t/ror-enterprise-show-support-contact-on-login-page/1508/2)
* **🚨Security Fix** (KBN) server-side navigation prevention to hidden apps ### What's new in 1.19.4
* **🐞Fix** (ES) Interpolating config with environment variables in SSL section
* **🐞Fix** (KBN Ent 6.x) Fixed default space creation in
* **🐞Fix** (KBN 6.x) Fixed error toast notification not showing
* **🐞Fix** (KBN Ent) Fixed missing Axios dependency
* **🐞Fix** (KBN Ent) Fixed SAML connector
* **🐞Fix** (KBN) Toast notification overlap with logout bar
* **🧐Enhancement** (KBN) Restyled logout bar
* **🧐Enhancement** (KBN) Configurable periodic session checker ### What's new in 1.19.3
* **🚀New** (ES/KBN) 7.6.1 compatibility
* **🚀New** (ES) customizable name of settings index
* **🧐Enhancement** (KBN) configurable ROR cookie name
* **🧐Enhancement** (ES/KBN) handling of encoded ROR headers in Authorization header values
* **🧐Enhancement** (KBN) user feedback on why login failed
* **🐞Fix** (ES) support for multiple header values
* **🐞Fix** (ES) releasing LDAP connection pool on reloading ROR settings
* **🐞Fix** (KBN) multitenancy issue with 7.6.0+
* **🐞Fix** (KBN) creation of default space for new tenant
* **🐞Fix** (KBN 6.x) in RO mode, don't hide add/remove over fields in discovery
* **🐞Fix** (KBN 6.x) index template &amp; in-index session manager issues ### What's new in 1.19.2
* **🚀New** (KBN) 7.6.0 support
* **🧐Enhancement** (KBN) less verbose info logging
* **🧐Enhancement** (KBN) start up time semantic check for settings
* **🐞Fix** (KBN Free) missing logout button
* **🐞Fix** (KBN) error message creating internal proxy
* **🐞Fix** (KBN 6.x) add field to filter button invisible in RO mode ### What's new in 1.19.1
* **&lt;unknown&gt;** (KBN) [Launched ReadonlyREST Free for Kibana!](https://forum.readonlyrest.com/t/provide-kibana-login-page-for-ror-oss-version/1441/2?u=sscarduzio)
* **🚀New** (ES) 7.6.0 support, Kibana support coming soon
* **🚀New** (KBN) Audit log dashboard
* **🚀New** (KBN) Template index can now be declared per tenant instead of globally
* **🚀New** (ES) custom trust store file and password options in ROR settings
* **🧐Enhancement** (ES) When "prompt\_for\_basic\_auth" is enabled, ROR is going to return 401 instead of 404 when the index is not found or a user is not allowed to see the index
* **🧐Enhancement** (ES) literal ipv6 with zone Id is acceptable network address
* **🧐Enhancement** (ES) LDAP client cache improvements
* **🐞Fix** (ES) /\_all/\_settings API issue
* **🐞Fix** (ES) Index stats API &amp; Index shard stores API issue
* **🐞Fix** (ES) readonlyrest.force\_load\_from\_file setting decoding issue
* **🐞Fix** (KBN) allowing user to be logged in in two tabs at the same time
* **🐞Fix** (KBN) logging with JWT parameter issue
* **🐞Fix** (KBN) parsing of sessions fetched from ES index
* **🐞Fix** (KBN) logout issue ### What's new in 1.19.0
* **🚀New** (KBN) Configurable option to delete docs from tenant index when not present in template
* **🧐Enhancement** (ES) Less verbose logging of blocks history
* **🧐Enhancement** (ES) Enriched logs and audit with attempted username
* **🧐Enhancement** (ES) Better settings validation - only one authentication rule can be used in given block
* **🧐Enhancement** (ES/KBN) Plugin versions printing in logs on launch
* **🧐Enhancement** (ES) When user doesn't have access to given index, ROR pretends that the index doesn't exist and return 404 instead of 403
* **🐞Fix** (ES) Searching for nonexistent/forbidden index with wildcard mirrors default ES behaviour instead of returning 403
* **🐞Fix** (KBN) Switching groups bug ### What's new in 1.18.10
* **🚀New** (ES/KBN) Support v6.8.6, v7.5.0, v7.5.1
* **🚀New** (KBN) Group IDs can now be mapped to aliases
* **🚀New** (ES) New, more robust and simple method of creating custom audit log serializers
* **🚀New** (ES) Example projects with custom audit log serializers
* **&lt;unknown&gt;** (KBN) Prevent index migration after kibana startup
* **🧐Enhancement** (KBN) If default space doesn't exist in kibana index then copy from default one
* **🧐Enhancement** (KBN) Crypto improvements - store init vector with encrypted data as base64 encoded json.
* **🧐Enhancement** (ES) Better settings validation - prevent duplicated keys in readonlyrest.yml ### What's new in 1.18.9
* **🚀New** (ES/KBN) Support v7.4.1, v7.4.2
* **🚀New** (KBN) Kibana sessions stored in ES index
* **&lt;unknown&gt;** (ES) issue with in-index settings auto-reloading
* **&lt;unknown&gt;** (ES) \_cat/indices empty response when matched block doesn't contain 'indices' rule ### What's new in 1.18.8
* **🚀New** (ES/KBN) Support v7.4.0
* **🚀New** (ES) Elasticsearch SQL Support
* **🚀New** (ES) Internode ssl support for es5x, es60x, es61x and es62x
* **🚀New** (ES) new runtime variable @{acl:current\_group}
* **🚀New** (ES) namespace for user variable and support for both versions: @{user} and @{acl:user}
* **🚀New** (ES) support for multiple values in uri\_re rule
* **🧐Enhancement** (ES) more reliable in-index settings loading of ES with ROR startup
* **🧐Enhancement** (ES) less verbose logs in JWT rules
* **🧐Enhancement** (ES) Better response from ROR API when plugin is disabled
* **🧐Enhancement** (ES) Splitting verification ssl property to client\_authentication and certificate\_verification
* **🐞Fix** (ES) issue with backward compatibility of proxy\_auth settings
* **🐞Fix** (ES) /\_render/template request NPE
* **🐞Fix** (ES) \_cat/indices API bug fixes
* **🐞Fix** (ES) \_cat/templates API return empty list instead of FORBIDDEN when no indices are found
* **🐞Fix** (ES) updated regex for kibana access rule to support 7.3 ES
* **🐞Fix** (ES) proper resolving of non-string ENV variables in readonlyrest.yml
* **🐞Fix** (ES) lang-mustache search template handling ### What's new in 1.18.7
* **🚀New** (ES) Field level security (FLS) supports nested JSON fields
* **🐞Fix** (ES) Authorization headers appeared in clear in logs
* **🧐Enhancement** (KBN) Don't logout users when they are not allowed to search a index-pattern
* **🧐Enhancement** (ES) Headers obfuscation is now case insensitive ### What's new in 1.18.6
* **🚀New** (ES/KBN) Support v7.3.1, v7.3.2
* **🚀New** (ES) Configurable header names whose value should be obfuscated in logs
* **🚀New** (KBN) Dynamic variables from user identity available in custom\_logout\_link
* **🧐Enhancement** (ES) Richer logs for JWT errors
* **🧐Enhancement** (ENT) nextUrl works also with SAML now
* **🧐Enhancement** (ENT) SAML assertion object available in ACL dynamic variables
* **🧐Enhancement** (KBN) Validate LDAP server(s) before accepting new YAML settings
* **🧐Enhancement** (KBN) Ensure a read-only UX for 'ro' users in older Kibana
* **🐞Fix** (ES) Fix memory leak from dependency (snakeYAML) ### What's new in 1.18.5
* **🐞Fix** (ES) indices rule can now properly handle also the templates API
* **🧐Enhancement** (ES) Array dynamic variables are serialized as CSV wrapped in double quotes
* **🧐Enhancement** (ES) Cleaner debug logs (no stacktraces on forbidden requests)
* **🧐Enhancement** (ES) LDAP debug logs fire also when cache is hit
* **🚀New** (ES/KBN) Support v7.2.1, v7.3.0
* **🐞Fix** (PRO) PRO plugin crashing for some Kibana versions
* **🐞Fix** (ENT) SAML library wrote a too large cookie sometimes
* **🐞Fix** (ENT) SAML logout not working
* **🐞Fix** (ENT) JWT fix exception "cannot set requestHeadersWhitelist"
* **🐞Fix** (PRO/ENT) Hide more UI elements for RO users
* **🐞Fix** (PRO/ENT) Sometimes not all the available groups appear in tenancy selector
* **🐞Fix** (PRO/ENT) Feature "nextUrl" broke
* **🐞Fix** (PRO/ENT) prevent user kick-out when APM is not configured and you are not an admin
* **🚀New** (PRO/ENT) Kibana request path/method now sent to ES (good for policing dev-tools) ### What's new in 1.18.4
* **🚀New** (ES) User impersonation API
* **🚀New** (ES) Support latest 6.x and 5.x versions
* **🐞Fix** (ES) filter/fields rules leak
* **🐞Fix** (KBN/ENT) allow more action for kibana\_access, prevent sudden logout
* **🐞Fix** (KBN/ENT) temporarily roll back "support for unlimited tenancies" ### What's new in 1.18.3
* **🚀New** (unspecified) Support added for ES/Kibana 6.8.1
* **🧐Enhancement** (ES) Crash ES on invalid settings instead of stalling forever
* **🧐Enhancement** (ES) Better logging on JWT, JSON-paths, LDAP, YAML errors
* **🧐Enhancement** (ES) Block level settings validation to user with precious hints
* **🧐Enhancement** (ES) If force\_load\_from\_file: true, don't poll index settings
* **🧐Enhancement** (ES) Order now counts declaring LDAP Failover HA servers
* **🐞Fix** (ES) "EsIndexJsonContentProvider" had a null pointer exception
* **🐞Fix** (ES) "es.set.netty.runtime.available.processors" exception
* **🧐Enhancement** (KBN) Collapsible logout button
* **🧐Enhancement** (KBN) ROR App now uses a HA http client
* **🧐Enhancement** (KBN) Automatic logout for inactivity
* **🧐Enhancement** (KBN) Support unlimited amount of tenancies
* **🐞Fix** (KBN/ENT) concurrent multitenancy bug
* **🐞Fix** (KBN) Avoid sporadic errors on Save/Load buttons ### What's new in 1.18.2
* **🚀New** (unspecified) Support for Elasticsearch &amp; Kibana 7.2.0
* **🐞Fix** (ES) restore indices ("IDX") in audit logging
* **🧐Enhancement** (ES) New algorithm of setting evaluation order
* **🚀New** (ES) JWT claims as dynamic variables. I.e. "@{jwt:claim.json.path}"
* **🚀New** (ES) "explode" dynamic variables. I.e. indices: \["@explode{x-indices}"\]
* **🐞Fix** (PRO/Enterprise) preserve comments and formatting in YAML editor
* **🐞Fix** (PRO/Enterprise) Print error message when session is expired
* **🐞Fix** (PRO/Enterprise) Redirect to original link after login
* **🐞Fix** (PRO/Enterprise) Broken CSV reporting
* **🧐Enhancement** (PRO/Enterprise) Prevent navigating away from YAML editor w/ unsaved changes
* **🐞Fix** (Enterprise) Exception when SAML connectors were all disabled
* **🐞Fix** (Enterprise) Concurrent tenants could mix up each other kibana index
* **🐞Fix** (Enterprise) Cannot inject custom JS if no custom CSS was also declared
* **🐞Fix** (Enterprise) Injected JS had no effect on ROR logout button
* **🐞Fix** (Enterprise) On narrow screens, the YAML editor showed buttons twice ### What's new in 1.18.1
* **🐞Fix** (Elasticsearch) Reindex requests failed for a regression in indices extraction
* **🐞Fix** (Elasticsearch) Groups rule erratically failed
* **🐞Fix** (Elasticsearch) JWT claims can now contain special characters
* **🧐Enhancement** (Elasticsearch) Better ACL History logging
* **🧐Enhancement** (Elasticsearch) QueryLogSerializer and old custom log serializers work again
* **🐞Fix** (PRO/Enterprise) ReadonlyREST icon in Kibana was white on white
* **🐞Fix** (Enterprise) SAML connectors could not be disabled
* **🐞Fix** (Enterprise) SAML connector "buttonName" didn't work ### What's new in 1.18.0
* **🚀New** (unspecified) Support for Elasticsearch &amp; Kibana 7.0.1
* **🧐Enhancement** (Elasticsearch) empty array values in settings are invalid
* **🐞Fix** (Elasticsearch) arbitrary x-cluster search referencing local cluster
* **🐞Fix** (Elasticsearch) ArrayOutOfBoundException on snapshot operations
* **🧐Enhancement** (PRO/Enterprise) History cleaning can now be disabled ("clearSessionOnEvents") ### What's new in 1.17.7
* **🚀New** (unspecified) Support for Elasticsearch 7.0.0 (Kibana is coming soon)
* **🧐Enhancement** (Elasticsearch) rewritten LDAP connector
* **🧐Enhancement** (Elasticsearch) new core written in Scala is now GA
* **🐞Fix** (Enterprise) devtools requests now honor the currently selected tenancy
* **🐞Fix** (Enterprise/PRO) Fix "connectorsService" error in installation ### What's new in 1.17.5
* **🚀New** (unspecified) Support for Kibana/Elasticsearch 6.7.1
* **🧐Enhancement** (Enterprise &gt;= Kibana 6.6.0) Multiple SAML identity provider
* **🐞Fix** (Enterprise/PRO) Don't pass auth headers back to the browser
* **🐞Fix** (Enterprise/PRO) Missing null check caused error in reporting (CSV)
* **🐞Fix** (Enterprise) Don't reject requests if SAML groups are not configured
* **🐞Fix** (unspecified) filter/fields rules not working in msearch (in 6.7.x)
* **🧐Enhancement** (unspecified) Print whole LDAP search query in debug log ### What's new in 1.17.4
* **🚀New** (unspecified) Support for Kibana/Elasticsearch 6.7.0
* **🧐Enhancement** (PRO/Enterprise) JWT query param is the preferred credentials provider
* **🧐Enhancement** (PRO/Enterprise) admin users can use indices management
* **🧐Enhancement** (PRO/Enterprise) ro users can dismiss telemetry form
* **🐞Fix** (unspecified) Audit logging in 5.1.x now works again
* **🐞Fix** (unspecified) unpredictable behaviour of "filter" and "fields" when using external auth
* **🐞Fix** (unspecified) LDAP ConcurrentModificationException
* **🐞Fix** (unspecified) Audit logging in 5.1.x now works again
* **🐞Fix** (PRO/Enterprise) JWT deep-link works again ### What's new in 1.17.3 1.17.2 went unreleased, all changes have been merged in 1.17.3 directly
* **🐞Fix** (Enterprise) Tenancy selector showing if user belonged to one group
* **🐞Fix** (PRO/Enterprise) RW buttons not hiding for RO users in React Kibana apps
* **🐞Fix** (Enterprise) Tenancy templating now works much more reliably
* **🐞Fix** (Enterprise) Missing tenancy selector icon after switching tenancy
* **🐞Fix** (PRO/Enterprise) barring static files requests caused sudden logout
* **🐞Fix** (unspecified) Numerous fixes to better support Kibana 6.6.x
* **🐞Fix** (unspecified) Critical fixes in new Scala core
* **🐞Fix** (unspecified) Exception in reindex requests caused tenancy templating to fail
* **🧐Enhancement** (unspecified) Bypass cross-cluster search logic if single cluster ### What's new in 1.17.1
* **🐞Fix** (PRO/Enterprise) SAML now works well in 6.6.x
* **🐞Fix** (PRO/Enterprise) "undefined" authentication error before login
* **🐞Fix** (Enterprise) Default space creation failures for new tenants
* **🐞Fix** (Enterprise) Icons/titles CSS misalignment in sidebar (Firefox)
* **🧐Enhancement** (Enterprise) UX: Larger tenancy selector
* **🐞Fix** (Enterprise) Privilege escalation when changing tenancies under monitoring
* **🐞Fix** (Elasticsearch) compatibility fixes to support new Kibana features
* **🧐Enhancement** (Elasticsearch) New core and LDAP connector written in Scala is finished, now under QA. ### What's new in 1.17.0
* **🚀New** (unspecified) Support for Kibana/Elasticsearch 6.6.0, 6.6.1
* **🚀New** (unspecified) Internode SSL (ES 6.3.x onwards)
* **🧐Enhancement** (PRO/Enterprise) UI appearence
* **🧐Enhancement** (unspecified) Made HTTP Connection configurable (PR \#410)
* **🐞Fix** (unspecified) slow boot due to SecureRandom waiting for sufficient entropy
* **🐞Fix** (unspecified) Enable kibana\_access:ro to create short urls in es6.3+ (PR \#408) ### What's new in 1.16.34
* **🧐Enhancement** (unspecified) X-Forwarded-For header in printed es logs ("XFF")
* **🧐Enhancement** (unspecified) kibana_index: ".kibana_@{user}" when user is "John Doe" becomes .kibana\_john\_doe
* **🐞Fix** (Enteprise) parse SAML groups from assertion as array of strings
* **🐞Fix** (Enteprise) SAMLRequest in location header was URLEncoded twice, broke on some IdP
* **🐞Fix** (PRO/Enteprise) "cookiePass" works again, no more need for sticky cookies in load balancers!
* **🐞Fix** (PRO/Enteprise) fix redirect loop with JWT deep linking when JWT token expires
* **🧐Enhancement** (PRO/Enteprise) fix audit demo page CSS
* **🧐Enhancement** (Enteprise) SAML more configuration parameters available
* **🚀New** (PRO/Enteprise) set ROR to debug mode (readonlyrest\_kbn.logLevel: "debug") ### What's new in 1.16.33
* **🐞Fix** (PRO/Enteprise) compatibility problems with older Kibana versions
* **🐞Fix** (PRO/Enteprise) compatibility problems with OSS Kibana version ### What's new in 1.16.32
* **🚀New** (unspecified) "kibanaIndexTemplate": default dashboards and spaces for new tenants
* **🧐Enhancement** (unspecified) Support for ES/Kibana 6.5.4
* **🧐Enhancement** (unspecified) Upgraded LDAP library
* **🧐Enhancement** (Enterprise) Now tenants save their CSV exports in their own reporting index
* **🐞Fix** (PRO/Enteprise) Support passwords that start and/or end with spaces
* **🐞Fix** (PRO/Enterprise) Now reporting works again ### What's new in 1.16.31
* **🧐Enhancement** (unspecified) Support for ES/Kibana 6.5.2, 6.5.3
* **&lt;unknown&gt;** (unspecified) : Laid out the foundation for LDAP HA support ### What's new in 1.16.29
* **🧐Enhancement** (unspecified) Support for ES/Kibana 6.4.3
* **🚀New** (PRO/Enterprise) configurable server side session duration
* **🚀New** (unspecified) \[LDAP\] High Availability: Round Robin or Failover ### What's new in 1.16.28
* **🧐Enhancement** (unspecified) Support for ES/Kibana 6.4.2
* **🐞Fix** (Enterprise) Multi tenancy: sometimes changing tenancy would not change kibana index
* **🐞Fix** (Enterprise/PRO) Avoid echoing Base64 encoded credentials in login form error message
* **🧐Enhancement** (Enterprise/PRO) Remove latest search/visualization/dashboard history on logout
* **🧐Enhancement** (Enterprise/PRO) Clear transient authentication cookies on login error to avoid authentication deadlocks
* **🐞Fix** (unspecified) : External JWT verification may throw ArrayOutOfBoundException
* **&lt;unknown&gt;** (unspecified) : Laid out the foundation for internode SSL transport (port 9300) ### What's new in 1.16.27
* **🚀New** (unspecified) \[JWT\] external validator: it's now possible to avoid storing the private key in settings
* **🧐Enhancement** (unspecified) Support for ES/Kibana 6.4.1
* **🧐Enhancement** (unspecified) Rewritten big part of ES plugin [documentation](https://github.com/beshu-tech/readonlyrest-docs/blob/master/elasticsearch.md)
* **🧐Enhancement** (unspecified) SAML Single log out flow
* **🐞Fix** (Enterprise/PRO) [cookiePass](https://github.com/beshu-tech/readonlyrest-docs/blob/master/kibana.md#common-cookie-encryption-secret) works again, but only for Kibana 5.x. Newer Kibana needs sticky sessions in LB.
* **🧐Enhancement** (Enterprise/PRO) much faster logout ### What's new in 1.16.26
* **🐞Fix** (PRO/Enterprise) bugs during plugin packaging and installation process ### What's new in 1.16.25
* **🚀New** (unspecified) Users rule: easily restrict external authentication to a list of users
* **🧐Enhancement** (unspecified) Support for ES 5.6.11
* **🐞Fix** (Enterprise/PRO) Error 404 when logging in with older versions of Kibana ### What's new in 1.16.24
* **🚀New** (Enterprise) SAML Authentication
* **🚀New** (unspecified) Support for Elasticsearch and Kibana 6.4.0
* **🚀New** (unspecified) Headers rule now split in headers\_or and headers\_and
* **🧐Enhancement** (unspecified) Headers rule now allows wildcards
* **🚀New** (Enterprise) Multi-tenancy now works also with JSON groups provider
* **🐞Fix** (unspecified) Multi-tenancy (Enterprise) incoherent initial kibana\_index and current group ### What's new in 1.16.23
* **🧐Enhancement** (unspecified) Support for Elastic Stack 6.3.1 and 5.6.10
* **🚀New** (Enterprise) Custom CSS injection for Kibana
* **🚀New** (Enterprise) Custom Javascript injection for Kibana
* **🚀New** (PRO/Enterprise) access paths without need to login (i.e. /api/status)
* **🐞Fix** (PRO/Enterprise) Navigating to X-Pack APM caused hidden Kibana apps to reappear ### What's new in 1.16.22
* **🚀New** (unspecified) map LDAP groups to local groups (a.k.a. role mapping)
* **🐞Fix** (Elasticsearch) wildcard aliases resolution not working in "indices" rule.
* **🧐Enhancement** (unspecified) it is now possible now to use JDK 9 and 10
* **🐞Fix** (PRO/Enterprise) wait forever for login request (i.e.  slow LDAP servers)
* **🐞Fix** (PRO/Enterprise) add spinner and block UI if login request is being sent
* **🐞Fix** (PRO/Enterprise) if user is logged out because of LDAP cache expiring + slow authentication, redirect to login.
* **🐞Fix** (PRO/Enterprise) let RO users delete/edit search filters ### What's new in 1.16.21
* **🚀New** (unspecified) Introducing support for Elasticsearch and Kibana v6.3.0
* **🐞Fix** (Enterprise) multi tenancy - switching tenancy does not always switch kibana index ### What's new in 1.16.20 ## ReadonlyREST PRO/Enterprise for Kibana
* **🧐Enhancement** (unspecified) : when login, forward "elasticsearch.requestHeadersWhitelist" headers. (useful for "headers" rule  and "proxy\_auth" to work well.) ## ReadonlyREST for Elasticsearch
* **🚀New** (unspecified) : DLS (with dynamic variables suppoort) Thanks [DataSweet](http://www.datasweet.fr/)!
* **🚀New** (unspecified) : Field level security
* **🚀New** (unspecified) : Snapshot, Repositories, Headers
* **🧐Enhancement** (unspecified) : custom audit serializers: the request content is available
* **🐞Fix** (unspecified) readonlyrest.yml path discovery
* **🐞Fix** (unspecified) LDAP available groups discovery (tenancy switcher) corner cases
* **🐞Fix** (unspecified) : auth\_key\_sha1, auth\_key\_sha256 hashes in settings should be case insensitive
* **🐞Fix** (unspecified) : LDAP authentication didn't work with local group
