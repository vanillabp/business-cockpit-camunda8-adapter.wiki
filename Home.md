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
   The listeners it adds, where they sit and what each of them reports, when a called process is a
   case of its own, and what `aggregateChanged` and `getUserTask` read back from the cluster.
1. [When a report takes longer than its lock](#when-a-report-takes-longer-than-its-lock)<br>
   What the cluster does with a report which outlives the lock of its listener job, what a
   lease costs a rolling upgrade, and what a details provider which never returns takes with it.
1. [When somebody suspends a workflow](#when-somebody-suspends-a-workflow)<br>
   How the cockpit finds a suspended workflow on Camunda 8.10, how late it shows it, and who it names
   as the person who did it.
1. [Which version of your model a report is about](#which-version-of-your-model-a-report-is-about)<br>
   What Camunda 8 delivers as the version, and how the `version` attribute of a details provider
   is matched against it.
1. [Migrating from Version 1](Migrating-from-version-1)<br>
   What changes for an application which ran the version-1 cockpit adapter, and why its first
   deployment produces a new process version.

## Getting started

Your application already runs on VanillaBP 2 with the Camunda 8 adapter and already has an outbox store.
Everything the cockpit observes is written into the store the workflow aggregate it is about lives in,
and sent afterwards, so nothing is lost when the cockpit server is down and nothing is reported for a
workflow which was rolled back. An application whose aggregates live in more than one store is fine:
each report goes into the store of the case it belongs to.

Your cluster needs secondary storage, which the Camunda 8 adapter requires anyway. A report of an event
is built from the listener job which carries it and needs nothing else. But `aggregateChanged` and
`getUserTask` read that storage for the workflows and the tasks of a case. The adapter also asks it
which case a called process belongs to, see [below](#a-called-process). On line 8.8 it asks for every
workflow whether another process called it.

### Which release line

This adapter is published once per Camunda 8 minor, the same way the VanillaBP Camunda 8 adapter is,
because the client a build was compiled against is the lowest cluster version that build accepts. Pick the
line of the adapter you run and let [Renovate](https://docs.renovatebot.com/) keep it there:

```json
{
  "extends": ["github>vanillabp/business-cockpit-camunda8-adapter//renovate/camunda8-lines.json"]
}
```

A release carries its line, for example `1.0.0-8.9`. The versions below are the release 1.0.0 of the
current GA line. Every line has a snapshot of its own as well, built from `main`, so you can try your
line before it is released. Until 1.0.0 is out, take that snapshot: the version of the pom on `main`,
followed by the line, for example `-8.10-SNAPSHOT`.

8.10 is the current GA line. Camunda released `8.10.0` on 2026-09-29, and a build without a profile
is this line. 8.8 and 8.9 are bugfix lines: they take fixes, and nothing which needs a newer
cluster. Only the 8.10 line reports a cancelled case, see
[what each of them reports](#what-each-of-them-reports).

Import the BOM of your platform (Spring Boot or Quarkus) first, then `io.vanillabp:vanillabp-bom` and
`io.vanillabp.businesscockpit:business-cockpit-bom`, as [Taking versions](https://github.com/vanillabp/adapter-platform-integration/wiki/Platform-integrations#taking-versions-the-platform-bom-first)
in the VanillaBP wiki explains. The cockpit adapter is not part of these BOMs, so its dependency below keeps a
version of its own.

### Spring Boot

One dependency; it pulls in the platform-neutral half of the cockpit adapter:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda8-adapter-spring-boot</artifactId>
  <version>1.0.0-8.10</version>
</dependency>
```

### Quarkus

The same one dependency; it is a Quarkus extension and it brings the neutral half, which is one too:

```xml
<dependency>
  <groupId>io.vanillabp.businesscockpit</groupId>
  <artifactId>businesscockpit-camunda8-adapter-quarkus</artifactId>
  <version>1.0.0-8.10</version>
</dependency>
```

### Protobuf

The Camunda client ships protocol code generated by protobuf (the gencode). Each generated class checks the
protobuf runtime when it is loaded, and it refuses a runtime older than its gencode. A newer runtime is fine. So
the `protobuf-java` your application runs must be at least as new as the gencode of the client of your line.

Read on 2026-11-13, for the clients the VanillaBP Camunda 8 adapter pins:

| Line | Client | Its gencode | `protobuf-java` the client's POM names |
|---|---|---|---|
| 8.8 | `8.8.46` | `4.31.1` | `4.31.1` |
| 8.9 | `8.9.28` | `4.33.6` | `4.33.6` |
| 8.10 | `8.10.9` | `4.34.2` | `4.36.2` |

This adapter pins `protobuf-java` for its own build only, at the number of the newest client. Its published POMs
name no protobuf, so your build decides. Spring Boot 4.1 and Quarkus 3.40 manage a protobuf newer than every
gencode above, and Spring Boot 4.0 manages none, so the client brings its own. With nothing else in your build you
need no pin.

You need one when your application gets an older `protobuf-java` from somewhere else, like another BOM (bill of
materials) or a library which brings its own protobuf. Then pin it in your own `dependencyManagement`, before the
platform BOM is imported, to the version the client's POM of your line names. For line 8.10:

```xml
<dependency>
  <groupId>com.google.protobuf</groupId>
  <artifactId>protobuf-java</artifactId>
  <version>4.36.2</version>
</dependency>
```

The cockpit's own protobuf messages follow the same rule. An application which reports through the Kafka
transport has `bpms-protobuf-api` on its classpath, and that artifact's gencode wants a runtime at least as new
as the protobuf version it was built with. If the runtime is too old for the Camunda client, the VanillaBP Camunda
8 adapter stops the boot with a message naming the version to pin. The full story is in the
[Camunda 8 adapter wiki](https://github.com/vanillabp/camunda8-adapter/wiki#protobuf-and-the-camunda-client).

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
        initiator-source: by-application
```

Every key is described on the [Configuration](Configuration) page, and a gap in this section ends the boot
with a message naming the key which fills it.

`initiator-source` has no default, and a reporting module without it does not start. Write
`by-application` where your details providers set the initiator themselves, which is the usual case,
and `system` where this module knows no action a user causes. Camunda 8 cannot answer it for you. A
listener job does not carry the user who started an instance, and the searchable storage does not hold
that user either. Nobody can work out later who caused a case, so a case which ran without an initiator
stays without one. [Configuration](Configuration#what-a-workflow-module-tells-the-cockpit) says where
else the key may stand.

A user task the cockpit shows still needs a method or a mark. VanillaBP ends the start when a task of a
process your application claims has no `@WorkflowTask` method. A `@UserTaskDetailsProvider` method does
not count, because it only says what the cockpit shows. Where your code has no method for a user task,
mark the task:

```yaml
vanillabp:
  workflow-modules:
    taxi-ride:
      workflows:
        TaxiRide:
          tasks:
            ConfirmRide:
              implemented-externally: true
```

`ConfirmRide` is the element id of the user task, and its task definition works too. The key and the
other places it may stand are described under
[Workflow tasks](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-task-something-else-serves).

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
| the process itself | `zeebe:executionListener` | `end`, and `cancel` from 8.10 on | `io.vanillabp.businesscockpit:<bpmn process id>` |

All of them carry `retries="1"`. That one retry is only for a delivery the gateway lost. Sometimes a
gateway cannot hand an activated job to the worker which asked for it. It then gives the job back to the
cluster with the retries the job had. A job with none would become an incident before the cockpit saw it,
and a user task would stay in `CREATING`. With one retry the job is simply handed out again.

A report which fails does not use that retry. The worker fails its job with no retries left, so the cluster
raises an incident at once and never repeats the report on its own. A report which cannot be written is a
defect somebody has to look at, and an incident is how a cluster says so. Completing the job anyway would
let the workflow run on while the cockpit loses the event.

The task listeners are what Version 1 wrote, down to where they are inserted among the listeners already
on the task. Only their retries differ: Version 1 wrote none. The listener at the start event is new, and
it is the reason a Version 1 application deploys a new process version once, which
[Migrating from Version 1](Migrating-from-version-1) describes.

The `cancel` listener is the second reason, and only a build of the 8.10 line writes it. Camunda 8 gained
that event type with 8.10 and takes it on the process element only. A cluster of line 8.8 or 8.9 would
refuse a model which carried it. Moving an application from the 8.9 build to the 8.10 build therefore
changes the bytes of every process once more, and the next deployment stores a new process version for it.
Workflows which were started before that deployment keep running on the version they began on, so a
cancellation of theirs stays unreported.

Under `use-prefix` name-clash avoidance the listener types carry the prefixed identifiers, exactly as the
adapter's own job types do, and what the cockpit is told carries the plain ones your application wrote.

Only a process your application claims gets these listeners. A `@WorkflowService` class claims a process
when it names it as its `bpmnProcess` or among its `secondaryBpmnProcesses`. So a process a call activity
starts counts too, as long as the service of the caller names it, and its user tasks are reported as
steps of the calling case.

Every other process gets no listener and is never reported. There are two kinds:

- A process your workflow module deploys but no `@WorkflowService` class claims. VanillaBP ends the start
  for such a process unless you mark it with
  `vanillabp.workflow-modules.<workflow module>.workflows.<bpmn process id>.implemented-externally: true`.
  The mark lets the start go on. It does not make the cockpit watch the process. The rule comes from
  VanillaBP itself and is described under
  [a process somebody else serves](https://github.com/vanillabp/adapter-platform-integration/wiki/Workflow-tasks#a-process-somebody-else-serves).
- A process somebody deployed to the cluster without VanillaBP. This adapter never sees its model.

A listener whose job nobody serves would stop such a workflow where it sits, and there is
no business case to report for it either. Whether a process is claimed is VanillaBP's answer, and the
adapter asks for it rather than working it out itself.
[(why)](https://github.com/vanillabp/business-cockpit-camunda8-adapter/blob/main/DECISIONS.md#25-only-a-process-a-workflow-service-claims-gets-listeners-and-vanillabp-says-which-those-are---extends-decision-5)

### What each of them reports

```mermaid
sequenceDiagram
    participant C as Camunda 8 cluster
    participant W as Cockpit worker
    participant A as Your details provider
    participant O as Outbox
    participant D as Outbox dispatcher
    participant S as Cockpit server
    C->>W: listener job (the transition waits)
    W->>A: enrich what the job says
    A-->>W: details
    W->>O: one entry, carrying the finished report
    W->>C: job completed
    D->>S: report
```

The report is put together while the job is being served, and the entry carries it. So a report says
what your case said at the moment of the event, and not what it says hours later when a cockpit server
which was down comes back. Everything it needs is already there: the job names the assignee, the
candidates and the two dates of the task, it names the version of the deployed process, and the BPMN
names come from the model this adapter deployed itself. The cluster is not asked a second time.

Your details provider runs there too, inside the listener job. The transition waits for it, so a provider
which takes a second makes the user task appear a second later. And a provider which throws fails the job,
which raises an incident, because the job is failed with no retries left. That is meant. A report is only read,
but what is read has to be right, and a defect which repetitions hide is a defect nobody fixes.

The way to the cockpit server is the other half, and it stays quiet. It runs over the outbox, so a cockpit
server which is down for ten minutes costs you no incident.

Waiting reports of one task still collapse into one. Where an entry of the same task is still waiting to
be sent, the newer report takes its place, so a backlog becomes one report per task with the newest
state rather than a flood of them.

The `end` listener of a start event reports the workflow as created, the one at the process reports it as
completed, and the three task listeners report a user task as created, cancelled and completed.

Terminating an instance is reported by the `cancel` listener at the process, which the 8.10 line has. The
user tasks of that workflow arrive as cancelled first, because their own `canceling` listener runs before
the cluster gets to the process. The case arrives as cancelled after them. Neither report is derived
from the other. Each thing says what happened to itself.

On line 8.8 and line 8.9 the case is the one thing which is never reported. Their clusters hand out no job
when an instance is terminated. The `end` listener of a process does not run then either, so no
completion arrives in its place. The user tasks still arrive as cancelled, so what a person sees is a case
with an empty task list which nothing ever closes. `GAPS.md` in the repository says what would close it.

A user task is also cancelled on its own, while the case it belongs to keeps running. An interrupting
boundary event on the task is the everyday way that happens: the cluster ends the task, its `canceling`
listener runs, and the cockpit hears that one task as cancelled. Nothing about the case is said at that
moment, which is right, because the case is still open work. It walks on to wherever the boundary event
leads, and it is reported when it gets there. The task is never reported as completed instead: the
cluster runs the `canceling` listener or the `completing` one, and that choice is its answer to what
happened.

None of this differs per release line. The three task listeners are the same construct on 8.8, on 8.9
and on 8.10, and the job of each names its event type with the same word, so a cancelled task reads the
same everywhere. The release line decides what a cancelled case says. About a cancelled task it decides
nothing.

Two ways of ending a workflow look like a cancellation and are not one, whichever line you run. A
terminate end event lets the `end` listener run and the instance reads as completed, so the case is
reported as completed. An interrupting event subprocess ends the instance the same way, and the cockpit
reports it as completed too. Nothing ended either of them from the outside. The model cleared the other
tokens away and ran the process to its end, and an instance which runs to its end is a completed one.
Camunda 7 answers the same, so moving an application to the other engine does not change what the
cockpit shows. Deleting an instance is no cancellation either. It creates no job at all and reports
nothing.

#### A called process

A process started by a call activity is one of two things. It depends on its workflow aggregate:

- **It shares the aggregate of the workflow which called it.** It is a step of that case and reports
  nothing of its own. A user task inside it is reported as a task of the calling case. The report names
  the process the task sits in: the called process, its version and the element id of the task. Your
  details provider is picked by those. Only the workflow of the report is the calling case.
- **It has a workflow aggregate of its own.** It is a case of its own. VanillaBP starts it as a workflow
  of its own and builds its aggregate with your `@WorkflowStartedByBpms` method. The cockpit reports its
  start, its end and its user tasks under the called instance. The calling case does not show it, and
  there is no link between the two cases.

VanillaBP decides which processes share an aggregate, the same way it does for its own call activities:
by the `@WorkflowService` classes which declare them. A process which no `@WorkflowService` declares
shares nothing, so a case it calls is a case of its own. The steps of a chain stay with the highest
caller they share the aggregate with. Where a case with an aggregate of its own calls a step, the step
belongs to that case and not to the one above it.

To find out which case a called process belongs to, the adapter reads the call hierarchy from the
cluster's secondary storage. It does so only for a process which shares its aggregate with another
process. A called process with an aggregate of its own costs nothing. The storage runs a little behind the
engine, so the adapter waits for it as long as `vanillabp.adapters.<id>.workflow-visibility-timeout` of
the Camunda 8 adapter says, ten seconds by default. If the wait runs out, the report goes to the top of
the hierarchy and the log says why. Line 8.8 has one more wait, for every workflow, because its jobs do
not say whether another process called them. The [Configuration](Configuration#where-the-cockpit-still-waits)
page says when each wait happens and what it costs.

This needs the id of your workflow aggregate in the called process. Camunda 8 copies the caller's
variables into a called process, unless the call activity says `propagateAllParentVariables="false"`.
Where the attribute is missing, the Camunda 8 adapter writes `true`. If you set `false`, add an input
mapping for the variable which carries the aggregate's id, named after its `@Id` attribute. Without it,
the listener jobs of the called process fail, and the cockpit finds none of its user tasks.

The business key of a case is the id of your workflow aggregate, the value of its `@Id` attribute. VanillaBP
takes a value as the business key only where it is called exactly that. So a business id which a cluster
holds beside it is not read. Every report names the same value, whichever release line you run and
whether it comes from a listener job or from `aggregateChanged`.

Where neither a template nor a details provider produced a title, the cockpit shows the BPMN name of the
user task or of the process. A model which carries no name there is shown under the identifier
you wrote. Both come out of the model this adapter deploys, so they say what your file says.

A `@TaskParam` parameter of a details provider receives the value of that process variable. A Camunda 8
job carries only the variables its worker asked for. So the worker of a user task asks for the variables
the details providers of that task read with `@TaskParam`, besides the workflow aggregate's id. VanillaBP
names them per BPMN process, so a provider of another process which uses the same element id adds
nothing.
[(why)](https://github.com/vanillabp/business-cockpit-camunda8-adapter/blob/main/DECISIONS.md#26-a-listener-job-carries-what-the-details-providers-read)
The worker does not ask for the other variables of the workflow. The `@MultiInstanceIndex`,
`@MultiInstanceTotal` and `@MultiInstanceElement` parameters of a provider receive the round of the
task the same way, as a `@WorkflowTask` method would.

A report of a change you report yourself, and the answer of `getUserTask`, are built from the cluster's
searchable storage, not from a listener job. A task there carries no variables, so the cockpit asks the
storage for the same variables in one more request. Your provider gets the same values either way,
the round of a multi-instance element included. That holds for a process which a call activity names by
an expression as well: its round comes from the caller, so the cockpit asks for it even where your
provider reads no variable. There is no extra request where no provider of the task reads a variable,
the task is in no multi-instance element, and no call activity names its process by an expression.

The cluster's exporter may write a task to the storage a little before its variables. A report built in
that moment carries fewer values. The cockpit does not wait for them, because the storage does not say
when the variables of a task are complete. [(why)](https://github.com/vanillabp/business-cockpit-camunda8-adapter/blob/main/DECISIONS.md#26-a-listener-job-carries-what-the-details-providers-read)

### What it reads back

`aggregateChanged` and `getUserTask` ask a different question: what is true about this case now. The
answer comes from the cluster's secondary storage. That storage is written by an exporter which runs
behind the engine, so it may not hold a workflow or a task which started a moment ago.

#### A change you report does not wait

`aggregateChanged` runs in your transaction, so it does not read the storage there, and it never waits
for the cluster.

For the workflow of a case, VanillaBP is asked first. When VanillaBP starts a workflow it writes down
the key Camunda 8 gave it, and the version the workflow runs on as soon as Camunda 8 names it. With
both, `aggregateChanged(aggregate)` reports the change at once. So a change you report from the first
service task of the workflow reaches the cockpit, even while the exporter is still behind. The version
matters because it picks your details provider.

Without both, the change goes into the outbox without its report. The report is built when the outbox
sends the entry, in a transaction of its own. Then the workflow is read from the storage, by its key
where VanillaBP has one, and your details provider runs there. The same holds for every changed user
task, `aggregateChanged(aggregate, userTaskIds)`: VanillaBP names the task from what it wrote down when
it delivered it, and the task is read by its key when the entry is sent.

Where the storage does not know the workflow or the task yet, the entry is sent again a little later.
This goes on for up to ten minutes. After that the entry is blocked and waits for an operator, and the
log says why. A change you report in the very transaction which started the workflow is therefore
reported too, once the exporter caught up.

The same note serves a change you report after the workflow ended. The cockpit gets it as an update of
the ended case, and nothing is sent to the cluster.

VanillaBP keeps that note for `vanillabp.delivery.workflow-start-retention`, 30 days from the start by
default. Where it has no key, the storage is searched for the workflows of the aggregate instead. That
happens for a workflow started by an older VanillaBP version, for one whose key is older than the
retention, and for any other workflow VanillaBP holds no key of.

An application with more than one adapter needs to know which cluster holds the case. The cockpit takes
the adapter from the note of the start, or from the open tasks as VanillaBP delivered them. Where none of
them names it, the entry goes into the outbox without an adapter. VanillaBP elects the adapter when the
entry is sent, which may wait a few seconds for the cluster, but not in your transaction. Then the report
is built as above. Where no adapter knows the case yet, the entry is sent again a little later, for up to
ten minutes like any other.

#### `getUserTask` answers right away

`getUserTask` is a question your code waits for, so its answer cannot be sent later. It reads the task
from the storage at once. A task which started a moment ago may not be there yet, and then the answer
is empty. Empty means the storage said nothing about the task. It does not mean that the task is over.
Ask again a little later, or take the task from the event which told you about it.

To know which cluster to ask, the cockpit takes the adapter from the note of the start, from the only
adapter your application has, or from the open task you asked about, as VanillaBP delivered it. Only
when none of them names the adapter does it ask VanillaBP to elect one. That election may wait a few
seconds for the cluster, inside your transaction. It happens only in an application with more than one
adapter, for a workflow VanillaBP holds no note of. A question may wait like this. A change you report
never does, see [above](#a-change-you-report-does-not-wait).

#### User tasks of a called process

Both `aggregateChanged` and `getUserTask` find a user task which sits in a process the case started by a
call activity. The search asks for the user tasks of the case's process and of every process which
shares its workflow aggregate, as far as this adapter wired them. These are the processes your workflow
service names among its `secondaryBpmnProcesses`. That includes a process a call activity reaches by an
expression. A called process with a workflow aggregate of its own is a case of its own, and its tasks are
found for its own aggregate only. Camunda 8 copies the caller's variables into it as well, but the search
leaves it out.

A task found this way names its own process, like the report of its listener. So both reports pick the
same details provider.

None of this differs per release line. On 8.8 and 8.9 the search sends one request per process, because
those clients cannot ask for several processes at once.

This lag never touches a report of an event. Such a report is built from the job, and the job is there
before the exporter is.

## When a report takes longer than its lock

A listener job is locked for the worker which took it, and the report is built inside that lock.
The lock is `job-timeout` of your Camunda 8 adapter, and your details provider runs in it. A
provider which needs longer than the lock loses the job. The cluster then treats the job as
abandoned and hands it out again, so the report is built a second time and two runs answer.

The second run needs no second pod. The cluster hands an expired job out again about a second
after the lock ran out, and the Camunda client asks for jobs while a handler of its own is still
working. So the worker which lost the job is the one which gets it back. We measured that on
cluster and client 8.9.19, with one pod, one worker, a lock of 30 seconds and a details provider
which held its job for 45 seconds. One slow provider is enough, so any application on a current
8.8 or 8.9 line can run into this.

Other workers on the same job type are offered the job in the same moment. Usually that is a second
pod of your application. It can also be a second adapter id in the same application, where the name
mode `use-prefix` or `none` leaves both ids on one job type. And it can be an extension which opens
listener workers of its own on the same cluster, which is what the cockpit does. None of them has
to be there for a second run. They only make one more likely.

The 8.10 line behaves the same. Its client `8.10.0` also keeps asking for jobs while a handler of
the same worker runs, so there too the worker which lost the job gets it back. The pre-releases of
8.10 had an older client which stopped asking while its handler held a job. Camunda repaired that
in 8.8.37, in 8.9.18 and in 8.10.0, and every line of this adapter is built against a repaired
client.

Which answer the cluster keeps depends on your release line.

From 8.10 on the cockpit's workers lease their activations, where your adapter is set to lease.
Every activation carries a token then, and only the token handed out last is good for an answer.
So the run which took the job over is the run which finishes it. The older run is refused, and a
line in the log names its job and says another activation holds it. That refusal raises no
incident and costs the job no retry.

This also holds when one worker races against itself. We measured it on 2026-10-01 against
`camunda/camunda:8.10.0` with client `8.10.0`: the worker had the job back within a second of the
lock, the run whose lock ran out was refused, and the job was not failed.

Before 8.10 there is no lease, and the job is gone as soon as one run has answered. The cluster
keeps the answer which arrives first, whichever run sent it. The other run is refused with an HTTP
404 saying no such job was found, and a job which was finished long ago answers in exactly that
way. So no log tells you that two runs built the same report.

A person sees one case either way. Both runs build the same report of the same event. Where the
first report still waits in the outbox, the second takes its place. Where it went out already,
the cockpit server is told twice and keeps the newer report, which it knows by the timestamp of
the event.

The key is `vanillabp.adapters.<id>.job-lease` of the
[Camunda 8 adapter](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#a-job-somebody-else-holds), and the
cockpit adds none of its own. One value answers for the adapter's workers and for the cockpit's.
On a line which can lease you have to write `use` or `do-not-use`, and the boot stops until you
do. On 8.8 and 8.9 the key is read and has no effect, so one configuration serves an application
which moves between lines.

### What a lease costs a rolling upgrade

A lease is a ratchet, and it works per job type. Once a job of a type went to a worker which
leases, a worker without a lease never sees that job again. No command takes the lease off it.

Think about the window when you switch `job-lease` to `use`. A rolling restart runs the pods
which already lease beside the pods which do not, and a job the leasing pods activated is out of
reach for the others until the restart is through. Nothing is lost there, because the leasing
pods keep serving those jobs, but the others sit idle on them.

Going back is the expensive direction. An application which leased and then moves to a build
without a lease leaves every job it leased standing, and no worker of the new build reaches them.
A listener job holds the transition it belongs to, so those workflows stop where they are.

Look hardest at one cluster serving two applications. The cockpit's job types are built from the
identifiers the cluster knows and not from your adapter id, so two applications which deployed
the same models under the same prefix and the same tenant subscribe to the same types. If one of
them leases and the other does not, the second one starves. Give both the same answer.

### A details provider which never returns

A provider which needs longer than the lock loses its job. A provider which never returns keeps
it, and keeps the slot it runs in. The usual reason is a remote call inside the provider with no
time limit of its own.

The report of this extension is built inside the job handler, so the method which hangs is your
`@UserTaskDetailsProvider` or `@WorkflowDetailsProvider`. What that costs is what it costs your
adapter, and the Camunda 8 adapter writes it down under
[a handler which never returns](https://github.com/vanillabp/camunda8-adapter/wiki/Configuration#a-handler-which-never-returns).
The slot never comes back. The worker stays healthy while another slot is free. The case keeps the
lock it was handed out with. And when `job-timeout` passes, the cluster hands the job out again
while the first run is still in your provider. The gauges named there are what shows it, because
no log line does.

Two things are ours to add.

The first is an older client. Before `8.8.37` and `8.9.18`, and in the pre-releases of 8.10, the
Camunda client planned its next poll only when no job of that worker was still in a handler, so
such a worker stopped asking for work at all. A worker of this extension is one listener type of
one workflow module, so with that client one hanging provider took every report of that type with
it and not only the case it sat in. Camunda repaired that in `8.8.37`, in `8.9.18` and in
`8.10.0`, and every line of this adapter is built against a repaired client. So a hanging provider
costs one slot and not the whole worker.

The second is what a limit would mean here. Your provider runs in a job handler, the same way a
`@WorkflowTask` method of a service task runs in one, and nobody puts a limit around it: not your
adapter, and not this extension. A report which cannot be built costs an incident on the
transition, and a provider which throws already gets one. So a limit chosen for you would turn a
slow answer into that incident at a moment nobody picked. The moment is yours, because you
know the call your provider makes and what giving up on it costs. So give that call a limit of its
own, inside your provider.

## When somebody suspends a workflow

A Camunda 8.10 cluster can suspend a workflow, in Operate or over REST. While it is suspended, nobody can
complete one of its tasks. The cluster tells nobody about it: no listener runs, and no job is created. A
resumption is just as silent. So this adapter asks the cluster, once an hour by default:

```mermaid
sequenceDiagram
    participant A as Cockpit adapter
    participant C as Camunda 8.10 cluster
    participant S as Cockpit server
    A->>C: which instances are suspended? (one search)
    C-->>A: the suspended instances
    Note over A: compare with the last answer
    A->>C: the instances which left: running or ended? (one search)
    A->>C: open tasks, aggregate ids, audit log (one search each)
    A->>S: suspended or activated, per workflow and per task
```

A check in which nothing changed is one search per cluster and tenant. Only where something changed do
the other searches follow, and each of them asks about all changed workflows at once. Set the interval
with `vanillabp.adapters.<id>.cockpit.suspension-check-interval`, see
[Configuration](Configuration#how-often-the-cockpit-asks-about-suspended-workflows).

What you see in the cockpit:

- A suspended workflow shows its tasks as suspended at most one interval later, and a resumed one shows
  them as open again at most one interval later. A suspension your application runs into is shown at
  once, see below. The moment shown for a suspension is the moment the cluster suspended the
  workflow.
- Only the workflow which was suspended itself. A workflow started by a call activity is not suspended
  with its caller, and its tasks stay open. A suspended called workflow which is a step of another case
  marks its own tasks, and the case above it stays as it is.
- Who did it comes from the cluster's audit log. The cockpit shows it as `suspendedBy`. The audit log
  is on by default, but it has entries only for requests which were authenticated. A cluster whose API
  is unprotected writes none, and then the cockpit names nobody.
- A workflow cancelled while it was suspended keeps the mark after its end, as the cockpit decided.
- An application which restarts reports every suspended workflow again, which the cockpit takes as a
  repetition. It also reads the audit log of the last day, so a resumption during the restart is found.
- Every node of your application runs the check. The cockpit takes a second report as a repetition.

The cockpit does not have to wait for the next check when your application runs into a suspended
workflow. Say a user completes a task of it. The cluster answers with `409`, and the Camunda 8 adapter
refuses the call with `WorkflowSuspendedException`. Before it does, VanillaBP tells this adapter through
`ExtensionWiringService#workflowFoundSuspended`. The cockpit adapter then reads that one workflow and
reports it at once, in the same way as the check:

- The report has the same event id as the one the hourly check would send. So the next check sends
  nothing new, and the cockpit takes a second report as a repetition.
- A workflow the adapter already knows as suspended (from the last check or an earlier report, kept in
  `suspendedBefore`) is not read again. A waiting outbox entry runs into the same workflow every 30
  seconds, and only the first time costs a search.
- If the workflow runs again by the time the adapter reads it, nothing is reported.
- It also works with `suspension-check-interval: PT0S`. Then a suspension your application runs into is
  still shown, but a resumption never is.

Your application still gets the `WorkflowSuspendedException`. Catch it where a user completes a task,
and tell the user to try again after the workflow is resumed.

Clusters of 8.8 and 8.9 cannot suspend a workflow, and a build of those lines asks nothing.

## A workflow moved off a user task a job worker serves

VanillaBP's Camunda 8 adapter serves Camunda user tasks (`zeebe:userTask`) only. A version of your
process which the cluster already holds may still have a user task which a job worker serves. Where
workflows still run on such a version, the start warns, and the warning names a way out in two steps
in Camunda Operate:

1. Migrate the process instance to a newer version which uses a Camunda user task.
2. For an instance which already stands at that user task, use "Modify instance": cancel the token in
   the user task and add a new one at the same user task.

Both steps matter for the cockpit too. Measured against `camunda/camunda:8.10.9`:

- The migration creates the Camunda user task, but runs none of its `creating` listeners. So the
  cockpit does not show the task after the first step, and VanillaBP does not know it either.
- The modification ends that task without running its `canceling` listeners, and creates a new task.
  The new task runs its `creating` listeners, the cockpit's among them. So the cockpit shows the task
  after the second step, like any other.

Between the two steps the task is only in the cluster. If your application reports a change of the
workflow aggregate in that time and VanillaBP knows no open task of it, the cockpit finds the task by
a search and shows it. The modification then ends that task without a word, so the cockpit would keep
showing it. Do the second step right after the first, and before anybody works on the workflow.
[(why)](https://github.com/vanillabp/business-cockpit-camunda8-adapter/blob/main/DECISIONS.md#39-a-user-task-which-a-migration-creates-is-reported-once-the-modification-after-it-runs)

## Which version of your model a report is about

Every report this adapter writes names the version of the deployed BPMN process it is about. The cockpit
picks the `@UserTaskDetailsProvider` or `@WorkflowDetailsProvider` method by that version, the same way
`@WorkflowTask` is picked. What the two annotations accept is written down in
[Reporting workflows and user tasks](https://github.com/vanillabp/business-cockpit/wiki/Reporting-workflows-and-user-tasks).
What this engine reports is written down here.

Camunda 8 counts versions upwards per BPMN process id. The first deployment of a model is version 1, and
every deployment of bytes the cluster does not hold yet raises the number by one. That number is the only
form of a version this engine hands out. A listener job carries it, and so does every record the cluster's
searchable storage answers with. A range made of numbers is compared to it straight away, and the cluster
is not asked anything for that:

```java
@UserTaskDetailsProvider(taskDefinition = "approve", version = "1-4")
public UserTaskDetails approveTheWayTheOldModelMeantIt(...) { ... }

@UserTaskDetailsProvider(taskDefinition = "approve", version = ">4")
public UserTaskDetails approve(...) { ... }
```

A range may name a version tag instead, the `zeebe:versionTag` your model carries. Nothing this adapter
reads carries a tag, so the tag has to be resolved before anything can be compared to it. The VanillaBP
Camunda 8 adapter keeps a catalog of the deployed versions of each process and of the tag each version
carries, and that catalog is what answers. A tag the cluster does not know matches nothing, and the
cluster is asked about such a tag again at most once a minute.

A report which comes from a listener job always names its version, because the job does. A report which
comes from `aggregateChanged` or `getUserTask` can arrive without one, while the searchable storage has
not written the process definition of that record yet. It is then served by a method which names no
version, and a method which names one is passed over. Whether a version lies inside a range is not
something VanillaBP guesses.

A user task of a called process carries the version of the called process, which is the version its
job names, and not the one of its caller. The task belongs to that model, so its providers are picked by
that model's version.

While your application starts, this adapter names every user task of a model it wires to the cockpit.
VanillaBP then holds the providers of each task against the version the cluster gave the model. If a task
has providers and none of them covers that version, the start ends and the message says which provider to
change.

## Supported cluster versions

A build of this adapter is compiled against the Camunda client its release line pins, and Camunda
promises a client against clusters of its own version and newer. The client is therefore the lowest cluster
version a line accepts. The lines and their clients are listed in the
[README](https://github.com/vanillabp/business-cockpit-camunda8-adapter#release-lines) of the repository.
