An application which ran the version-1 Business Cockpit adapter for Camunda 8 keeps its Java code:
`@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, `@DetailsEvent`, the prefilled details objects and
`BusinessCockpitService` are what they were. What changes is the dependency, the configuration, one
deployment of your models and a handful of behaviours the cockpit shows you.

1. [The dependency](#the-dependency)<br>
   Which artifact replaces the two version-1 ones, and which line of it to take.
1. [The configuration](#the-configuration)<br>
   Why it stays as it is, and which section of it the adapter took over.
1. [The first deployment produces a new process version](#the-first-deployment-produces-a-new-process-version)<br>
   Why, what it costs and what to watch while it happens.
1. [What the cockpit shows differently](#what-the-cockpit-shows-differently)<br>
   The behaviours you will notice in the cockpit after the upgrade.
1. [What is gone](#what-is-gone)<br>
   A setting, a Kafka consumer and a database table the version-2 adapter does without.

## The dependency

Version 1 lived in the cockpit repository as
`io.vanillabp.businesscockpit:camunda8-spring-boot-adapter`, which pulled
`io.vanillabp.businesscockpit:adapters-commons` in with it. Both are replaced by the artifact of this
repository, which comes in a variant per platform and in a line per Camunda 8 minor, see
[Getting started](Home#getting-started). Version 1 had no Quarkus variant at all.

The version-1 adapter depended on VanillaBP 1's `spring-boot-support`. So it could only run inside a
Spring Boot application, and only next to VanillaBP's own Camunda 8 adapter of the same release. This one
plugs into the VanillaBP core and depends on nothing of the sort.

## The configuration

One key is new, and adding it is the one thing this upgrade asks of your configuration:
`initiator-source`. Version 1 left the initiator of a report empty where nothing filled it, and
version 2 has the application say which of the two ways it goes. Write `by-application` where your
details providers set the initiator, and `system` where the module knows no action a user causes.
Write it before the first start, because a module which reports to the cockpit and answers this
nowhere does not start.

The rest stays where it is. The keys are the ones version 1 read, in the places version 1
read them: `vanillabp.cockpit` for the whole application, `vanillabp.workflow-modules.<id>.cockpit`
for a workflow module, and `vanillabp.workflow-modules.<id>.workflows.<process>.cockpit` with its
`user-tasks.<task>.cockpit` for the two levels below it. A list stays a list and the group hierarchy
stays a map of lists. What a key means is on the [Configuration](Configuration) page, and what went
and why is in the last section of it.

The one section which does change is the cockpit's own `camunda8` block below a workflow module.
Those keys described workers on the same cluster the adapter already talks to. The adapter's own keys
below `vanillabp.adapters.<id>` are read instead, so an application which tuned its adapter has tuned
the cockpit's workers with it. `workflow-visibility-timeout` is gone as a key of the cockpit, and so is
the waiting it configured. The Camunda 8 adapter has a key of that name, and the two waits the cockpit
still has read that key. The [Configuration](Configuration#where-the-cockpit-still-waits) page says
when they wait.

A key which holds a time takes an ISO-8601 duration only, such as `PT10S`. Version 1 counted
milliseconds for `rest.connect-timeout` and `rest.read-timeout`, so `1500` now ends the start, and the
message shows `PT1.5S`. The one key this adapter adds, `vanillabp.adapters.<id>.cockpit.suspension-check-interval`,
follows the same rule, and `PT0S` switches it off. The [Configuration](Configuration) page has the details.

A key which is gone, `rest.log` and `rest.retry.*` among them, does nothing on Spring Boot if you
leave it standing. On Quarkus it ends the build with a message naming it, because that platform refuses
a key below `vanillabp` which nothing reads. A workflow module which writes some of its keys and leaves
the rest out ends the boot with a message naming every gap of the application.

## The first deployment produces a new process version

Version 1 reported a started workflow from a `start` execution listener at the `bpmn:process`. That
listener runs before the variables the workflow was started with exist, so it never learned which business
case the workflow was about. Version 1 filled that gap from a Kafka topic and from a table of its own.
Version 2 puts an `end` execution listener on every start event of the process instead, and that listener
runs once the variables are there. The `end` listener at the process stays where it was.

What is unchanged are the cockpit's OWN three task listeners of a user task: their type and where they
sit among the listeners the task already carries. That is what this repository promises and what its
tests measure. Their retries changed. Version 1 wrote none, and Version 2 writes one, which is only used
when a gateway lost the delivery of a job. A report which fails still raises an incident at once. What
VanillaBP's own Camunda 8 adapter writes into a model is that adapter's business, and its own upgrade
notes cover it. This page says nothing about it.

The start events are the difference the cockpit makes, so the model your application deploys after the
upgrade differs from the one the cluster holds, and Camunda stores it as a new process version.

What that means:

- workflows which are already running stay on the version they were started on. They keep reporting their
  user tasks, because the task listeners of that version are the version-1 ones and this adapter serves
  their job types unchanged;
- a workflow started after the upgrade runs on the new version and reports its start with the business
  case it belongs to;
- `@WorkflowTask` methods bound to a process version through a version tag are the Camunda 8 adapter's
  business, and nothing here touches them: the new version carries the same tag as the one it was built
  from.

There is nothing to do about it beyond expecting it. A deployment which does NOT produce a new version
after the upgrade means the models never reached the cluster.

On the 8.10 line the process carries a second new listener, a `cancel` one, and that is what makes a
cancelled case reach the cockpit. Camunda 8 gained the event type with 8.10, so a build of line 8.8 or 8.9
does not write it. Everything above holds for it too: the bytes differ and the cluster stores a version for
it, while workflows which are already running stay where they are. An application which upgrades straight
to the 8.10 build pays for both differences in one deployment. One which moves from the 8.9 build to the
8.10 build later pays for this one then.

## What the cockpit shows differently

Nothing is lost when the cockpit server is down. Version 1 sent its reports after the transaction
committed and forgot them when the send failed. A report is now an outbox entry written together with the
work which caused it, retried until the server takes it. What you see of that is a report arriving later
than it used to, and a burst of changes to one task arriving as one report. That report carries the newest of
the changes, and what your case said at that moment, not what it says when the server comes back.

A listener job is completed after the report was written, not after it was sent. The details provider runs
inside that job in both versions. So a provider which throws raises an incident and keeps the user task
from appearing, as it did in version 1. What changed is what comes after. The finished report goes into
an outbox entry, and sending it is the outbox's job. A cockpit server which is down costs you nothing,
and a provider which is broken costs you an incident you can see.

`aggregateChanged` does not wait for the cluster any more. Version 1 asked the cluster over and over,
inside the caller's transaction, until `workflow-visibility-timeout` was used up. Version 2 does not read
the cluster in the caller's transaction at all. Sometimes it cannot build the report from what VanillaBP
wrote down. Then it builds the report when the outbox sends the entry, and tries again there while the
cluster does not know the workflow or the task yet. `getUserTask` still answers right away, so its answer
can be empty shortly after a start. The [home page](Home#what-it-reads-back) has the details.

The cockpit still waits for the cluster in two places, but not for what version 1 waited for. Both
read the Camunda 8 adapter's `vanillabp.adapters.<id>.workflow-visibility-timeout`. It is ten seconds by
default, and zero means no waiting at all. On line 8.8 a listener job asks the cluster for the root of its
call hierarchy, because the job does not name it. On every line a called process which shares its
workflow aggregate with another process asks for the chain of calls above it. Neither wait happens in the
transaction of `aggregateChanged`. The [Configuration](Configuration#where-the-cockpit-still-waits) page
says when each one waits.

The `version` attribute of `@UserTaskDetailsProvider` is read now. Version 1 documented it and never
looked at it, so a method carrying it ran for every version of your model. Now it selects the method, and
`@WorkflowDetailsProvider` has the same attribute. A method which carries no version still runs for
every version, and that is what the methods of an application coming from version 1 look like. Which
versions Camunda 8 delivers, and what a range may name, is on the
[home page](Home#which-version-of-your-model-a-report-is-about).

Event ids are stable. An event carries the key of the listener job it came from, so the same cluster event
reported twice is recognizable as one.

`BusinessCockpitService` is optional. Version 1 required the workflow service of a primary process to
inject it whether it used it or not. It is injected only where it is used now.

A `@TaskParam` parameter of a details provider receives the value of its process variable. The listener
job of a user task carries only the variables which the details providers of that task read, not all
variables of the workflow. A change you report with `aggregateChanged` and the answer of `getUserTask`
are built without a listener job. There the cockpit reads the same variables from the cluster's
searchable storage, so the parameter gets the same value. The
[home page](Home#what-each-of-them-reports) has the details.
[(why)](https://github.com/vanillabp/business-cockpit-camunda8-adapter/blob/main/DECISIONS.md#26-a-listener-job-carries-what-the-details-providers-read)

## What is gone

The Kafka consumer is gone. Version 1 could read what the cluster did from a topic a Camunda 8 exporter
wrote, because the listeners it had did not tell it enough. The listeners of version 2 do, so there is no
exporter to install and no topic to consume. The Kafka TRANSPORT to the cockpit server is untouched and
still configured under `kafka.*`.

The cockpit's own tables are gone. Version 1 kept its own record of the deployments and of the process
instances it had seen. What the cockpit needs is read from the cluster when it is needed, and what has to
survive a crash is the outbox entry VanillaBP already writes.

`group-hierarchy-bean-name` pointed at a bean which built the group hierarchy. The hierarchy is
configuration, and which groups may see a workflow module is answered by the
`WorkflowModuleDetailsProvider` bean.

Every key with its successor, including the ones which have none, is on the
[Configuration](Configuration) page.
