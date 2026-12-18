---
title: "Relay Analytics for Media over QUIC Transport"
abbrev: "MoQT Relay Analytics"
category: std

docname: draft-marzot-moq-relay-analytics-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Web and Internet Transport"
workgroup: "Media Over QUIC"
keyword:
 - media over quic
 - relay
 - metrics
 - analytics
venue:
  group: "Media Over QUIC"
  type: "Working Group"
  mail: "moq@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/moq/"
  github: "gmarzot/draft-marzot-moq-relay-analytics"
  latest: "https://gmarzot.github.io/draft-marzot-moq-relay-analytics/draft-marzot-moq-relay-analytics.html"

author:
 -
    fullname: Giovanni Marzot
    organization: Oracle
    email: giovanni.marzot@oracle.com

normative:
  MOQT: I-D.ietf-moq-transport
  CDDL: RFC8610
  MOQ-ANALYTICS:
    title: "Metrics and Analytics Delivery for Media over QUIC Transport"
    target: https://github.com/gmarzot/draft-marzot-moq-client-analytics
    author:
      -
        name: Giovanni Marzot
      -
        name: Altanai Bisht
    date: false

informative:
  BISHT: I-D.altanai-moq-relay-diagnostics
  LOC: I-D.ietf-moq-loc
  MOQ-QLOG: I-D.pardue-moq-qlog-moq-events
  SECURE-OBJECTS: I-D.ietf-moq-secure-objects
  ISSUE1692:
    title: "Way for client to get diagnostic data from relay"
    target: https://github.com/moq-wg/moq-transport/issues/1692
    author:
      org: MOQ Working Group
    date: false
  OPENMETRICS:
    title: "OpenMetrics"
    target: https://github.com/prometheus/OpenMetrics/blob/main/specification/OpenMetrics.md
    author:
      org: Prometheus Authors
    date: false
  OTEL:
    title: "OpenTelemetry Metrics Data Model"
    target: https://opentelemetry.io/docs/specs/otel/metrics/data-model/
    author:
      org: OpenTelemetry Authors
    date: false

--- abstract

This document defines metric sets with which a relay in a Media over QUIC Transport
(MoQT) deployment reports its sessions, the tracks it carries, its queues, drops,
and cache, its links to other relays, and its load, in the Metric Reports of the
MoQT analytics data model. It aligns the points at which publishers, relays, and
subscribers count the Objects of a track. It describes how a collector joins their
reports, using the session UID that the server of a session assigns, and aggregates
them across reporters and relays. It also defines a session-level track on which a
relay gives the client of a session the relay's view of that session and guidance
on where to deliver analytics, and on which the client can send the relay its own
reports about the session.

--- middle

# Introduction

A MoQT {{MOQT}} subscriber terminates only the last hop of a path that can cross
several relays, and its measurements cover only that hop. Each relay on the path can
measure the sessions that it terminates, the Objects that it receives, queues,
drops, and serves from its cache, and its own load.

{{MOQ-ANALYTICS}} defines a data model for MoQT measurements: metric sets that any
endpoint can report, a Metric Report that carries them, the delivery of reports as
Objects on analytics tracks, and a session UID that lets the reports of the two
endpoints of a session be joined. This document extends that model to relays. It
defines:

* the flows of analytics among publishers, relays, subscribers, and collectors
  ({{flow}});
* the points at which each of them counts the Objects of a track ({{counting}});
* metric sets with which a relay describes itself, the tracks it carries, and its
  links to other relays, and the members that it adds to a subscription
  ({{relay-metrics}});
* how a relay's reports are produced, by the relay or by an agent beside it
  ({{producing}});
* how a collector joins the reports of a delivery ({{joining}}) and aggregates
  them ({{aggregation}}); and
* a session-level track on which a relay gives the client of a session its view
  of that session and guidance on where to deliver analytics, and receives the
  client's own reports about the session ({{session-track}}).

## Division of Work

The following table shows where each part of the model is specified.

| Topic | Specified in |
|---|---|
| Value types, optionality, lifetime, and identifiers | {{MOQ-ANALYTICS}} |
| Metric sets that any endpoint reports | {{MOQ-ANALYTICS}} |
| Metric Reports, analytics tracks, and their delivery | {{MOQ-ANALYTICS}} |
| The SESSION_UID Setup Option, and joining the metric sets of one session | {{MOQ-ANALYTICS}} |
| The session-level analytics track from the client's side, and guidance | {{MOQ-ANALYTICS}} |
| Analytics flows and counting points | This document |
| Metric sets of a relay, and how they are produced | This document |
| Joining along a delivery, and aggregation | This document |
| The session-level analytics track from the relay's side | This document |
{: title="Division of Work"}


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms defined in {{MOQT}}, including Session, Client,
Server, Track, Track Namespace, Group, Object, Publisher, Subscriber, and Relay.
Client and server are the two roles in a session; publisher and subscriber are
roles for a track. A relay is the server of the sessions that it accepts and the
client of the sessions that it opens, and on each session it can be the subscriber
of some tracks and the publisher of others.

The following terms have the same meaning as in {{MOQ-ANALYTICS}}:

Reporter:
: An endpoint or relay that produces metric sets.

Collector:
: A component that receives, stores, aggregates, or presents metric sets.

Metric Set:
: A typed collection of members describing one measured entity at one point in
  time.

Member:
: A named value within a metric set.

Metric Report:
: A container carrying one or more metric sets from a single reporter.

Analytics Track:
: A MoQT track whose objects carry Metric Reports.

Collection Point:
: A MoQT endpoint that accepts analytics tracks, such as an edge relay, an
  upstream relay, an origin, or a dedicated collector.

Reverse-Path Delivery:
: Delivery of a reporter's analytics track on the same MoQT session that the
  reporter uses for media, so that the first collection point is its edge relay.

Session-Level Analytics Track:
: A session-level track ({{MOQT}}) on which one endpoint of a MoQT session sends
  the other Metric Reports about that session ({{session-track}}).

Guidance:
: A request that the server of a MoQT session gives its client on its
  session-level analytics track, saying where and how the client delivers its
  Metric Reports ({{guidance}}).

Session UID:
: A value that the server of a MoQT session assigns and sends to the client, in
  SETUP or on its session-level analytics track, which both endpoints report so
  that their metric sets for that session can be joined.

Edge Relay:
: The relay at the other end of the MoQT session of a publisher or subscriber.

Upstream, Downstream:
: Toward the publisher, and toward the subscribers, of the track under
  discussion.

Operator:
: The party that runs a relay.

Requesting Party:
: The party on whose behalf analytics about a delivery are collected, usually the
  service that publishes the content.

In addition:

Relay Agent:
: A component that runs beside a relay and produces the relay's metric sets from
  the relay's own records ({{producing}}).

Join:
: To relate metric sets that describe the same session, or the same delivery,
  from different reporters.

Aggregate:
: To merge metric sets of the same type from several sources into one metric set
  ({{aggregation}}).


# Analytics Data Flow {#flow}

{{fig-flow}} shows the flows of analytics in a delivery through two relays.

~~~
 +----------------------------------------------------------+
 |                        Collectors                        |
 +---^----------------^----------------^---------------^----+
     :                |                |               :
     : F1             | F3             | F3            : F1
     :                |                |               :
 +---+-------+   +----+----+      +----+----+   +------+-----+
 | Publisher |==>| Relay A |=====>| Relay B |==>| Subscriber |
 +-----+-----+   +----^----+      +--^---+--+   +--^------+--+
       |              |              |   |         |      |
       +----- F1 -----+              |   +--- F2 --+      |
                                     |                    |
                                     +-------- F1 --------+

 ===>  media     --->  analytics     ...>  analytics, if not
                                           by reverse path
~~~
{: #fig-flow title="Analytics Flows"}

| Flow | From, to | Carries | Specified in |
|---|---|---|---|
| F1 | A publisher or subscriber, to its edge relay by reverse path, including on its session-level analytics track, or to another collection point | Its own metric sets | {{MOQ-ANALYTICS}}, {{client-reports}} |
| F2 | A relay, to the client of a session | The relay's metric sets about that session only, and guidance | {{session-track}} |
| F3 | A relay, or its relay agent, to the operator's collector | The relay's metric sets ({{relay-metrics}}) | This document |
{: title="Analytics Flows"}

Each flow has its own audience:

* F1 reports are read by the requesting party. A relay that receives them on the
  reverse path forwards, aggregates, or redirects them as {{MOQ-ANALYTICS}}
  describes, and reads them only if it is operated by or on behalf of the
  requesting party. For reports on a client's session-level analytics track, the
  relay's operator asked for them and is the requesting party
  ({{client-reports}}).
* F2 reports are read by the client of the session, and carry only measurements of
  that session and guidance for it.
* F3 reports are read by the operator. They need not travel over MoQT: an operator
  can export the same metric sets to a monitoring system ({{export}}).

A collector joins the reports of all flows that it receives ({{joining}}). The
operator's and the requesting party's collectors are the same when the operator
runs its relays on behalf of the requesting party.

## Who Observes What {#observers}

The following table gives the party that measures each quantity directly. A
collector that has the measurement of that party uses it in preference to others.

| Quantity | Measured by | Metric sets |
|---|---|---|
| Encoding of media | Publisher | `media-source` |
| Objects published on a session | Publisher | `outbound-track` |
| Objects received from upstream | Relay | `relay-track`, `inbound-track` |
| Queueing, drops, and caching at a relay | Relay | `relay`, `relay-track`, `subscription` |
| Loss, round-trip time, and congestion on a hop | The sender on that hop | `transport` |
| Connections between relays | Relay | `relay-link` |
| Load of a relay | Relay | `relay` |
| Objects received, lost, and late at a subscriber | Subscriber | `inbound-track` |
| Decoding and rendering | Subscriber | `inbound-media` |
| Playback, stalls, and latency | Subscriber | `playback` |
{: title="Who Observes What"}

Loss and congestion are known to the sender of the affected packets. The
`transport` set that a relay reports for a subscriber's session describes the
media sent to the subscriber, whereas the subscriber's own `transport` set
describes what the subscriber sends ({{MOQ-ANALYTICS}}). The relay can give its
`transport` set to the client ({{relay-view}}).


# Counting Points {#counting}

An Object of a track is counted at several points between its publisher and a
subscriber. This section aligns those points, so that the counts of different
reporters can be compared.

1. The publisher counts the Objects that it sends on its session to its edge
   relay, in `objectsSent` of its `outbound-track` set.
2. Each relay counts the Objects that it receives, in `objectsReceived` of its
   `relay-track` set for the track or its namespace, and of its `inbound-track`
   set for the session on which they arrive.
3. For each subscription that it serves, a relay counts each Object that it
   accepts for the subscription, after its filters and policy, in one of three
   members ({{subscription-members}}): `objectsForwarded` once the Object has
   been handed to the transport, `objectsDropped` if the relay chose not to send
   it, or `queuedObjects` while it is still held.
4. The next relay downstream counts the Objects at step 2, and a subscriber counts
   them in `objectsReceived` of its `inbound-track` set. Objects that it stopped
   waiting for are counted in `objectsLost`.
5. A subscriber that decodes and plays the media counts frames in its
   `inbound-media` set, and Objects not rendered in its `playback` set. How
   Objects map to frames depends on the packaging; with {{LOC}}, each Object
   carries one frame.

## Relations Between the Counts {#relations}

A relay that reports `objectsForwarded`, `objectsDropped`, and `queuedObjects` in
a `subscription` set MUST count each Object that it accepted for the subscription
in exactly one of them. An Object of which only part has been handed to the
transport is counted in `queuedObjects` until its handoff completes.

Across one hop, over an interval much longer than Objects take to cross it, the
increase in the sender's count of Objects sent or forwarded is at least the
increase in the receiver's count of Objects received. The difference consists of
Objects in flight, Objects lost in transport (for example, datagrams), and Objects
on streams that the sender reset after handing them to the transport. A difference
that persists and grows indicates that Objects are lost or reset on that hop. A
brief difference can consist of Objects in flight alone.

Counts are comparable only when they are made alike:

* Distinct Objects: a relay counts each distinct, complete Object at most once in
  each member. A subscriber counts each distinct Object once in `objectsReceived`, and
  counts an Object received again only in `duplicates` ({{MOQ-ANALYTICS}}).
* Scope: a `subscription` set counts one subscription, whereas an `inbound-track`
  or `outbound-track` set counts one track on one session. A subscriber's
  `inbound-track` set compares with the `outbound-track` set of its edge relay for
  the same session. The `objectsSent` of that `outbound-track` set is the sum of
  `objectsForwarded` over the subscriptions to the track on that session.
* Resets: increases are computed within one metric set `id` on each side, since a
  new `id` marks a reset of its counters ({{MOQ-ANALYTICS}}).
* Time: reporters sample at different times with different clocks. Collectors
  compare increases over overlapping intervals, never cumulative totals.

## Locating a Problem {#locating}

The following table shows where to look, given how the counts of a track change
over an interval. It indicates where a problem is likely to be, not its cause.

| What the counts show | Where to look |
|---|---|
| `objectsReceived` stops increasing at the edge relay and at every relay upstream of it | The publisher, or its session to its edge relay |
| `objectsReceived` increases at one relay but not at the next relay downstream | The first of the two relays, or the connection between them (`relay-link`) |
| `queuedObjects` rises and `objectsForwarded` does not increase, or `deliveryStalls` increases | Sending toward the subscriber: the relay's `transport` set for the session (`cwndBlockedTime`, `flowBlockedTime`), or the relay's load (`relay`) |
| `objectsDropped` increases | The relay's delivery timeouts or policy |
| None of `objectsForwarded`, `objectsDropped`, and `queuedObjects` increases | Upstream of the relay, or the relay's filters or policy for the subscription |
| `objectsForwarded` increases, but the subscriber's `objectsReceived` does not | The last hop, or the subscriber's transport |
| Objects arrive, but frames are not decoded or playback stalls | The subscriber's media or playback layer (`inbound-media`, `playback`) |
{: title="Locating a Problem"}


# Relay Metric Sets {#relay-metrics}

## Reports from a Relay

A relay is a Reporter in the sense of {{MOQ-ANALYTICS}}, and marks its reports with
`relay` set to `true` in the reporter map. The value types, optionality, lifetime
and reset rules, identifiers, and extension rules of {{MOQ-ANALYTICS}} apply to the
metric sets in this document. In particular, a relay omits a member that it cannot
measure, and every member other than `type`, `id`, and `timestamp` is OPTIONAL.

A relay reports the following:

* one `relay` set, which describes the relay as a whole ({{relay-set}});
* `relay-track` sets for the track namespaces or tracks that it carries
  ({{relay-track-set}}), and `relay-link` sets for its connections to other relays
  ({{relay-link-set}});
* for each session, a `session` set with the relay's `role` in that session and
  its `sessionUid`, and a `transport` set. Because the relay sends the media that
  a subscriber receives, the packet loss, congestion window, and bytes in flight
  for that media are in the relay's `transport` set for the subscriber's session;
* for each session, `inbound-track` and `outbound-track` sets for the tracks that
  it receives and sends on that session, and `subscription` sets with the members
  of {{subscription-members}}; and
* `requests` sets, which count its requests by kind, direction, and outcome, for each
  session or for the relay as a whole. Each retry is a separate request.

A relay with many sessions need not report every per-session set to every
collector. It can aggregate them ({{aggregation}}), and report the sets of
individual sessions where a collector needs them, for example to join them with
the reports of a subscriber ({{joining}}).

## relay {#relay-set}

A `relay` set describes one relay: a process, or several that an operator runs as
one. Counters cover all sessions of the relay. Some members of this set and of the
`relay-track` set leave out the sessions of other relays, which a relay identifies
by its configuration or by the authorization of the session.

`name`:
: Attribute. The name that the operator uses for the relay.

`region`:
: Attribute. Where the relay runs, as a deployment-defined name.

`software`:
: Attribute. The name and version of the relay implementation.

`startTime`:
: Attribute. The time at which the relay started, in milliseconds since the Unix
  epoch.

`sessions`:
: Gauge. Established MoQT sessions. Aggregated with `sum`.

`subscriptions`:
: Gauge. Established subscriptions that the relay serves. This counts local
  subscriptions, not viewers or end-to-end subscriptions. Aggregated with `sum`.

`subscribers`:
: Gauge. Sessions with at least one established subscription that the relay
  serves, other than the sessions of other relays. Aggregated with `sum`.

`publishers`:
: Gauge. Sessions that publish at least one track or namespace to the relay, other
  than the sessions of other relays. Aggregated with `sum`.

`tracks`:
: Gauge. Tracks for which the relay holds state. Aggregated with `sum`.

`bytesReceived`, `bytesSent`:
: Counter, bytes. Object payload bytes received and sent.

`queuedBytes`:
: Gauge, bytes. Unsent Object payload retained in forwarding queues that the relay
  manages, counted once per pending downstream delivery. This measures delivery
  backlog. It is not physical memory, and excludes buffers inside the transport.
  Aggregated with `sum`.

`objectsDropped`, `bytesDropped`:
: Counter. Objects, and Object payload bytes, that the relay chose not to send to a
  subscriber, for example because of a delivery timeout or because the subscriber
  fell too far behind, counted once per downstream delivery.

`cacheHits`, `cacheMisses`:
: Counter. Object lookups satisfied, and not satisfied, by the relay cache.

`cacheBytes`:
: Gauge, bytes. Object payload held in the cache, counted once per Full Track Name,
  Group ID, and Object ID. It excludes metadata and is not physical memory.
  Aggregated with `sum`.

`cpuTime`:
: Counter, seconds. CPU time used by the relay.

`cpuCapacity`:
: Gauge. The number of CPUs available to the relay, which need not be an integer.
  Aggregated with `sum`. The CPU utilization over an interval is the increase of
  `cpuTime` divided by the length of the interval and by `cpuCapacity`.

`residentMemory`:
: Gauge, bytes. Resident memory of the relay. Aggregated with `sum`.

## relay-track {#relay-track-set}

A `relay-track` set describes one track namespace at the relay, over all its
tracks and all sessions that receive them. A relay MAY instead report one set for
each track, and then includes `trackName`.

`namespace`, `trackName`:
: Attribute. The track namespace, as a list of strings, and the track name.

`source`:
: Attribute. `publisher` when the relay receives the tracks from a publisher, or
  `relay` when it receives them from another relay.

`sourceId`:
: Attribute. The `id` of the `session` set for the session on which the relay
  receives the tracks, or, when the relay receives them from another relay over a
  connection that is not a MoQT session, the `id` of the `relay-link` set for
  that connection ({{relay-link-set}}).

`subscribers`:
: Gauge. Sessions that receive a track of the set from this relay, other than the
  sessions of other relays. Aggregated with `sum`.

`objectsReceived`, `bytesReceived`:
: Counter. Objects, and Object payload bytes, received from the source.

`objectsSent`, `bytesSent`:
: Counter. Objects, and Object payload bytes, sent, counted once per receiving
  session.

`subscriberBytesSent`:
: Counter, bytes. The part of `bytesSent` that was sent to sessions other than the
  sessions of other relays.

`objectsDropped`, `bytesDropped`:
: Counter. As for the `relay` set.

When the tracks of a namespace arrive from different sources, a set for the
namespace omits `source` and `sourceId`. A relay that reports these sources
reports one set for each track.

## relay-link {#relay-link-set}

A `relay-link` set describes the connection between the reporting relay and one
other relay, whichever protocol it uses.

`peer`:
: Attribute. The reporter `id` of the other relay, when known, for example from its
  reports or by configuration.

`sessionId`:
: Attribute. The `id` of the `session` set, when the connection is a MoQT session.

`state`:
: Attribute. One of `connecting`, `connected`, or `down`.

`smoothedRtt`:
: Gauge, seconds. The smoothed round-trip time.

`bytesSent`, `bytesReceived`:
: Counter, bytes. Object payload bytes sent to and received from the other relay.

## Additional Members of subscription {#subscription-members}

A relay reports a `subscription` set of {{MOQ-ANALYTICS}} for each subscription that
it serves, with the following additional members. They describe the delivery of
one track to one subscriber, as seen by the relay, and are counted as described in
{{counting}}.

`objectsForwarded`, `bytesForwarded`:
: Counter. Distinct, complete Objects, and their payload bytes, handed to the
  outgoing transport for this subscription. The handoff does not establish
  receipt, decoding, or playback.

`objectsDropped`, `bytesDropped`:
: Counter. As for the `relay` set, for this subscription.

`queuedObjects`, `queuedBytes`:
: Gauge. Objects accepted for this subscription that the relay has not finished
  handing to the transport and has not dropped, and their unsent payload bytes.
  Excludes buffers inside the transport and the shared cache. Aggregated with
  `sum`.

`deliveryStalls`:
: Counter. Times that delivery for this subscription made no progress for at least
  `deliveryStallThreshold` while Objects were queued for it.

`totalDeliveryStallTime`:
: Counter, seconds. Time that delivery for this subscription spent in the stalls
  counted in `deliveryStalls`, each from the last progress before it until delivery
  resumed or the subscription ended.

`deliveryStallThreshold`:
: Attribute, seconds. The time without progress after which the relay counts a stall. A
  relay that reports `deliveryStalls` or `totalDeliveryStallTime` MUST report it.

An Object is identified by its Full Track Name, Group ID, and Object ID, and is
counted at most once in each member during the lifetime of the set. Incomplete
Objects, status Objects, duplicates, and retransmissions are not counted. Objects
served from the cache are counted like any other, and the set does not say where an
Object came from. A relay that cannot attribute Objects to one subscription, for
example because it serves several subscriptions with one delivery, omits these
members.


# Producing a Relay's Reports {#producing}

A relay publishes its metric sets on an analytics track ({{MOQ-ANALYTICS}}),
exports them to a monitoring system ({{export}}), or both. A relay agent can do so
for a relay that does not produce metric sets, by deriving them from records that
the relay keeps. A relay agent:

* reports under the reporter `id` of the relay;
* omits the members that it cannot derive from the relay's records; and
* takes the `sessionUid` of a session from the relay's record of that session, and
  omits it when the relay does not record it.


# Joining the Reports of a Delivery {#joining}

A collector joins the metric sets that describe one session as {{MOQ-ANALYTICS}}
describes:

Session UID:
: Both endpoints of a session report the same `sessionUid` in their `session`
  sets. The client learns the value from SETUP or from the relay's `session` set
  on the session-level analytics track ({{relay-view}}). For a session between
  two relays, the downstream relay is the client of the session and reports the
  value that the upstream relay assigned.

Implicit binding:
: Reports delivered by reverse path, including those on the client's
  session-level analytics track ({{client-reports}}), arrive on the session that
  they describe, and the receiving relay joins them with its own sets for that
  session without an identifier.

Inference:
: Without either, a collector can only infer which sets belong together, and
  records that the join is inferred.

Joining by time also requires that reporters' clocks are synchronized. A collector
allows for clock differences between reporters, and compares increases over
overlapping intervals ({{relations}}).

The join happens at a collector, under the authorization of the operator or the
requesting party. A client sees only its own measurements and its edge relay's
view of its session ({{session-track}}).

## Finding a Session {#incidents}

A client that reports a problem, for example to the service it uses, includes the
session UID of the affected session. The operator of its edge relay finds the
relay's records of that session by the same value, and can join them with the
client's own Metric Reports where it receives them. The session UID is new for
each session, so it does not link a client's sessions to one another.

## Following a Track {#path}

To follow the delivery of a track to one subscriber back to its publisher, a
collector:

1. finds the edge relay's `session` set with the `sessionUid` of the subscriber's
   `session` set;
2. takes that relay's `relay-track` set for the track or its namespace, and the
   set that its `sourceId` names. If `source` is `publisher`, that is the
   `session` set of the publisher's session, whose `sessionUid` the publisher also
   reports, and the path ends;
3. otherwise, the named set describes the connection to the upstream relay: a
   `session` set, whose `sessionUid` the upstream relay also reports for the same
   session, or a `relay-link` set, whose `peer` is the reporter `id` of the upstream
   relay; and
4. continues at step 2 with the upstream relay.


# Aggregation {#aggregation}

## Aggregating Metric Sets {#report-aggregation}

An aggregator, which is a collector or a relay that is a collection point, can
aggregate metric sets of the same type from several reporters, for example all
`playback` sets for one track, into a single metric set that it reports under its
own reporter `id`. In an aggregated metric set:

* the `sources` member MUST give the number of metric sets from which the gauges are
  aggregated, where a set that is itself aggregated counts as its own `sources`;
* each counter and counter map, and the `count`, `sum`, and `counts` of each
  histogram, accumulate the increases of the corresponding values in the sources. The
  first value received from a source is an increase from zero. A source that ends, or
  that is replaced by one with a new `id`, does not reduce them;
* a histogram omits `bounds` and `counts` when its sources use different bounds. Its
  `min` is the least and its `max` the greatest of the corresponding values, and each
  is omitted when a source does not report it;
* each gauge is aggregated by its rule ({{MOQ-ANALYTICS}}), and is omitted when that
  rule is `none` or when any source does not report it. A `mean` is weighted by the
  `sources` of each set, which is 1 for a set that is not itself aggregated;
* an attribute is included only if it has the same value in every source; and
* members that identify a session, a peer, or another metric set (`sessionId`,
  `transportId`, `trackId`, `trackIds`, `sessionUid`, `peerReporterId`, `requestId`,
  and `sourceId`) are omitted.

The `timestamp` of an aggregated metric set is the time at which the aggregation
was performed. Gauges whose `timestamp` values differ by more than the reporting
interval in effect SHOULD NOT be aggregated. Metric sets with the `observer`
`peer` MUST NOT be aggregated with metric sets that their reporter measured
itself.

An aggregator MUST NOT aggregate metric sets from reporters whose reports it is
not permitted to read. An aggregated metric set is a claim of the aggregator, and
MUST NOT be presented as the observation of any single reporter.

## Aggregating Across Relays {#fleet}

The rules of {{report-aggregation}} apply to the metric sets of several relays.
Gauges are summed only over relays whose scopes do not overlap. The `subscribers`
members of the `relay` and `relay-track` sets exclude the sessions of other
relays, so that their sum counts each subscriber session once.


# Session-Level Analytics Track {#session-track}

The two endpoints of a MoQT session can send each other Metric Reports about that
session on a session-level track ({{MOQT}}). Such a track belongs to one session,
is managed by the MoQT implementation rather than the application, is not
forwarded by relays, and needs no announced namespace. {{MOQ-ANALYTICS}}
describes the track from the side of the client. This section describes it from
the side of a relay that is the server of the session. A relay that is the client
of a session with another relay takes the client's part, as {{MOQ-ANALYTICS}}
describes.

A relay uses the track to:

* give the client measurements that the client cannot make itself, such as the
  state of the relay's queues and of the QUIC connection in the direction toward
  the client. They show where the delivery of a subscription stopped
  ({{reading-view}});
* tell the client where the relay's operator wants the client's analytics
  delivered ({{guidance}}); and
* receive the client's own Metric Reports about the session
  ({{client-reports}}).

## The .session/analytics Track

The track has a Track Namespace of one field, `.session`, and the Track Name
`analytics`. Either endpoint of a session MAY serve it. Each endpoint requests
the other's track with SUBSCRIBE. The Full Track Name is the same in both
directions: a SUBSCRIBE asks for the track of the endpoint that receives it.

An endpoint that does not serve the track rejects the request with
DOES_NOT_EXIST, as {{MOQT}} requires for an unrecognized session-level track.
The request therefore also tests for support, and the requesting endpoint MUST
continue the session when it is rejected.

The track carries Metric Reports in the JSON encoding of {{MOQ-ANALYTICS}}, mapped
to Groups and Objects as {{MOQ-ANALYTICS}} defines for analytics tracks. The
endpoint that serves the track:

* sends reports only while the subscription is established and its forward
  state allows it;
* SHOULD use the publisher priority 255, the lowest, so that reports yield to
  media; and
* MAY end the track at any time with PUBLISH_DONE.

A server chooses its reporting interval, which SHOULD NOT be shorter than one
second. A client uses the interval that the server's guidance requests, or that
its configuration gives.

The reporter `id` in a relay's reports on the track identifies the relay for this
track only, and MAY differ from the one in the relay's other reports. Each
endpoint joins the reports that it receives with its own by the session on which
they arrive.

## The Relay's View of a Session {#relay-view}

A relay that serves the track reports only what concerns the session on which it is
served:

* the `session` set, with the `sessionUid` of the session;
* the `transport` set, as measured by the relay;
* `outbound-track` and `inbound-track` sets for the tracks that the relay sends and
  receives on the session; and
* `subscription` sets for the subscriptions on the session, with the members of
  {{subscription-members}}.

The `session` set carries the session UID also when the relay did not send the
SESSION_UID Setup Option, for example because the session uses a version of MoQT
that cannot carry it, so that the client can report it. Its `state` is
`draining` once the relay has sent GOAWAY.

The relay MUST NOT include a metric set that describes another session, a
connection to another relay, a track over all of its sessions, or the relay as a
whole. It MAY omit any member, round values, lengthen the reporting interval,
decline to serve the track, or end it at any time, without affecting the delivery
of media ({{security}}). It MUST NOT subscribe upstream, fetch, or fill its cache
in order to produce its view, and it limits the rate and the size of its reports.
A member that the relay cannot measure or does not disclose is omitted, and the
relay need not say why.

The relay's view describes one relay at one time. The absence of a view or of a
member does not indicate that delivery is healthy.

## Reading the Relay's View {#reading-view}

A client can compare two successive `subscription` sets of a subscription that has
stalled. {{locating}} gives the meaning of the changes between them, and the
relay's `transport` set shows whether congestion control or flow control blocks
the relay's sending on the session.

The relay's view does not describe refused requests. The Error Code and Retry
Interval of REQUEST_ERROR ({{MOQT}}) tell the client whether and when a request
can be retried.

## Passing On the Relay's View {#passing-on}

A client that sends its Metric Reports to a collector other than the relay MAY
include the metric sets that it received from the relay, marked as observations of
its peer as {{MOQ-ANALYTICS}} describes. The collector then has both views of the
session in one report, although it has no connection to the relay. With the
`sessionUid` in the relay's `session` set, it can also find the records that the
relay's operator collected for the same session, if it is authorized to see them.
The client does not pass on the relay's `guidance`, which can carry
authorization.

Metric sets that a client passes on are claims of that client. A collector SHOULD
use the relay's own records where it has them.

## Guidance to the Client {#guidance}

A relay MAY give guidance in the `guidance` field of its reports on the track
({{MOQ-ANALYTICS}}). Guidance is the request of the relay's operator for this
session. It is separate from the request that a catalog makes on behalf of the
service that publishes the content, and the client honors each as its
configuration allows. With guidance, a relay tells the client:

* in `delivery`, where the client delivers the analytics tracks that it would
  publish on this session by reverse-path delivery: on this session (`session`,
  the default), at the collection point that `connectionURI` names
  (`collector`), or at neither (`none`);
* in `namespace`, `trackName`, and `authInfo`, an analytics track on which the
  operator asks for the client's reports at that collection point; and
* in `metricSets` and `reportInterval`, the metric sets and the interval that the
  operator asks for, there or on the client's session-level analytics track.

A relay chooses `delivery` by what it does with analytics:

* `session` when it forwards or aggregates the analytics tracks that arrive on
  the reverse path;
* `collector` when its operator collects analytics at another collection point,
  for example to keep the work of reading reports off the relay; and
* `none` when it accepts no analytics tracks on the session, for example under
  load.

With `collector`, the client publishes those analytics tracks at the collection
point instead of on the session, each with the namespace, name, and
authorization that its own request gives. This has the effect of a Redirect,
given before or after the client publishes the tracks. A relay that moves
analytics tracks to a collection point is responsible for ensuring that the
collection point accepts their authorization, as for a Redirect
({{MOQ-ANALYTICS}}). With `none`, the client does not publish them, and ends
those that it already publishes on the session. `delivery` does not apply to the
client's session-level analytics track, which the relay asks for by subscribing
({{client-reports}}).

Guidance concerns only the session on which it is served. It does not apply to
analytics tracks that the client delivers to other collection points. Each
`guidance` map replaces the one before it. A relay that gives guidance includes
it in every report in which it includes every current metric set, and in the
first report after the guidance changes. A relay can change its guidance during
the session, for example when its load changes. The client then moves its
analytics tracks, does not resend reports that it has already delivered, and
continues their `sequence`.

Guidance does not enable reporting, and does not widen the metric sets that the
client's configuration permits. A client honors the relay's requests only when
its configuration enables reporting for the server of the session
({{MOQ-ANALYTICS}}).

A relay that wants the reports of a sample of its clients asks for them on the
sessions of that sample only.

## Reports from the Client {#client-reports}

A relay asks for the client's own Metric Reports about the session by subscribing
to the client's session-level analytics track. A client MUST NOT serve the track
unless its configuration enables reporting for the server of the session; a
server that subscribes to the track does not by itself enable it
({{MOQ-ANALYTICS}}). A client that does not serve the track rejects the request
with DOES_NOT_EXIST, so the rejection does not tell the relay whether the client
implements the track.

The client's reports arrive on the session that they describe. The relay joins
them with its own metric sets for that session without an identifier
({{joining}}), and records the client's reporter `id` in the `peerReporterId`
member of its `session` set. No namespace is announced for each client, and the
client needs no authorization to publish in one.

The relay's operator asked for these reports, and is their requesting party. The
relay can:

* read them, for example to compare the client's playback with its own view of
  the session;
* aggregate them with the reports of other clients ({{report-aggregation}}); and
* pass on the client's metric sets to its operator's collector (F3) in its own
  reports, marked as observations of its peer as {{MOQ-ANALYTICS}} describes.

A relay does not forward the client's track to other sessions ({{MOQT}}). A relay
that already receives the client's reports on the reverse path, and may read
them ({{flow}}), need not ask for them on the session-level analytics track.


# Export to Monitoring Systems {#export}

A relay or its relay agent can export the relay's metric sets to a monitoring
system, such as one using OpenMetrics {{OPENMETRICS}} or OpenTelemetry {{OTEL}},
instead of or in addition to publishing them on an analytics track. It then uses
the naming rule of {{MOQ-ANALYTICS}}, so that, for example, `queuedBytes` of the
`relay` set is exported as `moq_relay_queued_bytes`, and `objectsDropped` of the
`relay-track` set as `moq_relay_track_objects_dropped_total`. The `name` and
`region` of the `relay` set are exported as attributes of the relay rather than as
metrics.

The per-session sets of a relay with many sessions are not suitable as time series,
for the reasons that {{MOQ-ANALYTICS}} gives for high-cardinality identifiers. A
relay exports aggregates of them as metrics, and the sets of individual sessions as
records, for example as log records, where a collector needs them. A relay that
exports the records of individual sessions includes the session UID only when the
monitoring system has the same access control and retention as the relay's own
records of those sessions.

An implementation MAY use the session UID as the identifier of the session in its
qlog {{MOQ-QLOG}}, so that metric sets and event traces of one session can be
joined.


# Security Considerations {#security}

The session-level analytics track carries information in both directions between
the two endpoints of one session. The relay's view discloses measurements of the
client's own session, most of which a client with its own QUIC implementation can
make already. The state of the relay's queues for the client's subscriptions is
new to the client, and can hint at the load of the relay or at the activity of
other clients, particularly when a client samples it repeatedly or relates it to
timing. A relay can omit the queue members, round values, lengthen the reporting
interval, or decline to serve the track.

A relay does no work upstream to produce its view of a session ({{relay-view}}),
which prevents a client from using the session-level track to make a relay
subscribe, fetch, or fill its cache.

A `connectionURI` in guidance ({{guidance}}) directs a client to another
endpoint. A client MUST NOT follow a `connectionURI` from guidance that it did
not receive from the server of an authenticated MoQT session ({{MOQ-ANALYTICS}}).
Tokens in guidance SHOULD be scoped to the analytics track and have a short
lifetime. Guidance lets a relay move the analytics tracks that the client
publishes on its session to another collection point, or stop them, as a
Redirect or a refusal can. It gives the relay no control over analytics tracks
that the client delivers to other collection points, and does not enable
reporting.

Reports on a client's session-level analytics track are claims of that client. A
relay SHOULD limit their size and rate, as for any analytics track
({{MOQ-ANALYTICS}}).

Metric Reports are claims of their reporter, even when they arrive over an
authenticated session ({{MOQ-ANALYTICS}}). The relay's view that a client passes on
is a claim of that client. Aggregated metric sets are claims of the party that
aggregated them.

A relay's own metric sets reveal its topology, through `relay-link` sets and the
`sourceId` of `relay-track` sets, and its load. Analytics tracks that carry them
are subject to the same authorization as other tracks. When they cross relays that
are not operated by the operator, they can be protected end to end with
{{SECURE-OBJECTS}}.

A relay agent reads records that describe individual sessions, and is subject to
the same access controls as those records.

Anyone who knows the session UID of a session can send reports that claim it.
Endpoints and collectors SHOULD keep it out of public data and out of logs that
others can read.


# Privacy Considerations

A relay's per-session metric sets describe the viewing of individual clients. They
go only to the relay's operator (F3) and, aggregated under the conditions of
{{report-aggregation}}, to the requesting party. The relay's view of a session goes
only to the client of that session.

A client's reports on its session-level analytics track go only to the relay at
the other end of its session, and only when the client's configuration enables
reporting for that relay ({{client-reports}}). The relay's operator holds them
under the same access controls and retention as its own records of the session.

Aggregation reduces the per-client data that leaves a relay, but an aggregate over
few sources, or a series of aggregates, can still reveal the activity of one client.
A relay or collector SHOULD NOT disclose an aggregate over so few sources that it
describes an identifiable client.

Track namespaces and names in `relay-track` sets can reveal what is watched, and a
relay MAY omit them as {{MOQ-ANALYTICS}} describes. No metric set in this document
carries a network address of a client.

The session UID links the records of a session held by different parties. It
links nothing across sessions, and access to the joined records is subject to the
same controls and retention as the records themselves.


# IANA Considerations

This document requests that IANA register the following entry in the "Session-Level
Track Names" registry established by {{MOQT}}:

Track Namespace:
: (empty, under the `.session` namespace)

Track Name:
: `analytics`

Description:
: Metric Reports about the session, from either endpoint of the session to the
  other

Change Controller:
: IETF

Specification:
: {{session-track}} of this document, and {{MOQ-ANALYTICS}}

{{MOQ-ANALYTICS}} anticipates a registry of metric set types and members. Once it
exists, this document will request the registration of the `relay`, `relay-track`,
and `relay-link` metric set types, their members, and the additional members of
`subscription`.


# Use of Generative AI
{:numbered="false"}

Generative AI tools were used to assist with drafting and editing text for this
document. All AI-generated content was reviewed and approved by the author.


--- back

# CDDL {#cddl}

The following CDDL {{CDDL}} adds the metric sets of this document to the
`$metric-set` socket of {{MOQ-ANALYTICS}}, whose rules it uses.

~~~ cddl
$metric-set /= relay-set / relay-track-set / relay-link-set

relay-set = {
  set-common<"relay">,
  ? name: tstr,
  ? region: tstr,
  ? software: tstr,
  ? startTime: timestamp,
  ? sessions: uint,
  ? subscriptions: uint,
  ? subscribers: uint,
  ? publishers: uint,
  ? tracks: uint,
  ? bytesReceived: counter,
  ? bytesSent: counter,
  ? queuedBytes: uint,
  ? objectsDropped: counter,
  ? bytesDropped: counter,
  ? cacheHits: counter,
  ? cacheMisses: counter,
  ? cacheBytes: uint,
  ? cpuTime: seconds,
  ? cpuCapacity: number,
  ? residentMemory: uint,
  * ext-key => any,
}

relay-track-set = {
  set-common<"relay-track">,
  track-ref,
  ? source: "publisher" / "relay",
  ? sourceId: tstr,
  ? subscribers: uint,
  ? objectsReceived: counter,
  ? bytesReceived: counter,
  ? objectsSent: counter,
  ? bytesSent: counter,
  ? subscriberBytesSent: counter,
  ? objectsDropped: counter,
  ? bytesDropped: counter,
  * ext-key => any,
}

relay-link-set = {
  set-common<"relay-link">,
  ? peer: tstr,
  ? sessionId: tstr,
  ? state: "connecting" / "connected" / "down",
  ? smoothedRtt: seconds,
  ? bytesSent: counter,
  ? bytesReceived: counter,
  * ext-key => any,
}

$$subscription-members //= (
  ? objectsForwarded: counter,
  ? bytesForwarded: counter,
  ? objectsDropped: counter,
  ? bytesDropped: counter,
  ? queuedObjects: uint,
  ? queuedBytes: uint,
  ? deliveryStalls: counter,
  ? totalDeliveryStallTime: seconds,
  ? deliveryStallThreshold: seconds,
)
~~~
{: title="Relay Metric Sets CDDL"}


# Open Issues {#open-issues}
{:removeinrfc="true"}

1. Should the session-level analytics track have a sub-space, so that an
   endpoint can ask for part of its peer's reports, such as those about one
   subscription? A client with many subscriptions could then bound the size of
   the relay's view. Candidate forms are (a) a track for each subscription, named
   by its Request ID in the namespace `.session`, `analytics`, to which the peer
   subscribes one by one or by prefix with SUBSCRIBE_TRACKS: each track carries
   only the sets of its subscription and ends with it, but the namespace needs a
   registration of its own and each subscription costs one more; and (b) one
   track, with a SUBSCRIBE parameter that selects metric set types or
   subscriptions: no new names, and REQUEST_UPDATE can change the selection, but
   the parameter needs a registration of its own.
2. Which members of the `relay` set should every relay report?
3. How should a relay count the members of {{subscription-members}} when it serves
   several subscriptions with one delivery?
4. Should guidance carry further information about the hop, such as the name or
   region of the edge relay, or a sampling rate? The session UID already lets
   the operator find its own records of the session, and a relay samples by
   asking for reports on some sessions only.
5. Should an endpoint be able to start its session-level analytics track with
   PUBLISH, so that a client can offer its reports without waiting for the
   relay's SUBSCRIBE? {{MOQT}} passes a PUBLISH for an unrecognized
   session-level track to the application, which then has to handle it.


# Acknowledgments
{:numbered="false"}

The use cases in which a client learns from its relay what happened to its
requests, and the per-request counters from which the members in
{{subscription-members}} are derived, were first described by Altanai Bisht in
{{BISHT}}. Thanks also to the participants in the MOQ working group who discussed
{{ISSUE1692}}.
