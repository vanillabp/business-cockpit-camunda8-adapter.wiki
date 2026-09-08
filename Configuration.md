Every key the Business Cockpit reads lives below the two locations VanillaBP reserves for an extension:

```
vanillabp.extensions.business-cockpit.<key>
vanillabp.workflow-modules.<moduleId>.extensions.business-cockpit.<key>
```

A workflow module's value wins per key, and the module keeps whatever the global section says about the
rest, so a setting which is the same everywhere is written once at the top.

The Camunda 8 half of the cockpit adds no key of its own. What it has to know about a cluster is the
tenant a workflow module is deployed under, how long a listener job stays locked for its worker and where
the cluster is; it reads all of that from `vanillabp.adapters.<id>.*`, which the
[VanillaBP Camunda 8 adapter](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration) owns.
Configure the cluster there, and the cockpit follows. The lock of its workers is the `job-timeout` of the
adapter respectively of the workflow module, because one worker serves a job type across every process
using it and a lock resolved per process would be several.

There is one thing about your cluster the cockpit insists on, and the adapter insists on it too: it has to
have secondary storage (`camunda.data.secondary-storage.type`). Everything the cockpit is told about a
task or a workflow is read from there, so a cluster which cannot be searched serves the cockpit nothing.

One key of the outbox is worth knowing here. A report of something which just happened is dispatched
before the cluster made it searchable, and the extension then hands the entry back to be dispatched a
moment later. `vanillabp.outbox.block-after-attempts` bounds that waiting: with its default of fifty
attempts a report survives a cluster which is a minute and a half behind, and is blocked afterwards
rather than repeated forever.

1. [Where the reports go](#where-the-reports-go)<br>
   The cockpit server's address, or the Kafka brokers, and the templates.
1. [What a workflow module tells the cockpit](#what-a-workflow-module-tells-the-cockpit)<br>
   Where the module answers, how its forms are served and in which languages it reports.
1. [The version 1 keys and what they became](#the-version-1-keys-and-what-they-became)<br>
   Every key of the version-1 adapter with its successor, or with the reason it has none.

## Where the reports go

Exactly one transport is configured. Neither of them, or both, ends the boot with a message naming the
keys of both.

| Key | What it is |
|---|---|
| `rest.base-url` | The address of the cockpit server's BPMS API, and with it the choice of the REST transport |
| `rest.username` | The user of the basic authentication the server expects, where it expects one |
| `rest.password` | The password belonging to it |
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

## The version 1 keys and what they became

Version 1 of the Business Cockpit configured the same things below `vanillabp.cockpit` and
`vanillabp.workflow-modules.<id>.cockpit`.

| Version 1 | Version 2 |
|---|---|
| `vanillabp.cockpit.rest.base-url` | `vanillabp.extensions.business-cockpit.rest.base-url` |
| `vanillabp.cockpit.rest.authentication.username` | `vanillabp.extensions.business-cockpit.rest.username` |
| `vanillabp.cockpit.rest.authentication.password` | `vanillabp.extensions.business-cockpit.rest.password` |
| `vanillabp.cockpit.rest.authentication.basic` | gone; a user name and a password are sent as basic authentication and there is no second scheme to choose between |
| `vanillabp.cockpit.rest.authentication.oauth.*` | gone |
| `vanillabp.cockpit.rest.connect-timeout` | gone |
| `vanillabp.cockpit.rest.read-timeout` | gone |
| `vanillabp.cockpit.rest.log` | gone |
| `vanillabp.cockpit.rest.proxy.host`, `.port`, `.username`, `.password` | gone |
| `vanillabp.cockpit.rest.verify-ssl` | gone |
| `vanillabp.cockpit.rest.ssl-truststore-filename` | gone |
| `vanillabp.cockpit.rest.ssl-truststore-password` | gone |
| `vanillabp.cockpit.rest.additional-get-parameters.<name>` | gone |
| `vanillabp.cockpit.rest.retry.enabled`, `.max-attempts`, `.period`, `.max-period` | `vanillabp.outbox.*`, which is where a report waiting to be repeated is configured now |
| `vanillabp.cockpit.kafka.topics.user-task` | `vanillabp.extensions.business-cockpit.kafka.topics.user-task` |
| `vanillabp.cockpit.kafka.topics.workflow` | `vanillabp.extensions.business-cockpit.kafka.topics.workflow` |
| `vanillabp.cockpit.kafka.topics.workflow-module` | `vanillabp.extensions.business-cockpit.kafka.topics.workflow-module` |
| `vanillabp.cockpit.kafka.group-id-suffix` | gone |
| `vanillabp.cockpit.template-loader-path` | `vanillabp.extensions.business-cockpit.template-loader-path` |
| `vanillabp.workflow-modules.<id>.cockpit.workflow-module-uri` | `vanillabp.workflow-modules.<id>.extensions.business-cockpit.workflow-module-uri` |
| `vanillabp.workflow-modules.<id>.cockpit.ui-uri-type` | `…extensions.business-cockpit.ui-uri-type` |
| `vanillabp.workflow-modules.<id>.cockpit.ui-uri-path` | `…extensions.business-cockpit.ui-uri-path` |
| `vanillabp.workflow-modules.<id>.cockpit.i18n-languages` | `…extensions.business-cockpit.i18n-languages` |
| `vanillabp.workflow-modules.<id>.cockpit.bpmn-description-language` | `…extensions.business-cockpit.bpmn-description-language` |
| `vanillabp.workflow-modules.<id>.cockpit.group-hierarchy` | `…extensions.business-cockpit.group-hierarchy.<group>` |
| `vanillabp.workflow-modules.<id>.cockpit.template-path` | `…extensions.business-cockpit.template-path` |
| `vanillabp.cockpit.jwt.hmacSHA256-base64` | gone |
| `vanillabp.cockpit.jwt.cookie.*` | gone |
| `vanillabp.cockpit.user-tasks-enabled` | gone |
| `vanillabp.cockpit.workflow-list-enabled` | gone |
| `vanillabp.workflow-modules.<id>.cockpit.group-hierarchy-bean-name` | gone |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit.bpmn-description-language` | no key per workflow; the module's `…extensions.business-cockpit.bpmn-description-language` counts for all of them |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit.i18n-languages` | no key per workflow; the module's `…extensions.business-cockpit.i18n-languages` counts for all of them |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.cockpit.template-path` | no key per workflow; the module's `…extensions.business-cockpit.template-path` counts for all of them |
| `vanillabp.workflow-modules.<id>.workflows.<wf>.user-tasks.<task>.cockpit.template-path` | no key per user task; the module's `…extensions.business-cockpit.template-path` counts for all of them |
| `workerId` | gone |
| `vanillabp.workflow-modules.<id>.adapters.camunda8.workflow-visibility-timeout` | gone; nothing waits for the cluster inside a business transaction any more, see below |
| `io.vanillabp.businesscockpit.tasklistener.prefixes` | gone; a job type of this extension is recognized by its own prefix and nothing has to be listed |
| `io.vanillabp.businesscockpit.executionlistener.prefixes` | gone, for the same reason |

The keys marked gone are keys the version-1 adapter has and version 2 has not. Most of them described the
connection to the cockpit server: the connect and read timeouts, the request log, the proxy, the truststore,
the switch which turned certificate checking off, and the parameters version 1 appended to every GET. The
version-2 client is configured with an address, a user and a password, and everything else about the
connection is the platform's - a proxy and a truststore are set up for the application rather than for one of
its clients. An application which cannot reach its cockpit server without one of those settings should say so
on the [Business Cockpit](https://github.com/vanillabp/business-cockpit) repository: the client belongs to the
neutral half, so a key it needs is added there and not here. The same holds for `kafka.group-id-suffix`, which
named a consumer group; the extension only sends. `user-tasks-enabled` and
`workflow-list-enabled` switched the two halves of the cockpit off; an application which wants neither
leaves the extension out of its dependencies instead. `group-hierarchy-bean-name` pointed at a bean
building the group hierarchy, which is written as configuration now under `group-hierarchy.<group>`. The
`jwt` keys were bound by the version-1 adapter and never used by it; the cockpit server configures its
own tokens. `workerId` was a property of the application rather than of the cockpit, and it named the
instance a report came from; the extension takes the host name for that and asks for nothing.

Two levels of the version-1 configuration have no counterpart at all: a key written per workflow
(`workflows.<wf>.cockpit.*`) and one written per user task (`user-tasks.<task>.cockpit.template-path`).
The extension reads its keys globally and per workflow module, so an application which described its
workflows one by one moves those values up to the module. If several workflows of one module really
disagree about a language or a template path, say so on the
[Business Cockpit](https://github.com/vanillabp/business-cockpit) repository: the levels are the neutral
half's to add, not this one's.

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
