## VanillaBP Business Cockpit adapter for Camunda 8

This adapter is what lets the [VanillaBP Business Cockpit](https://github.com/vanillabp/business-cockpit)
show the user tasks and the business cases of an application whose workflows run on
[Camunda 8](https://camunda.com/platform/). It is a cockpit adapter, not a BPMS adapter: the cluster
belongs to the [VanillaBP Camunda 8 adapter](https://github.com/vanillabp/camunda8-adapter), and what
this artifact adds is a pair of ears. It runs inside an application on
[VanillaBP](https://www.vanillabp.io) Version 2. A Camunda 8 cluster tells nobody what it is doing
unless it is asked to, so this adapter writes listeners into the models you deploy, serves the jobs
those listeners produce, asks your application what a task or a case is about, and hands the result to
the cockpit server.

Everything which is the same whichever engine you run on belongs to the cockpit itself: the transports to
the cockpit server, the `@UserTaskDetailsProvider` and `@WorkflowDetailsProvider` methods, the templates
the titles are rendered from. It is documented in the
[Business Cockpit wiki](https://github.com/vanillabp/business-cockpit/wiki): the two transports under
[Connecting a workflow module](https://github.com/vanillabp/business-cockpit/wiki/Connecting-a-workflow-module),
the two provider methods under
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit/wiki/Reporting-workflows-and-user-tasks),
and the templates under
[Templates](https://github.com/vanillabp/business-cockpit/wiki/Templates). Read those first. This wiki
adds what a user of the Camunda 8 half has to know:

1. [Getting started](#getting-started)<br>
   The one dependency per platform, which release line to pick, and what has to be there already.
1. [Configuration](Configuration)<br>
   Every key the cockpit reads, and the version-1 key it replaces.
1. [What this adapter writes into your BPMN](#what-this-adapter-writes-into-your-bpmn)<br>
   The listeners it adds, where they sit and what each of them reports.
1. [Migrating from Version 1](Migrating-from-version-1)<br>
   What changes for an application which ran the version-1 cockpit adapter, and why its first
   deployment produces a new process version.

## Getting started

Your application already runs on VanillaBP 2 with the Camunda 8 adapter and already has an outbox store.
Everything the cockpit observes is written into the store the workflow aggregate it is about lives in,
and sent afterwards, so nothing is lost when the cockpit server is down and nothing is reported for a
workflow which was rolled back. An application whose aggregates live in more than one store is fine:
each report goes into the store of the case it belongs to.

Your cluster needs secondary storage, which the Camunda 8 adapter requires anyway. Everything the cockpit
is told about a task or a workflow is read from that storage rather than from the engine, so a cluster
which cannot be searched serves the cockpit nothing.

### Which release line

This adapter is published once per Camunda 8 minor, the same way the VanillaBP Camunda 8 adapter is,
because the client a build was compiled against is the lowest cluster version that build accepts. Pick the
line of the adapter you run and let [Renovate](https://docs.renovatebot.com/) keep it there:

```json
{
  "extends": ["github>vanillabp/businesscockpit-camunda8-adapter//renovate/camunda8-lines.json"]
}
```

The versions below are the snapshots of the current GA line; a release carries its line, for example
`0.9.0-8.9`.

### Spring Boot

One dependency; it pulls in the platform-neutral half of the cockpit adapter:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda8-adapter-spring-boot</artifactId>
  <version>0.9.0-SNAPSHOT</version>
</dependency>
```

### Quarkus

Both halves are Quarkus extensions, so both are added explicitly:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>extensions-commons-quarkus</artifactId>
  <version>0.4.1-SNAPSHOT</version>
</dependency>
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda8-adapter-quarkus</artifactId>
  <version>0.9.0-SNAPSHOT</version>
</dependency>
```

### The smallest configuration which works

Where the cockpit server is, and what the cockpit has to know about your workflow module:

```yaml
vanillabp:
  cockpit:
    rest:
      base-url: http://localhost:8080
  workflow-modules:
    taxi-ride:
      cockpit:
        workflow-module-uri: http://localhost:8081/taxi-ride
        ui-uri-type: WEBPACK_MF_REACT
        ui-uri-path: /remoteEntry.js
        i18n-languages:
          - en
          - de
        bpmn-description-language: en
```

Every key is described on the [Configuration](Configuration) page, and a gap in this section ends the boot
with a message naming the key which fills it.

Nothing is configured per adapter id. The Camunda 8 half reads what it needs about a cluster out of
`vanillabp.adapters.<id>.*`, which the Camunda 8 adapter already owns, and adds no key of its own. Two
configured Camunda 8 adapter ids are two clusters, and both are watched: what the cockpit is told carries
the id of the cluster the workflow runs on, which is what keeps a migration between two clusters apart.

Which ids those are is VanillaBP's own answer, the same one the Camunda 8 adapter builds its clients
for, so an id which stands only in `prioritized-adapters` is watched like any other. Each cluster is
watched through workers of its own, subscribing to the job types that cluster's own models carry - the
adapter says which cluster a deployment belongs to, so nothing is worked out from the identifiers in a
model, which two clusters may spell differently.

## What this adapter writes into your BPMN

### The listeners it adds

Your BPMN files on disk are not touched. What is changed is the model on its way to the cluster, after
VanillaBP's own adapter has wired it, so what the cluster stores carries three kinds of listener of the
cockpit:

| Where | Kind | Event types | Type |
|---|---|---|---|
| every Camunda user task | `zeebe:taskListener` | `creating`, `canceling`, `completing` | `io.vanillabp.businesscockpit:<external form reference>` |
| every start event of the process | `zeebe:executionListener` | `end` | `io.vanillabp.businesscockpit:<bpmn process id>` |
| the process itself | `zeebe:executionListener` | `end` | `io.vanillabp.businesscockpit:<bpmn process id>` |

All of them carry `retries="0"`. A report which cannot be written is a defect somebody has to look at, and
an incident is how a cluster says so; completing the job anyway would let the workflow run on while the
cockpit loses the event.

The task listeners are byte-for-byte what Version 1 wrote, down to where they are inserted among the
listeners already on the task. The listener at the start event is new, and it is the reason a Version 1
application deploys a new process version once, which
[Migrating from Version 1](Migrating-from-version-1) describes.

Under `use-prefix` name-clash avoidance the listener types carry the prefixed identifiers, exactly as the
adapter's own job types do, and what the cockpit is told carries the plain ones your application wrote.

A BPMN process which no `@WorkflowService` class of your application claims gets no listeners at all. A
listener without retries whose job nobody serves would stop such a workflow where it sits, and there is no
business case to report for it either.

### What each of them reports

```mermaid
sequenceDiagram
    participant C as Camunda 8 cluster
    participant W as Cockpit worker
    participant O as Outbox
    participant D as Outbox dispatcher
    participant A as Your details provider
    participant S as Cockpit server
    C->>W: listener job (the transition waits)
    W->>O: one entry, own transaction
    W->>C: job completed
    D->>C: what is this task now?
    D->>A: enrich it
    A-->>D: details, aggregate saved
    D->>S: report
```

A worker does as little as it can, because the transition the job belongs to waits for it: it writes one
entry and completes the job. Everything the cockpit shows is read afterwards, while that entry is
dispatched, so a report carries the current state rather than the state at the moment of the event, and
repeated changes of one task collapse into one report.

The `end` listener of a start event reports the workflow as created, the one at the process reports it as
completed, and the three task listeners report a user task as created, cancelled and completed.

Terminating an instance is the case Camunda 8 has no listener for before 8.10, and what the cockpit then
hears is exactly this: the user tasks of that workflow arrive as cancelled, because their `canceling`
listener does run, while nothing arrives about the workflow itself - no completion either, since the
`end` listener of a process does not run when the instance is cancelled. So the cockpit keeps showing
such a case as it last heard about it, with its task list emptied, until the `canceled` execution
listener of 8.10 can be wired.

A process started by a call activity reports nothing of its own. It carries the same workflow aggregate as
the workflow which called it, and that workflow is the business case; a user task inside it is reported as
a task of that case.

### What it reads back

`aggregateChanged` and `getUserTask` search the cluster's secondary storage for the workflows and the user
tasks of one aggregate. That storage is written by an exporter which runs behind the engine, so a workflow
started in the very transaction which reports the change is not searchable yet: nothing is reported for it,
and a line in the log says so. Nothing is missing in that case, because the workflow's own start is
reported by the start-event listener anyway.

The same lag is answered differently while a report is dispatched. There the entry is simply given back to
the outbox and dispatched again a moment later, until the exporter caught up or the outbox gives up
(`vanillabp.outbox.block-after-attempts`).

## Supported cluster versions

A build of this adapter is compiled against the Camunda client its release line pins, and Camunda
promises a client against clusters of its own version and newer. The client is therefore the lowest cluster
version a line accepts. The lines and their clients are listed in the
[README](https://github.com/vanillabp/businesscockpit-camunda8-adapter#release-lines) of the repository.
