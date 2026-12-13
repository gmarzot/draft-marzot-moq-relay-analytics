---
title: "Relay Analytics and Diagnostics for Media over QUIC Transport"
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
 - diagnostics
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
  RELAY-DIAG: I-D.altanai-moq-relay-diagnostics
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

Relays in a Media over QUIC Transport (MoQT) deployment observe what neither the
publisher nor the subscriber of a track can: each session they serve, what they
queue, drop, or serve from their cache, how a track travels between relays, and
how loaded they are.

This document defines how a relay reports these observations with the metric
sets and Metric Reports of the MoQT analytics data model, how relays aggregate
the reports of others, and how a collector joins the reports of publishers,
relays, and subscribers into one account of a delivery. It aligns the points at
which each of them counts the Objects of a track, so that their counts can be
compared hop by hop. It defines a session-level track on which a relay gives the
client of a session the relay's view of that session, and describes how this
track and existing MoQT signals let a client learn, within limits that the relay
sets, what happened to its own requests.

--- middle

# Introduction

A MoQT {{MOQT}} subscriber terminates only the last hop of a path that can cross
several relays. When delivery degrades, what the subscriber can measure locally
rarely tells it why. The cause can lie at the publisher, at any relay, on a link
between relays, or on the last hop, and the subscriber cannot see past its own
session. The relay that serves it knows more, and so does each relay upstream.

{{MOQ-ANALYTICS}} defines a data model for MoQT measurements: metric sets that any
endpoint can report, a Metric Report that carries them, the delivery of reports as
Objects on analytics tracks, and a session identifier that lets the reports of the
two endpoints of a session be joined. This document completes that model for
relays, so that the two documents together describe every report in a MoQT
delivery, where it travels, and how it relates to the others. This document
defines:

* the flows of analytics among publishers, relays, subscribers, and collectors
  ({{flow}});
* the points at which each of them counts the Objects of a track, and the
  relations between those counts ({{counting}});
* metric sets with which a relay describes itself, the tracks it carries, and its
  links to other relays, and the members that it adds to a subscription
  ({{relay-metrics}});
* the aggregation of metric sets at a relay and across relays ({{aggregation}});
* a session-level track on which a relay and its peer exchange analytics about
  their session ({{session-track}});
* how a client uses that track, and existing MoQT signals, to diagnose its own
  requests ({{diagnostics}}); and
* how a collector joins the reports of a delivery ({{joining}}).

The diagnostics in {{diagnostics}} address the problem described in
{{ISSUE1692}} and {{RELAY-DIAG}}: how a client can learn from its relay why one of
its requests failed or stalled, without the relay disclosing more about itself or
about other clients than it chooses to.

## Division of Work

The following table shows where each part of the model is specified.

| Topic | Specified in |
|---|---|
| Value types, optionality, lifetime, and identifiers | {{MOQ-ANALYTICS}} |
| Metric sets that any endpoint reports | {{MOQ-ANALYTICS}} |
| Metric Reports, analytics tracks, and their delivery | {{MOQ-ANALYTICS}} |
| The SESSION_UID Setup Option | {{MOQ-ANALYTICS}} |
| Analytics flows and counting points | This document |
| Metric sets of a relay | This document |
| Aggregation | This document |
| The session-level analytics track and diagnostics | This document |
| Joining the reports of a delivery | This document |
{: title="Division of Work"}


# Conventions and Definitions

{::boilerplate bcp14-tagged}

This document uses the terms defined in {{MOQT}} and {{MOQ-ANALYTICS}}, including
Reporter, Collector, Metric Set, Member, Metric Report, Analytics Track,
Collection Point, Reverse-Path Delivery, and Session UID. Client and server are
the roles in a session, and publisher and subscriber are roles for a track. A relay
is the server of the sessions that it accepts and the client of the sessions that
it opens, and on each session it can be the subscriber of some tracks and the
publisher of others. In addition:

Upstream, Downstream:
: Toward the publisher, and toward the subscribers, of the track under
  discussion.

Serving Relay:
: The relay at the other end of a subscriber's session.

Operator:
: The party that runs a relay.

Requesting Party:
: The party on whose behalf analytics about a delivery are collected, usually the
  service that publishes the content. Only a relay operated by or on behalf of the
  requesting party reads the Metric Reports of other reporters
  ({{MOQ-ANALYTICS}}).

Diagnostic:
: Information that a relay gives a client about that client's own session and
  requests, when the client asks for it. Analytics, by contrast, are reported
  periodically to a collector.


# Analytics Data Flow {#flow}

{{fig-flow}} shows the flows of analytics in a delivery through two relays.

~~~
 +----------------------------------------------------------+
 |                        Collectors                        |
 +---^----------------^----------------^---------------^----+
     |                |                |               :
     | F1             | F3, F4         | F3, F4        : F1
     |                |                |               :
 +---+-------+   +----+----+      +----+----+   +------+-----+
 | Publisher |==>| Relay A |=====>| Relay B |==>| Subscriber |
 +-----------+   +----^----+      +--+---+--+   +------+-----+
                      |              |   |             |
                      +----- F4 -----+   +<- F1, F2 -->+

 ===>  media     --->  analytics     ...>  analytics, if not
                                           by reverse path
~~~
{: #fig-flow title="Analytics Flows"}

| Flow | From, to | Carries | Specified in |
|---|---|---|---|
| F1 | A publisher or subscriber, to its relay by reverse path or to another collection point | Its own metric sets | {{MOQ-ANALYTICS}} |
| F2 | Either endpoint of a session, to the other | Metric sets about that session only | {{session-track}} |
| F3 | A relay, to its operator's collector | Its metric sets ({{relay-metrics}}) | This document and {{MOQ-ANALYTICS}} |
| F4 | A relay that aggregates, to an upstream relay or the requesting party's collector | Aggregated metric sets | {{aggregation}} |
{: title="Analytics Flows"}

Each flow has its own audience:

* F1 reports are read by the requesting party. A relay that receives them on the
  reverse path forwards, aggregates, or redirects them as {{MOQ-ANALYTICS}}
  describes, and reads them only if it is operated by or on behalf of the
  requesting party.
* F2 is the only flow from a relay to an ordinary client, and carries only
  measurements of that client's own session.
* F3 reports are read by the operator. They need not travel over MoQT: an operator
  can export the same metric sets to a monitoring system ({{export}}).
* F4 reports are read by the requesting party, and contain only metric sets that
  the aggregating relay is permitted to read.

A collector joins the reports of all flows that it receives ({{joining}}). The
operator's and the requesting party's collectors are the same when the operator
runs its relays on behalf of the requesting party.

## Who Observes What {#observers}

Each quantity in a delivery is measured best by one party, usually the one that
acts on it. A collector uses the measurement of that party when it has it.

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
describes what the subscriber sends ({{MOQ-ANALYTICS}}). This matters most for
subscribers in web browsers, which can measure little of their transport, and is
one reason for a relay to give its view to the client (F2).


# Counting Points {#counting}

An Object of a track is counted at several points between its publisher and a
subscriber. This section aligns those points, so that the counts of different
reporters can be compared.

1. The publisher counts the Objects that it sends on its session to the first
   relay, in `objectsSent` of its `outbound-track` set.
2. Each relay counts the Objects that it receives, in `objectsReceived` of its
   `relay-track` set for the track, and of its `inbound-track` set for the
   session on which they arrive.
3. For each subscription that it serves, a relay counts the Objects that it
   accepts into the forwarding path of that subscription, after its filters and
   policy, in `objectsObserved` ({{subscription-members}}).
4. Each Object so accepted is then handed to the transport, counted in
   `objectsForwarded`; or dropped, counted in `objectsDropped`; or it is still
   held, counted in `queuedObjects`.
5. The next relay downstream counts the Objects at step 2, and a subscriber counts
   them in `objectsReceived` of its `inbound-track` set. Objects that it
   determines not to have been received are counted in `objectsLost`.
6. A subscriber that decodes and plays the media counts frames in its
   `inbound-media` set, and Objects not rendered in its `playback` set. How
   Objects map to frames depends on the packaging; with {{LOC}}, each Object
   carries one frame.

## Relations Between the Counts {#relations}

A relay that reports `objectsObserved`, `objectsForwarded`, `objectsDropped`, and
`queuedObjects` for a subscription SHOULD count them so that, in every
`subscription` set, `objectsObserved` equals the sum of the other three. An Object
of which only part has been handed to the transport is counted in `queuedObjects`
until its handoff completes.

Across one hop, over an interval much longer than Objects take to cross it, the
increase in the sender's count of Objects sent or forwarded is at least the
increase in the receiver's count of Objects received. The difference consists of Objects in flight, Objects lost in transport
(for example, datagrams), and Objects on streams that the sender reset after
handing them to the transport. A difference that persists and grows locates
trouble on that hop. A brief difference reflects Objects in flight and means
nothing.

Counts are comparable only when they are made alike:

* Distinct Objects: a relay counts each distinct, complete Object at most once in
  each member. A subscriber reports Objects received more than once in
  `duplicates` ({{MOQ-ANALYTICS}}).
* Scope: a `subscription` set counts one subscription, whereas an `inbound-track`
  or `outbound-track` set counts one track on one session. A subscriber's
  `inbound-track` set compares with the `outbound-track` set of its serving relay
  for the same session. The `objectsSent` of that `outbound-track` set is the sum
  of `objectsForwarded` over the subscriptions to the track on that session.
* Resets: increases are computed within one metric set `id` on each side, since a
  new `id` marks a reset of its counters ({{MOQ-ANALYTICS}}).
* Time: reporters sample at different times with different clocks. Collectors
  compare increases over overlapping intervals, never cumulative totals.

## Locating a Problem {#locating}

The following table shows where to look, given how the counts of a track change
over an interval. It indicates where a problem is likely to be, not its cause.

| What the counts show | Where to look |
|---|---|
| `objectsReceived` stops increasing at the serving relay and at every relay upstream of it | The publisher, or its session to the first relay |
| `objectsReceived` increases at one relay but not at the next relay downstream | The first of the two relays, or the connection between them (`relay-link`) |
| `objectsObserved` increases, `objectsForwarded` does not, and `queuedObjects` rises | Sending toward the subscriber: the relay's `transport` set for the session (`cwndBlockedTime`, `flowBlockedTime`), or the relay's load (`relay`) |
| `objectsObserved` and `objectsDropped` increase together | The relay's delivery timeouts or policy |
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
* `relay-track` sets for the tracks it carries ({{relay-track-set}}), and
  `relay-link` sets for its connections to other relays ({{relay-link-set}});
* for each session, a `session` set with the relay's `role` in that session and
  its `sessionUid`, and a `transport` set. Because the relay sends the media that
  a subscriber receives, the packet loss, congestion window, and bytes in flight
  for that media are in the relay's `transport` set for the subscriber's session;
* for each session, `inbound-track` and `outbound-track` sets for the tracks that
  it receives and sends on that session, and `subscription` sets with the members
  of {{subscription-members}}; and
* `requests` sets, which count its requests by kind and outcome in both
  directions, for each session or for the relay as a whole. Each retry is a
  separate request.

A relay with many sessions need not report every per-session set to every
collector. It can aggregate them ({{aggregation}}), and report the sets of
individual sessions where a collector needs them, for example to join them with
the reports of a subscriber ({{joining}}).

## relay {#relay-set}

A `relay` set describes one relay: a process, or several that an operator runs as
one. Counters cover all sessions of the relay.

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

`fetches`:
: Gauge. Active FETCH requests. Aggregated with `sum`.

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

`deliveryTimeoutResets`:
: Counter. Data streams that the relay terminated because of a delivery timeout,
  counted once per stream and not once per affected Object.

`cacheHits`, `cacheMisses`:
: Counter. Object lookups satisfied, and not satisfied, by the relay cache.

`cacheBytes`:
: Gauge, bytes. Object payload held in the cache, counted once per Full Track Name,
  Group ID, and Object ID. It excludes metadata and is not physical memory.
  Aggregated with `sum`.

`processingTime`:
: Histogram, seconds. Time from receiving a request to forwarding it or
  responding.

`heldTime`:
: Histogram, seconds. Time Objects were held in a relay queue before being sent.

`availabilityTime`:
: Histogram, seconds. Time from receiving an Object to it being available to
  subscribers.

`cpuTime`:
: Counter, seconds. CPU time used by the relay.

`cpuCapacity`:
: Gauge. The number of CPUs available to the relay, which need not be an integer.
  Aggregated with `sum`. The CPU utilization over an interval is the increase of
  `cpuTime` divided by the length of the interval and by `cpuCapacity`.

`residentMemory`:
: Gauge, bytes. Resident memory of the relay. Aggregated with `sum`.

`duress`:
: Gauge. A deployment-defined load indicator between 0 and 1. Aggregated with
  `max`.

## relay-track {#relay-track-set}

A `relay-track` set describes one track at the relay, over all sessions that
receive it. A relay MAY instead report one set for all tracks of a namespace, and
then omits `trackName`.

`namespace`, `trackName`:
: Attribute. The track namespace, as a list of strings, and the track name.

`source`:
: Attribute. `publisher` when the relay receives the track from a publisher, or
  `relay` when it receives the track from another relay.

`sourceId`:
: Attribute. The `id` of the `relay-link` set ({{relay-link-set}}) for the relay
  that the track comes from, or of the `session` set for its publisher.

`subscribers`:
: Gauge. Sessions that receive the track from this relay, other than the sessions
  of other relays. Aggregated with `sum`.

`relays`:
: Gauge. Other relays that receive the track from this relay. Aggregated with
  `sum`.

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

`largestLocation`:
: Gauge. The largest Group and Object received. Aggregated with `max`, comparing
  Group first and then Object.

## relay-link {#relay-link-set}

A `relay-link` set describes the connection between the reporting relay and one
other relay, whichever protocol it uses.

`peer`:
: Attribute. The `name` in the `relay` set of the other relay.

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

`objectsObserved`:
: Counter. Distinct, complete Objects accepted into the forwarding path of this
  subscription, after its filters and policy checks.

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

`lastForwardAge`:
: Gauge, seconds. Time since the last complete Object was handed to the outgoing
  transport, measured with a monotonic clock and rounded up to a precision of the
  relay's choosing. Omitted if there was none. Aggregated with `max`.

An Object is identified by its Full Track Name, Group ID, and Object ID, and is
counted at most once in each member during the lifetime of the set. Incomplete
Objects, status Objects, duplicates, and retransmissions are not counted. Objects
served from the cache are counted like any other, and the set does not say where an
Object came from. A relay that cannot attribute Objects to one subscription, for
example because it serves several subscriptions with one delivery, omits these
members.

## Following a Track Across Relays {#path}

A collector that receives `relay-track` and `relay-link` sets from every relay can
reconstruct the path of a track. From the relay that serves a subscriber, it takes
the `relay-track` set for the track and, while `source` is `relay`, continues at
the relay that the `relay-link` set identified by `sourceId` names as its `peer`.
The path ends at the relay whose `source` is `publisher`.

Two sums over the relays are useful for a track. The sum of `subscribers` is its
audience at that time, since sessions between relays are left out. The sum of
`bytesReceived` over relays with the `source` `publisher` is what its publishers
sent, which can be compared with the sum of `subscriberBytesSent` to find how much
of the delivery the relays took over.

Trouble that begins at a publisher shows at every relay on its paths. Trouble that
begins at a relay or a connection between relays shows at that relay and at those
that it feeds.


# Aggregation {#aggregation}

## Aggregating Metric Sets {#report-aggregation}

A relay that is a collection point can combine metric sets of the same type from
several reporters, for example all `playback` sets for one track, into a single
metric set that it reports under its own reporter `id`. In an aggregated metric
set:

* the `sources` member MUST give the number of metric sets combined;
* each counter is the sum of the corresponding counters;
* each counter map is the sum of the corresponding entries, over the union of
  their keys;
* each histogram is the merge of the corresponding histograms, which requires
  that they use the same bounds;
* each gauge is combined using the rule stated in its definition, and is
  omitted when that rule is `none` or when any combined set does not report it.
  A `mean` is weighted by the `sources` of each set, which is 1 for a metric set
  that is not itself aggregated; and
* an attribute is included only if it has the same value in every combined
  set.

An aggregated metric set can itself be aggregated. Its `sources` is then the sum
of the `sources` of the sets combined, and apart from its `timestamp` the result
is the same as that of combining the original sets at once.

The `timestamp` of an aggregated metric set is the time at which the aggregation
was performed. A relay SHOULD NOT combine metric sets whose `timestamp` values
differ by more than the reporting interval in effect.

A relay chooses which metric sets to combine, and MUST NOT combine sets from
reporters whose reports it is not permitted to read. An aggregated metric set is a
claim by the aggregating relay and MUST NOT be presented as the observation of any
single reporter.

## Aggregating Upstream {#upstream}

A relay operated by or on behalf of the requesting party can publish the metric
sets that it aggregates on its own analytics track, toward the requesting party's
collector or, by reverse path, toward the relay upstream, which can aggregate them
again (F4 in {{fig-flow}}). The volume of analytics leaving the edge then falls
with the number of sets combined. Which sets a relay combines, and over which
attributes, such as per track or per region, is its choice or its configuration.

## Aggregating Across Relays {#fleet}

A collector that builds a view of several relays, such as an operator's fleet or
the relays that serve one track, combines their metric sets by the rules of
{{report-aggregation}}, with the following additions:

* Counters are converted to increases over an interval for each relay and each
  metric set `id` before they are summed, so that the restart of one relay is not
  mistaken for a drop in traffic.
* Gauges are summed only over relays whose scopes do not overlap. The
  `subscribers` of the `relay` and `relay-track` sets leave out the sessions of
  other relays, so that their sum counts each subscriber session once.
* The CPU utilization of several relays is the increase of their summed `cpuTime`
  divided by the length of the interval and by their summed `cpuCapacity`, not the
  mean of their individual utilizations.
* The view states how many relays it covers, and identifies relays whose reports
  are missing or older than the reporting interval, rather than presenting a
  partial view as complete.


# Session-Level Analytics Track {#session-track}

The two endpoints of a MoQT session can exchange analytics about that session on a
session-level track ({{MOQT}}). Such a track belongs to one session, is managed by
the MoQT implementation rather than the application, is not forwarded by relays,
and needs no announced namespace.

This serves two purposes. A relay can give its peer measurements that the peer
cannot make, which matters most for clients in web browsers, where an application
sees little or nothing of the state of the QUIC connection. And a client can give
its Metric Reports to the relay without publishing a namespace of its own.

## The .session/analytics Track

The track has a Track Namespace of one field, `.session`, and the Track Name
`analytics`. Either endpoint of a session MAY serve it, and the two directions are
independent.

An endpoint requests its peer's track with SUBSCRIBE. An endpoint that does not
serve the track rejects the request with DOES_NOT_EXIST, as {{MOQT}} requires for
an unrecognized session-level track. The request therefore also tests for
support, and an endpoint MUST continue the session when it is rejected.

The track carries Metric Reports in the JSON encoding of {{MOQ-ANALYTICS}}, mapped
to Groups and Objects as {{MOQ-ANALYTICS}} defines for analytics tracks. The
sender:

* sends reports only while the subscription is established and its forward state
  allows it;
* SHOULD use the lowest publisher priority, so that reports yield to media;
* chooses the reporting interval, which SHOULD NOT be shorter than one second; and
* MAY end the track at any time with PUBLISH_DONE.

## The Relay's View of a Session {#relay-view}

A relay that serves the track reports only what concerns the session on which it is
served:

* the `session` set, with the `sessionUid` of the session;
* the `transport` set, as measured by the relay;
* `outbound-track` and `inbound-track` sets for the tracks that the relay sends and
  receives on the session; and
* `subscription` sets for the subscriptions on the session, with the members of
  {{subscription-members}}.

The relay MUST NOT include a metric set that describes another session, a
connection to another relay, a track over all of its sessions, or the relay as a
whole. It MAY omit any member, for example the queue members of a subscription
({{security}}).

## Passing On the Relay's View {#passing-on}

A client that sends its Metric Reports to a collector other than the relay MAY
include the metric sets that it received from the relay, marked as observations of
its peer as {{MOQ-ANALYTICS}} describes. The collector then has both views of the
session in one report, although it has no connection to the relay. With the
`sessionUid` in the relay's `session` set, it can also find the records that the
relay's operator collected for the same session, if it is authorized to see them.

Metric sets that a client passes on are claims of that client. A collector SHOULD
use the relay's own records where it has them.

## Client Reports on the Track

A client MAY serve the track to deliver its own Metric Reports to the relay. This is
a form of the reverse-path delivery of {{MOQ-ANALYTICS}}, and its rules on which
relays may read reports apply. A relay subscribes to the track only if it is
permitted to read the client's reports.

Because the reports arrive on the session that they describe, the relay can join
them with its own measurements without an identifier. And because no namespace is
announced, a relay that advertises namespaces to other relays does not advertise one
for each client.

An implementation that serves this track MAY let the application supply metric sets
for the media and playback layers.


# Client-Visible Diagnostics {#diagnostics}

A client whose request fails, or whose subscription stops making progress, needs
enough information to decide whether to wait, retry, change what it requests, or
report a problem. Its relay knows things that would help. The relay also serves
other clients, may belong to an operator that does not disclose its topology,
policy, or load, and cannot spend more on explanations than on delivery. This
section describes what a client can learn, by which mechanism, and within which
limits. Its use cases are those of {{RELAY-DIAG}}.

## Use Cases and Mechanisms

| Question of the client | Mechanism |
|---|---|
| Was my request refused, and is it worth retrying? | The Error Code, Retry Interval, and Error Details of REQUEST_ERROR ({{refused}}) |
| My subscription is established but Objects stopped arriving. Where did progress stop? | The relay's view on the session-level track ({{stalls}}) |
| Does this relay offer diagnostics? | A SUBSCRIBE to the session-level track ({{support}}) |
| How can the operator find my session when I report a problem? | The session UID ({{incidents}}) |
{: title="Diagnostic Use Cases"}

### Refused Requests {#refused}

{{MOQT}} already gives a client most of what it needs to act on a refused request.
The Error Code of REQUEST_ERROR gives a category, such as UNAUTHORIZED,
EXCESSIVE_LOAD, or DOES_NOT_EXIST, and the Retry Interval says whether and when the
request can be retried. Neither says whether the relay that sent the error made the
decision or passed on an error from upstream ({{open-issues}}).

A relay's `requests` sets record the errors of a session for its operator. They
tell the client nothing that it did not receive itself, and a relay does not send
them on the session-level track.

### Stalled Subscriptions {#stalls}

A client subscribes to its relay's session-level track when it notices a stall, or
keeps a subscription to it. Two successive `subscription` sets for the stalled
subscription show where progress stopped at the relay:

* If `objectsObserved` does not increase, the relay has accepted nothing new for the
  subscription. The cause lies upstream of the relay or in its policy, and the set
  does not say which.
* If `objectsObserved` increases but `objectsForwarded` does not, the Objects are
  held or dropped at the relay. If `queuedObjects` rises, they wait for the
  transport, which can be blocked by congestion or flow control on the client's own
  session, as the relay's `transport` set shows, or by the relay's load. If
  `objectsDropped` rises, they expired or were discarded.
* If `objectsForwarded` increases while the client receives nothing, delivery stalls
  on the last hop or in the client.

`lastForwardAge` gives part of this answer from a single report.

### Learning Whether Diagnostics Are Offered {#support}

A client learns whether a relay serves the session-level track by subscribing to
it; a relay that does not rejects the request with DOES_NOT_EXIST. The name of the
track identifies the feature and nothing about the relay's implementation or
deployment. A relay that serves the track still decides what to include in it.

### Operator-Assisted Incidents {#incidents}

A client that reports a problem, for example to the service it uses, includes the
session UID of the affected session. The operator of the relay finds its records
of that session by the same value ({{joining}}), and can combine them with the
client's own Metric Reports where it receives them. The session UID is new for
each session, so it does not link a client's sessions to one another.

## Requirements

Any mechanism by which a relay discloses diagnostics to a client, including the
track of {{session-track}}, meets the following requirements:

* Scope: a relay discloses only measurements of the client's own session and
  requests.
* Discretion: a relay can omit any member, round values, decline to serve
  diagnostics, or stop at any time, without affecting the delivery of media.
* No added work: a relay MUST NOT subscribe upstream, fetch, or fill its cache in
  order to produce a diagnostic.
* Bounded cost: a relay limits the rate and the size of what it discloses.
* Absence is not zero: a value that a relay cannot measure or does not disclose is
  omitted, and the relay need not say why.
* Advice only: a client treats diagnostics as the view of one relay at one time. It
  continues to apply its own timeouts and retry limits, does not conclude from
  them that an upstream party is at fault, and does not conclude from their absence
  that delivery is healthy.

## What Remains Open

This document does not let a relay explain a policy decision beyond the Error Code,
and it defines no control message by which a client asks about one request. The
session-level track covers stalls without new messages. Whether an explicit
request is also needed, and whether REQUEST_ERROR should say where an error arose,
are open issues ({{open-issues}}).


# Joining the Reports of a Delivery {#joining}

A collector joins the metric sets that describe one session, and follows a track
from session to session along its path.

Session UID:
: Both endpoints of a session report the same `sessionUid` in their `session`
  sets ({{MOQ-ANALYTICS}}). For a session between two relays, the downstream relay
  is the client of the session and reports the value that the upstream relay
  assigned.

Implicit binding:
: Reports delivered by reverse path, or on the session-level track, arrive on the
  session that they describe, and the receiving relay joins them with its own sets
  for that session without an identifier.

Inference:
: Without either, a collector can only infer which sets belong together, as
  {{MOQ-ANALYTICS}} describes, and records that the join is inferred.

To follow the delivery of a track to one subscriber back to its publisher, a
collector:

1. finds the serving relay's `session` set with the `sessionUid` of the
   subscriber's `session` set;
2. takes the serving relay's `relay-track` set for the track. If its `source` is
   `publisher`, its `sourceId` names the `session` set of the publisher's session,
   whose `sessionUid` the publisher also reports, and the path ends;
3. otherwise, takes the `relay-link` set that `sourceId` names, and its `sessionId`.
   The `sessionUid` of that `session` set is also reported by the upstream relay,
   for the same session; and
4. continues at step 2 with the upstream relay.

Joining by time also requires that reporters' clocks are synchronized. A collector
allows for clock differences between reporters, and compares increases over
overlapping intervals ({{relations}}).

The join happens at a collector, under the authorization of the operator or the
requesting party. A client sees only its own measurements and its relay's view of
its session.


# Export to Monitoring Systems {#export}

A relay can export its metric sets to a monitoring system, such as one using
OpenMetrics {{OPENMETRICS}} or OpenTelemetry {{OTEL}}, instead of or in addition to
publishing them on an analytics track. It then uses the naming rule of
{{MOQ-ANALYTICS}}, so that, for example, `queuedBytes` of the `relay` set is
exported as `moq_relay_queued_bytes`, and `objectsDropped` of the `relay-track` set
as `moq_relay_track_objects_dropped_total`. The `name` and `region` of the `relay`
set are exported as attributes of the relay rather than as metrics.

The per-session sets of a relay with many sessions are not suitable as time series,
for the reasons that {{MOQ-ANALYTICS}} gives for high-cardinality identifiers. A
relay exports aggregates of them as metrics, and the sets of individual sessions as
records, for example as log records, where a collector needs them.

An implementation MAY use the session UID as the identifier of the session in its
qlog {{MOQ-QLOG}}, so that metric sets and event traces of one session can be
joined.


# Security Considerations {#security}

The session-level track is a channel of information from a relay to a client. The
relay's view discloses measurements of the client's own session, most of which a
client with its own QUIC implementation can make already. The state of the relay's
queues for the client's subscriptions is new to the client, and can hint at the
load of the relay or at the activity of other clients, particularly when a client
samples it repeatedly or combines it with timing. A relay can omit the queue
members, round values, lengthen the reporting interval, or decline to serve the
track.

A relay MUST NOT do work upstream to produce a diagnostic ({{diagnostics}}), which
prevents a client from using diagnostics to make a relay subscribe, fetch, or fill
its cache.

Metric Reports are claims of their reporter, even when they arrive over an
authenticated session ({{MOQ-ANALYTICS}}). Reports that a client sends on the
session-level track, and the relay's view that it passes on, are claims of that
client. Aggregated metric sets are claims of the aggregating relay.

A relay's own metric sets reveal its topology, through `relay-link` sets and the
`sourceId` of `relay-track` sets, and its load. Analytics tracks that carry them
are subject to the same authorization as other tracks. When they cross relays that
are not operated by the operator, they can be protected end to end with
{{SECURE-OBJECTS}}.

Anyone who knows the session UID of a session can send reports that claim it.
Endpoints and collectors keep it out of public data, such as status pages, and out
of logs that others can read.


# Privacy Considerations

A relay's per-session metric sets describe the viewing of individual clients. They
go only to the relay's operator (F3) and, under the conditions of
{{report-aggregation}}, to the requesting party (F4). The relay's view of a session
goes only to the client of that session.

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
: (empty)

Track Name:
: `analytics`

Description:
: Metric Reports about the session, from either endpoint

Change Controller:
: IETF

Specification:
: {{session-track}} of this document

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
  ? fetches: uint,
  ? bytesReceived: counter,
  ? bytesSent: counter,
  ? queuedBytes: uint,
  ? objectsDropped: counter,
  ? bytesDropped: counter,
  ? deliveryTimeoutResets: counter,
  ? cacheHits: counter,
  ? cacheMisses: counter,
  ? cacheBytes: uint,
  ? processingTime: histogram,
  ? heldTime: histogram,
  ? availabilityTime: histogram,
  ? cpuTime: seconds,
  ? cpuCapacity: number,
  ? residentMemory: uint,
  ? duress: number,
  * ext-key => any,
}

relay-track-set = {
  set-common<"relay-track">,
  track-ref,
  ? source: "publisher" / "relay",
  ? sourceId: tstr,
  ? subscribers: uint,
  ? relays: uint,
  ? objectsReceived: counter,
  ? bytesReceived: counter,
  ? objectsSent: counter,
  ? bytesSent: counter,
  ? subscriberBytesSent: counter,
  ? objectsDropped: counter,
  ? bytesDropped: counter,
  ? largestLocation: location,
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
  ? objectsObserved: counter,
  ? objectsForwarded: counter,
  ? bytesForwarded: counter,
  ? objectsDropped: counter,
  ? bytesDropped: counter,
  ? queuedObjects: uint,
  ? queuedBytes: uint,
  ? lastForwardAge: seconds,
)
~~~
{: title="Relay Metric Sets CDDL"}


# Open Issues {#open-issues}
{:removeinrfc="true"}

1. Should an Error Detail of REQUEST_ERROR say whether the relay that sent the
   error decided it or passed it on from upstream?
2. Is a control message by which a client asks for a diagnostic about one request
   needed, in addition to the session-level track?
3. Should {{MOQ-ANALYTICS}} state that `objectsReceived` excludes duplicates, so
   that it compares directly with `objectsForwarded`?
4. Should a client be able to ask for part of the relay's view, such as only its
   `subscription` sets, to bound the size of reports when it has many
   subscriptions?
5. Which members of the `relay` set should every relay report?
6. Should a relay report `relay-track` sets per namespace by default, to bound
   their number when it carries many tracks?
7. How should a relay count the members of {{subscription-members}} when it serves
   several subscriptions with one delivery?


# Acknowledgments
{:numbered="false"}

The use cases for client-visible relay diagnostics, and the per-request counters
from which the members in {{subscription-members}} are derived, were first
described by Altanai Bisht in {{RELAY-DIAG}}. Thanks also to the participants in
the MOQ working group who discussed {{ISSUE1692}}.
