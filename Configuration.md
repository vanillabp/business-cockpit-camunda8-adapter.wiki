Every key the Business Cockpit reads lives below the two locations VanillaBP reserves for an extension:

```
vanillabp.extensions.business-cockpit.<key>
vanillabp.workflow-modules.<moduleId>.extensions.business-cockpit.<key>
```

A workflow module's value wins per key, and the module keeps whatever the global section says about the
rest, so a setting which is the same everywhere is written once at the top.

1. [What the Camunda 8 half reads](#what-the-camunda-8-half-reads)<br>
   The keys of the cluster it listens to, all of them the adapter's own.
1. [Where the reports go](#where-the-reports-go)<br>
   The cockpit server's address, or the Kafka brokers, and the templates.
1. [What a workflow module tells the cockpit](#what-a-workflow-module-tells-the-cockpit)<br>
   Where the module answers, how its forms are served and in which languages it reports.
1. [The version 1 keys and what they became](#the-version-1-keys-and-what-they-became)<br>
   Every key of the version-1 adapter with its successor, or with the reason it has none.

## What the Camunda 8 half reads

The Camunda 8 half of the cockpit adds no key of its own. What it has to know about a cluster is where
that cluster is, which tenant a workflow module is deployed under, how long a listener job stays locked
for its worker and how that worker polls; it reads all of that from `vanillabp.adapters.<id>.*`, which
the [VanillaBP Camunda 8 adapter](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration) owns.
Configure the cluster there, and the cockpit follows.

The lock of its workers is `job-timeout`, asked at the workflow module respectively at the adapter,
because one worker serves a job type across every process using it and a lock resolved per process would
be several. `stream-enabled`, `poll-interval` and `request-timeout` are never set on a worker of the
cockpit: the adapter puts them on the client it builds, every worker of that client inherits them, and an
environment variable can still overrule them there. `stream-timeout` has no such client-wide setting, so
the cockpit's workers read it from the adapter's configuration themselves. Either way, an application
which tuned its adapter tuned the cockpit's workers with it.

There is one thing about your cluster the cockpit insists on, and the adapter insists on it too: it has to
have secondary storage (`camunda.data.secondary-storage.type`). Everything the cockpit is told about a
task or a workflow is read from there, so a cluster which cannot be searched serves the cockpit nothing.

One key of the outbox is worth knowing here. A report of something which just happened is dispatched
before the cluster made it searchable, and the extension then hands the entry back to be dispatched a
moment later. `vanillabp.outbox.block-after-attempts` bounds that waiting: with its default of fifty
attempts a report survives a cluster which is a minute and a half behind, and is blocked afterwards
rather than repeated forever.

## Where the reports go

Exactly one transport is configured. Neither of them, or both, ends the boot with a message naming the
keys of both.

| Key | What it is |
|---|---|
| `rest.base-url` | The address of the cockpit server's BPMS API, and with it the choice of the REST transport |
| `rest.username` | The user of the basic authentication the server expects, where it expects one |
| `rest.password` | The password belonging to it |
| `rest.authentication.oauth.base-url` | Where tokens are issued, and with it the choice of the client-credentials flow |
| `rest.authentication.oauth.client-id`, `…client-secret` | The client the token is asked for |
| `rest.authentication.oauth.basic` | `true` sends the client in an `Authorization` header instead of in the token request |
| `rest.connect-timeout`, `rest.read-timeout` | How long connecting and answering may take, e.g. `1500ms` or `PT20S` |
| `rest.proxy.host`, `rest.proxy.port` | The HTTP proxy the cockpit server is reached through |
| `rest.proxy.username`, `rest.proxy.password` | The user that proxy expects, where it expects one |
| `rest.verify-ssl` | `false` switches the certificate check off altogether |
| `rest.ssl-truststore-filename`, `rest.ssl-truststore-password` | The PKCS12 file the server's certificate is checked against |
| `kafka.bootstrap-servers` | The brokers, and with them the choice of the Kafka transport |
| `kafka.topics.user-task` | The topic user-task reports go to |
| `kafka.topics.workflow` | The topic workflow reports go to |
| `kafka.topics.workflow-module` | The topic a workflow module registers itself on |
| `kafka.properties.<name>` | Any further producer setting, handed to the client unchanged |
| `template-loader-path` | The directory the title templates are loaded from |

## What a workflow module tells the cockpit

These are usually written per workflow module, because that is what they are about.

| Key | What it is |
|---|---|
| `workflow-module-uri` | Where the module answers the cockpit's provider APIs |
| `ui-uri-type` | `EXTERNAL` or `WEBPACK_MF_REACT` |
| `ui-uri-path` | Where the module's forms are served from |
| `i18n-languages` | The languages titles are reported in, comma separated |
| `bpmn-description-language` | The language the names in the BPMN files are written in; mandatory without templates |
| `group-hierarchy.<group>` | Which groups a group stands for, comma separated |
| `template-path` | The segment this module contributes to the template lookup path |

A gap is reported at startup, and every gap of the application is reported in one boot, each line naming
the key which fixes it.

Three of these mean something for a single workflow as well, and one of them for a single user task.
Both levels stand INSIDE the module's own section, below `workflows`, and the most specific value wins
per key:

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      extensions:
        business-cockpit:
          i18n-languages: en,de
          workflows:
            TaxiRide:
              i18n-languages: fr
              template-path: rides
              user-tasks:
                approve:
                  template-path: approval
```

| Key | What it is |
|---|---|
| `workflows.<process>.i18n-languages` | The languages this workflow's titles are reported in |
| `workflows.<process>.bpmn-description-language` | The language this workflow's BPMN names are written in |
| `workflows.<process>.template-path` | The segment this workflow contributes to the template lookup path |
| `workflows.<process>.user-tasks.<task>.template-path` | The segment this user task contributes |

The module still says `i18n-languages` and `bpmn-description-language` itself; a workflow which
disagrees overrules it for its own reports.

## The version 1 keys and what they became

Version 1 of the Business Cockpit configured the same things below `vanillabp.cockpit` and
`vanillabp.workflow-modules.<id>.cockpit`.

| Version 1 | Version 2 |
|---|---|
| `vanillabp.cockpit.rest.base-url` | `vanillabp.extensions.business-cockpit.rest.base-url` |
| `vanillabp.cockpit.rest.authentication.username` | `vanillabp.extensions.business-cockpit.rest.username` |
| `vanillabp.cockpit.rest.authentication.password` | `vanillabp.extensions.business-cockpit.rest.password` |
| `vanillabp.cockpit.rest.authentication.basic` | gone; a user name and a password are sent as basic authentication and there is no second scheme to choose between |
| `vanillabp.cockpit.rest.authentication.oauth.base-url`, `.client-id`, `.client-secret`, `.basic` | the same keys below `vanillabp.extensions.business-cockpit` |
| `vanillabp.cockpit.rest.connect-timeout` | `…business-cockpit.rest.connect-timeout`, written as a span of time (`1500ms`, `PT20S`) instead of a number of milliseconds |
| `vanillabp.cockpit.rest.read-timeout` | `…business-cockpit.rest.read-timeout`, as a span of time as well |
| `vanillabp.cockpit.rest.log` | gone; the client logs through SLF4J, so the logging configuration switches it on - set the logger `io.vanillabp.cockpit.bpms.api.v1_1.BpmsApi` to DEBUG |
| `vanillabp.cockpit.rest.proxy.host`, `.port`, `.username`, `.password` | the same keys below `vanillabp.extensions.business-cockpit` |
| `vanillabp.cockpit.rest.verify-ssl` | `…business-cockpit.rest.verify-ssl` |
| `vanillabp.cockpit.rest.ssl-truststore-filename` | `…business-cockpit.rest.ssl-truststore-filename` |
| `vanillabp.cockpit.rest.ssl-truststore-password` | `…business-cockpit.rest.ssl-truststore-password` |
| `vanillabp.cockpit.rest.additional-get-parameters.<name>` | gone; it appended query parameters to GET requests, and every report is a POST |
| `vanillabp.cockpit.rest.retry.enabled`, `.max-attempts`, `.period`, `.max-period` | `vanillabp.outbox.*`, which is where a report waiting to be repeated is configured now |
| `vanillabp.cockpit.kafka.topics.user-task` | `vanillabp.extensions.business-cockpit.kafka.topics.user-task` |
| `vanillabp.cockpit.kafka.topics.workflow` | `vanillabp.extensions.business-cockpit.kafka.topics.workflow` |
| `vanillabp.cockpit.kafka.topics.workflow-module` | `vanillabp.extensions.business-cockpit.kafka.topics.workflow-module` |
| `vanillabp.cockpit.kafka.group-id-suffix` | gone; it made a consumer group unique, and the extension only produces |
| `vanillabp.cockpit.template-loader-path` | `vanillabp.extensions.business-cockpit.template-loader-path` |
| `vanillabp.workflow-modules.<id>.cockpit.workflow-module-uri` | `vanillabp.workflow-modules.<id>.extensions.business-cockpit.workflow-module-uri` |
| `vanillabp.workflow-modules.<id>.cockpit.ui-uri-type` | `…extensions.business-cockpit.ui-uri-type` |
| `vanillabp.workflow-modules.<id>.cockpit.ui-uri-path` | `…extensions.business-cockpit.ui-uri-path` |
| `vanillabp.workflow-modules.<id>.cockpit.i18n-languages` | `…extensions.business-cockpit.i18n-languages` |
| `vanillabp.workflow-modules.<id>.cockpit.bpmn-description-language` | `…extensions.business-cockpit.bpmn-description-language` |
| `vanillabp.workflow-modules.<id>.cockpit.group-hierarchy` | `…extensions.business-cockpit.group-hierarchy.<group>` |
| `vanillabp.workflow-modules.<id>.cockpit.template-path` | `…extensions.business-cockpit.template-path` |
| `vanillabp.cockpit.jwt.hmacSHA256-base64` | not part of the extension; those keys configured the workflow module's own security |
| `vanillabp.cockpit.jwt.cookie.*` | not part of the extension, for the same reason |
| `vanillabp.cockpit.user-tasks-enabled` | gone; a workflow module which is to report nothing leaves the extension unconfigured |
| `vanillabp.cockpit.workflow-list-enabled` | gone, for the same reason |
| `vanillabp.workflow-modules.<id>.cockpit.group-hierarchy-bean-name` | gone |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit.bpmn-description-language` | `…extensions.business-cockpit.workflows.<wf>.bpmn-description-language`, inside the module's own section |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit.i18n-languages` | `…extensions.business-cockpit.workflows.<wf>.i18n-languages` |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit.template-path` | `…extensions.business-cockpit.workflows.<wf>.template-path` |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.user-tasks.<task>.cockpit.template-path` | `…extensions.business-cockpit.workflows.<wf>.user-tasks.<task>.template-path` |
| `workerId` | gone |
| `spring.kafka.bootstrap-servers` (the application's own) | `…business-cockpit.kafka.bootstrap-servers`; the extension builds its own producer and reads it itself |
| `spring.kafka.producer.*` (the application's own) | `…business-cockpit.kafka.properties.*` |
| `vanillabp.workflow-modules.<id>.adapters.camunda8.workflow-visibility-timeout` | gone; nothing waits for the cluster inside a business transaction any more, see below |
| `vanillabp.workflow-modules.<id>.adapters.camunda8.use-tenants` | gone as a key of the cockpit; whether a workflow module lives in a tenant is `vanillabp.adapters.<id>.name-clash-avoidance` now, and its default `by-adapter` is what `use-tenants: true` was |
| `vanillabp.workflow-modules.<id>.adapters.camunda8.tenant-id` | `vanillabp.adapters.<id>.tenant-id`, the Camunda 8 adapter's own key; unset, the tenant is the workflow module id, as in version 1 |
| `…adapters.camunda8.task-timeout` (per workflow module, per workflow, per task) | `…adapters.<id>.job-timeout`, the adapter's own key, resolved at the same levels; the cockpit's workers ask it at the workflow module, one worker serving a job type across every process using it |
| `…adapters.camunda8.poll-interval` (per workflow module, per workflow, per task) | `vanillabp.adapters.<id>.poll-interval`, the adapter's own key, per adapter rather than per workflow or task |
| `…adapters.camunda8.poll-request-timeout` (same three levels) | `vanillabp.adapters.<id>.request-timeout`, the adapter's own key, per adapter |
| `…adapters.camunda8.stream-enabled` (same three levels) | `vanillabp.adapters.<id>.stream-enabled`, the adapter's own key, per adapter |
| `…adapters.camunda8.stream-timeout` (same three levels) | `vanillabp.adapters.<id>.stream-timeout`, the adapter's own key, per adapter |
| `io.vanillabp.businesscockpit.tasklistener.prefixes` | gone; a job type of this extension is recognized by its own prefix and nothing has to be listed |
| `io.vanillabp.businesscockpit.executionlistener.prefixes` | gone, for the same reason |

Everything version 1 knew about the connection to the cockpit server is still configurable: the OAuth
client-credentials flow, the connect and read timeouts, the proxy, the truststore and the switch which
turns the certificate check off. Only the spelling of the two timeouts changed, from a number of
milliseconds to a span of time (`1500ms`, `PT20S`).

`rest.log` is gone, because the logging configuration answers it: the client logs through SLF4J, so
setting the logger `io.vanillabp.cockpit.bpms.api.v1_1.BpmsApi` to DEBUG is what switches the requests
on. `rest.additional-get-parameters` appended query
parameters to GET requests, and every report is a POST. `kafka.group-id-suffix` named a consumer group,
and the extension only sends. `user-tasks-enabled` and `workflow-list-enabled` switched the two halves
of the cockpit off; a workflow module which is to report nothing leaves the extension unconfigured
instead, and the log says so while the application starts. `group-hierarchy-bean-name` pointed at a
bean building the group hierarchy, which is written as configuration now under `group-hierarchy.<group>`.
The `jwt` keys were never the extension's: they configured the workflow module's own security.
`workerId` was a property of the application rather than of the cockpit, and it named the instance a
report came from; the extension takes the host name for that and asks for nothing.

The five worker keys of version 1 (`task-timeout`, `poll-interval`, `poll-request-timeout`,
`stream-enabled`, `stream-timeout`) were the cockpit's own copy of what the Camunda 8 adapter already
configured, and version 2 reads the adapter's. A worker of the cockpit is a worker on the same cluster,
so it is opened the way the adapter opens its own. The three finer levels the four poll and stream keys
had are gone with them: those settings describe a connection rather than a task, and the adapter keeps
them per adapter id.

The two finer levels of version 1 are there as well, in a different place: what stood below
`vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit` now stands inside the module's own extension
section, below `workflows.<wf>`. That is where an extension's keys have to live - the VanillaBP core
reserves that section and hands over whatever is below it, while a key written outside it is one Quarkus
refuses because nothing declared it.

The Kafka connection is configured by the extension itself now rather than taken from the application's
Spring Kafka settings, which is why `kafka.bootstrap-servers` and `kafka.properties.*` exist. Version 1
also CONSUMED a Kafka topic which a Camunda 8 exporter wrote, as a second way of learning what the
cluster did; version 2 learns it from the listeners it puts into the models, so that receiver and
everything configuring it is gone.

`workflow-visibility-timeout` said how long version 1 would keep asking the cluster for a workflow it had
just been told about, inside the transaction of the caller. Version 2 asks once: a report of something the
cluster has not exported yet is handed back to the outbox and dispatched again later, and a change
reported for a workflow the cluster does not know yet is not reported at all and says so in the log -
which costs nothing, because such a workflow's own start is reported by this extension's start-event
listener. How long a report keeps coming back is `vanillabp.outbox.block-after-attempts`.

What else changes for an application coming from version 1 is on
[Migrating from Version 1](Migrating-from-version-1).
