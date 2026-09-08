An application which ran the version-1 Business Cockpit adapter for Camunda 8 keeps its Java code:
`@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, `@DetailsEvent`, the prefilled details objects and
`BusinessCockpitService` are what they were. What changes is the dependency, the configuration, one
deployment of your models and a handful of behaviours the cockpit shows you.

1. [The dependency](#the-dependency)<br>
   Which artifact replaces the two version-1 ones, and which line of it to take.
1. [The configuration](#the-configuration)<br>
   Where the keys moved, and what happens to one you leave behind.
1. [The first deployment produces a new process version](#the-first-deployment-produces-a-new-process-version)<br>
   Why, what it costs and what to watch while it happens.
1. [What the cockpit shows differently](#what-the-cockpit-shows-differently)<br>
   The behaviours you will notice in the cockpit after the upgrade.
1. [What is gone](#what-is-gone)<br>
   Settings, a Kafka consumer and a database table the version-2 extension does without.

## The dependency

Version 1 lived in the cockpit repository as
`io.vanillabp.businesscockpit:camunda8-spring-boot-adapter`, which pulled
`io.vanillabp.businesscockpit:adapters-commons` in with it. Both are replaced by the artifact of this
repository, which comes in a variant per platform and in a line per Camunda 8 minor, see
[Getting started](Home#getting-started). Version 1 had no Quarkus variant at all.

The version-1 adapter depended on VanillaBP 1's `spring-boot-support`, which is why it could only run
inside a Spring Boot application and only next to VanillaBP's own Camunda 8 adapter of the same release.
This one is an extension of the VanillaBP core and depends on nothing of the sort.

## The configuration

Every key moved from `vanillabp.cockpit` to `vanillabp.extensions.business-cockpit`, and from
`vanillabp.workflow-modules.<id>.cockpit` to
`vanillabp.workflow-modules.<id>.extensions.business-cockpit`. What version 1 wrote per workflow and per
user task moved into that same section, below `workflows.<process>`, rather than staying where it was.
The full table, key by key, is on the [Configuration](Configuration) page.

The client which sends the reports keeps what version 1 could configure about it: the OAuth flow, the
timeouts, the proxy and the truststore, under the same names below the new prefix. The timeouts are
written as a span of time now (`1500ms`, `PT20S`) instead of as a number of milliseconds.

A version-1 key left in place has no effect, and what happens next depends on whether the module says
anything under the version-2 keys at all.

A module which says something and leaves something out ends the boot, and the message lists every gap
of the application with the key which fixes it. A module which says NOTHING - one whose whole cockpit
configuration is still the version-1 one - is read as a module which does not want to report, and the
application boots. That is the case to watch for while upgrading, because nothing fails. Two things
show it:

- one line per such module while the application starts,
  `Workflow module 'x' reports nothing to the Business Cockpit: it configures none of the extension's
  settings. Set 'vanillabp.workflow-modules.x.extensions.business-cockpit.workflow-module-uri' to let
  it report as well.` It is logged at INFO, so an application which starts at that level sees it
  without being asked;
- the cockpit server never hears of the module: no registration arrives, and the module shows up in no
  list the cockpit renders. A module which reported before the upgrade and reports nothing after it has
  its keys in the old place.

## The first deployment produces a new process version

Version 1 reported a started workflow from a `start` execution listener at the `bpmn:process`. That
listener runs before the variables the workflow was started with exist, so it never learned which business
case the workflow was about; version 1 filled that gap from a Kafka topic and from a table of its own.
Version 2 puts an `end` execution listener on every start event of the process instead, which runs once
the variables are there, and keeps the `end` listener at the process.

What is unchanged byte for byte are the cockpit's OWN three task listeners of a user task: their type,
their zero retries and where they sit among the listeners the task already carries. That is what this
repository promises and what its tests measure. What VanillaBP's own Camunda 8 adapter writes into a
model is that adapter's business and its own upgrade notes; this page says nothing about it.

The start events are the difference the cockpit makes, so the model your application deploys after the
upgrade differs from the one the cluster holds, and Camunda stores it as a new process version.

What that means:

- workflows which are already running stay on the version they were started on. They keep reporting their
  user tasks, because the task listeners of that version are the version-1 ones and this extension serves
  their job types unchanged;
- a workflow started after the upgrade runs on the new version and reports its start with the business
  case it belongs to;
- `@WorkflowTask` methods bound to a process version through a version tag are the Camunda 8 adapter's
  business and are unaffected by this - the new version carries the same tag as the one it was built from.

There is nothing to do about it beyond expecting it. A deployment which does NOT produce a new version
after the upgrade means the models never reached the cluster.

## What the cockpit shows differently

Nothing is lost when the cockpit server is down. Version 1 sent its reports after the transaction
committed and forgot them when the send failed. A report is now an outbox entry written together with the
work which caused it, retried until the server takes it. What you see of that is a report arriving later
than it used to, and a burst of changes to one task arriving as one report carrying the current state.

A listener job is completed after the report was written, not after it was sent. Version 1 ran the details
provider inside the listener job, so a provider which threw raised an incident in the cluster and held the
user task from appearing. The provider runs while the outbox entry is dispatched now: a failing provider
costs a repetition of that entry, the workflow never notices, and no incident is raised. An incident is
raised for something else - a report which cannot even be written - and that is what the listeners' zero
retries are for.

`aggregateChanged` does not wait for the cluster any more. Version 1 asked the cluster over and over,
inside the caller's transaction, until `workflow-visibility-timeout` was used up. Version 2 asks once and
says in the log when the cluster does not know the workflow yet, which happens when the change is reported
in the very transaction which started it. Nothing is missing then: the workflow's start is reported by the
start-event listener anyway.

Event ids are stable. An event carries the key of the listener job it came from, so the same cluster event
reported twice is recognizable as one.

`BusinessCockpitService` is optional. Version 1 required the workflow service of a primary process to
inject it whether it used it or not. It is injected only where it is used now.

A `@TaskParam` parameter of a details provider receives `null`. A Camunda 8 listener job carries the
workflow aggregate's id and nothing else, and the cockpit's report is built from what the cluster's
searchable storage holds, which has no variables in it. Read what such a parameter needs from the workflow
aggregate, which the details provider is given.

## What is gone

The Kafka consumer is gone. Version 1 could read what the cluster did from a topic a Camunda 8 exporter
wrote, because the listeners it had did not tell it enough. The listeners of version 2 do, so there is no
exporter to install and no topic to consume. The Kafka TRANSPORT to the cockpit server is untouched and
still configured under `kafka.*`.

The cockpit's own tables are gone. Version 1 kept its own record of the deployments and of the process
instances it had seen; what the cockpit needs is read from the cluster when it is needed, and what has to
survive a crash is the outbox entry VanillaBP already writes.

`user-tasks-enabled` and `workflow-list-enabled` switched the two halves of the cockpit off. A workflow
module which is to report nothing leaves the extension unconfigured instead, which the log says while
the application starts.

`group-hierarchy-bean-name` pointed at a bean which built the group hierarchy. The hierarchy is
configuration now, written under `group-hierarchy.<group>`.

Every key with its successor, including the ones which have none, is on the
[Configuration](Configuration) page.
