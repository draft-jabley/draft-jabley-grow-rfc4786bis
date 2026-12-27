---
title: Operation of Anycast Services
abbrev: Anycast Operations
docname: draft-jabley-grow-rfc4786bis-latest
category: bcp
obsoletes: 4786, 6382
submissiontype: IETF
ipr: trust200902
area: "Operations and Management"
keyword:
  - anycast
  - BGP
  - catchment
  - QUIC
  - DDoS
stand_alone: yes
pi: [toc, sortrefs, symrefs]

author:
  -
    ins: J. Abley
    name: Joe Abley
    org: Cloudflare
    city: Amsterdam
    country: Netherlands
    email: jabley@cloudflare.com
  -
    ins: K. Lindqvist
    name: Kurtis Lindqvist
    org: ICANN
    email: kurtis.lindqvist@icann.org
  -
    ins: B. Herdes
    name: Bryton Herdes
    org: Cloudflare
    city: Champaign
    region: Illinois
    country: United States of America
    email: bryton@cloudflare.com

normative:
  RFC4271:
  RFC4291:

informative:
  RFC1546:
  RFC1997:
  RFC2439:
  RFC2992:
  RFC3704:
  RFC3765:
  RFC4786:
  RFC5001:
  RFC6382:
  RFC6437:
  RFC6811:
  RFC7094:
  RFC7196:
  RFC7454:
  RFC7690:
  RFC7873:
  RFC7908:
  RFC8092:
  RFC9000:
  RFC9018:
  RFC9199:
  RFC9234:
  RFC9312:
  RFC9319:
  I-D.ietf-quic-load-balancers:
  I-D.ietf-sidrops-aspa-profile:
  I-D.ietf-sidrops-aspa-verification:
  SRE-WORKBOOK:
    title: "The Site Reliability Workbook, Chapter 11: Managing Load"
    author:
      - org: Google
    date: 2018
    target: https://sre.google/workbook/managing-load/
  MAGLEV:
    title: "Maglev: A Fast and Reliable Software Network Load Balancer"
    author:
      - ins: D. Eisenbud
      - ins: C. Yi
      - ins: C. Contavalli
      - ins: C. Smith
      - ins: R. Kononov
      - ins: E. Mann-Hielscher
      - ins: A. Cilingiroglu
      - ins: B. Cheyney
      - ins: W. Shang
      - ins: J. Hosein
    date: 2016
    seriesinfo:
      "13th USENIX Symposium on Networked Systems Design and Implementation": "(NSDI 16)"
  SOFT-UNICAST:
    title: "Cloudflare servers don't own IPs anymore - so how do they connect to the Internet?"
    author:
      - ins: M. Majkowski
    date: 2022-11-25
    target: https://blog.cloudflare.com/cloudflare-servers-dont-own-ips-anymore/
  VERFPLOETER:
    title: "Broad and Load-Aware Anycast Mapping with Verfploeter"
    author:
      - ins: W. de Vries
      - ins: R. de O. Schmidt
      - ins: W. Hardaker
      - ins: J. Heidemann
      - ins: P.-T. de Boer
      - ins: A. Pras
    date: 2017
    seriesinfo:
      "Proceedings of the ACM Internet Measurement Conference": "(IMC 2017)"
  ANYCAST-AGILITY:
    title: "Anycast Agility: Network Playbooks to Fight DDoS"
    author:
      - ins: A. Rizvi
      - ins: L. Bertholdo
      - ins: J. Ceron
      - ins: J. Heidemann
    date: 2022
    seriesinfo:
      "31st USENIX Security Symposium": "(USENIX Security 22)"
    target: https://www.usenix.org/conference/usenixsecurity22/presentation/rizvi
  SPOOFERS:
    title: "Spoofer or Spoofers? Estimating a Lower Bound on the Number of DRDoS Sources Using Anycast Honeypots"
    author:
      - ins: B. Degen
      - ins: B. Palinckx
      - ins: M. Jonker
      - ins: R. van Rijswijk-Deij
      - ins: R. Sommese
    date: 2026-07
    seriesinfo:
      arXiv: "2607.14832"
    target: https://arxiv.org/abs/2607.14832
  RFD-BEACONS:
    title: "BGP Beacons, Network Tomography, and Bayesian Computation to Locate Route Flap Damping"
    author:
      - ins: C. Gray
      - ins: C. Mosig
      - ins: R. Bush
      - ins: C. Pelsser
      - ins: M. Roughan
      - ins: T. C. Schmidt
      - ins: M. Waehlisch
    date: 2020
    seriesinfo:
      "Proceedings of the ACM Internet Measurement Conference": "(IMC 2020)"
    target: https://inet.haw-hamburg.de/publications/gmbpr-bbntb-20.html
  RFD-WILD:
    title: "Route Flap Damping in the Wild"
    author:
      - ins: C. Mosig
    date: 2020-06
    target: https://labs.ripe.net/author/clemens_mosig/route-flap-damping-in-the-wild
  ANYOPT:
    title: "AnyOpt: Predicting and Optimizing IP Anycast Performance"
    author:
      - ins: X. Zhang
      - ins: T. Sen
      - ins: Z. Zhang
      - ins: T. April
      - ins: B. Chandrasekaran
      - ins: D. Choffnes
      - ins: B. Maggs
      - ins: H. Shen
      - ins: R. Sitaraman
      - ins: X. Yang
    date: 2021
    seriesinfo:
      "Proceedings of ACM SIGCOMM 2021": ""
      DOI: 10.1145/3452296.3472935
  ZHANG-THESIS:
    title: "Proactive and Passive Performance Optimization of IP Anycast"
    author:
      - ins: X. Zhang
    date: 2023
    seriesinfo:
      "PhD dissertation": "Duke University"
  PARETO:
    title: "The New (Pareto) Frontier of Cloud Routing: High Availability, Precise Control, or Configuration Stability - Choose Two"
    author:
      - ins: J. Zhu
      - ins: T. Koch
      - ins: I. Mammadov
      - ins: S. Yu
      - ins: K. Vermeulen
      - ins: M. Calder
      - ins: I. Cunha
      - ins: E. Katz-Bassett
    date: 2025-11
    seriesinfo:
      "Proceedings of the ACM on Networking": "vol. 3, CoNEXT4"
      DOI: 10.1145/3768975
  ASRANK:
    title: "AS Rank"
    author:
      - org: CAIDA
    target: https://asrank.caida.org/
  RIPE-ATLAS:
    title: "RIPE Atlas"
    author:
      - org: RIPE NCC
    target: https://atlas.ripe.net/

--- abstract

As the Internet has grown, many services with high availability
requirements have come to be distributed using anycast. RFC 4786
described the operation of such services at a time when anycast was
used mainly for the Domain Name System (DNS), and when stateful services
on anycast IP addresses were less commonly deployed.

Twenty years later anycast carries long-lived, stateful, encrypted
sessions, is used for the source addresses of outbound traffic as
well as for the destination addresses of services, and is deployed by
operators who engineer flow stability rather than hope for it. This
document updates the guidance accordingly. It retains the routing and
operational advice of RFC 4786 that remains sound, adds guidance on
anticipating, measuring and repairing flows disrupted by routing
change, and revisits the use of anycast in routing security and in the
mitigation of denial-of-service attacks.

This document obsoletes RFC 4786 and RFC 6382.

--- middle

# Introduction

This document is addressed to network operators who are considering
whether to deploy or operate a distributed service using anycast. It
describes the best current practice for doing so, but does not
recommend whether any particular service should or should not be
deployed using anycast.

To distribute a service using anycast, the service is first associated
with a stable set of IP addresses, and reachability to those addresses
is advertised in a routing system from multiple, independent service
nodes. Anycast as a technique is described in {{RFC1546}}; the
architectural considerations of anycast are discussed in {{RFC7094}}.
This document is concerned with operations.

The techniques and considerations described in this document apply to
services reachable over both IPv4 and IPv6, and to anycast both within
an Interior Gateway Protocol (IGP) and across the global Internet using
the Border Gateway Protocol (BGP) {{RFC4271}}.

## What Has Changed Since RFC 4786

{{RFC4786}} was published in 2006. Its guidance was written largely from
the experience of operating anycast DNS services, and it is still
broadly correct about the routing system. What has changed is the kind
of traffic anycast is asked to carry, the tools operators have to keep
that traffic working, and the threats it faces.

Anycast now carries long-lived, stateful sessions.
: In 2006 the canonical anycast transaction was a single UDP query and
  response. Today anycast service addresses front content delivery
  networks, reverse proxies, public DNS resolvers using encrypted
  transports, and API gateways. The typical flow is a TLS session or a
  QUIC connection lasting seconds to hours. {{RFC4786}} observed that
  the routing system's choice of node ought to be stable for longer than
  a transaction; for many services today that is no longer something
  that can be assumed.

QUIC blurs the line between datagrams and sessions.
: QUIC {{RFC9000}} carries connection state over UDP, identifies
  connections by connection IDs rather than by addresses and ports, and
  allows connections to migrate between addresses. This gives operators
  new ways to keep a connection attached to the node that holds its
  state, and new ways to move it off an anycast address altogether.

Flow stability is engineered, not hoped for.
: Large operators have shown that flows disrupted by routing change can
  be anticipated, measured and repaired. Google's "stabilised anycast"
  forwards packets that arrive at the wrong site to the site that holds
  their connection state {{SRE-WORKBOOK}} {{MAGLEV}}. Cloudflare's
  "soft-unicast" divides the port space of shared addresses between
  servers and steers returning packets accordingly {{SOFT-UNICAST}}.
  QUIC-LB {{I-D.ietf-quic-load-balancers}} encodes server identity in
  QUIC connection IDs so that any node can route a packet to its owner.
  These are existence proofs that what {{RFC4786}} could only warn
  about can now be addressed.

Anycast is used for source addresses.
: Operators of proxies, VPN-like services and content networks
  originate outbound connections from anycast addresses, to conserve
  IPv4 address space and to present a small, stable set of egress
  addresses. Replies to such traffic arrive at whichever node is
  closest to the remote peer, not necessarily the node that sent the
  request.

Routing security has a cryptographic basis.
: The RPKI and Route Origin Validation {{RFC6811}} are widely deployed.
  Advice given in {{RFC6382}} about using a distinct origin autonomous
  system for each anycast node predates that deployment and is no longer
  best practice ({{routing-security}}).

Denial-of-service attacks are larger, and anycast is a better sensor.
: Anycast remains a primary defence against volumetric attack. It is
  also a distributed vantage point: comparing what different nodes see
  makes it possible to characterise attack sources in ways that a single
  site cannot ({{dos}}).

Measurement has matured.
: Catchments can be mapped from the service side {{VERFPLOETER}} and
  predicted before deployment {{ANYOPT}}, and the deployment of route
  flap damping has been measured rather than guessed at {{RFD-BEACONS}}.

## Relationship to Other Documents

This document obsoletes {{RFC4786}}. Text from {{RFC4786}} that remains
accurate has been retained, revised where necessary; a mapping from the
sections of {{RFC4786}} to this document is given in {{changes}}.

This document also obsoletes {{RFC6382}}, whose recommendation of a
unique origin autonomous system number per anycast node is reversed in
{{origin-asn}}, for the reasons given in {{why-not-6382}}.

{{RFC7094}} remains the reference for the architectural properties of
anycast. {{RFC9199}} gives advice specific to large authoritative DNS
operators, much of which concerns anycast, and is complementary to this
document.

## Requirements Language

{::boilerplate bcp14-tagged}

# Terminology

The following terms are retained from {{RFC4786}}.

Service Address:
: An IP address associated with a particular service (e.g., the
  destination address used by DNS resolvers to reach a particular
  authoritative server, or the source address used by a proxy to reach
  an origin server).

Anycast:
: The practice of making a particular Service Address available in
  multiple, discrete, autonomous locations, such that datagrams sent to
  it are routed to one of several available locations.

Anycast Node:
: An internally-connected collection of hosts and routers that together
  provide service for an anycast Service Address. An Anycast Node might
  be as simple as a single host participating in a routing system with
  adjacent routers, or it might include many hosts behind one or more
  layer-4 load balancers; in either case, to the routing system across
  which the service is being anycast, each Anycast Node presents a
  unique path to the Service Address. The entire anycast system for the
  service consists of two or more separate Anycast Nodes.

Catchment:
: In physical geography, an area drained by a river, also known as a
  drainage basin. By analogy, as used in this document, the topological
  region of a network within which packets directed at an anycast
  Service Address are routed to one particular node.

Local-Scope Anycast, Local Node, Global-Scope Anycast, Global Node:
: As defined in {{RFC4786}}: a Local Node's routes are deliberately
  propagated only to part of the routing system; a Global Node's routes
  are potentially visible to the whole routing system.

The following terms are new in this document.

Flow:
: A sequence of packets that the endpoints treat as belonging together
  and that depend on state held at the Anycast Node, such as a TCP
  connection, a TLS session or a QUIC connection.

Flow Affinity:
: The property that all packets of a flow reach the Anycast Node (and,
  within it, the host) that holds the flow's state.

Flow Survivability:
: The property that a flow continues without interruption across a
  change in the routing system that affects it.

Catchment Shift:
: A change in the routing system that moves part of one node's
  catchment to another node.

Draining:
: The gradual removal of a node from service, by directing new flows to
  another node while existing flows complete, before the node's routes
  are withdrawn ({{draining}}).

Steering:
: Forwarding a packet from the node at which the routing system
  delivered it to the node that holds the state for its flow
  ({{steering}}).

Ingress Anycast, Egress Anycast:
: The use of an anycast Service Address as the destination of traffic
  arriving at a service, and as the source address of traffic sent by
  a service, respectively.

> Help wanted: contributors are invited to argue for or against each
> term above, and to propose others that carry operational meaning.

# Anycast Service Distribution

## General Description

Anycast is the name given to the practice of making a Service Address
available to a routing system at Anycast Nodes in two or more discrete
locations. The service provided by each node is generally consistent
regardless of the particular node chosen by the routing system to handle
a particular request, although some services benefit from deliberate
differences between nodes in order to provide locality-specific
behaviour.

The routing system decides which node is used for each packet, based on
the topology and policy of the routing system and the point in the
network at which the packet originates. The node selected can be
influenced by the traffic engineering capabilities of the routing
protocols involved; the degree of influence available to the operator
depends on the scale of the routing system. Even distribution of load
between nodes is difficult to achieve with routing alone; coarse
distribution of load, and distribution for reliability, are usually
achievable.

The scale of the routing system through which a service is anycast can
vary from an IGP connecting a handful of components, or the
equal-cost paths within a single data centre, to BGP connecting the
global Internet.

## Uses of Anycast

{{RFC4786}} listed the goals of anycast deployment from the perspective
of a DNS operator. Those goals remain valid: coarse load distribution,
containment of denial-of-service traffic and flash crowds, improved
response time, assistance in locating the sources of spoofed traffic,
and reduction of a list of servers to a small set of addresses. The
range of services using anycast has since widened considerably and
includes:

* authoritative and recursive DNS, including DNS over TLS, HTTPS and
  QUIC;
* content delivery networks and reverse proxies, where an anycast
  address is the "front door" for HTTP traffic;
* absorption and scrubbing of denial-of-service traffic;
* egress for proxies, privacy relays and VPN-like services
  ({{egress}});
* time services, such as NTP; and
* anycast within data centres, where many layer-4 load balancers
  announce the same address to the fabric and equal-cost multipath
  routing distributes flows between them.

> Help wanted: short descriptions of current uses, with references,
> particularly from operators of services other than the DNS.

# The Flow Survivability Problem {#flow-survivability}

When a service is anycast, the routing system makes the node selection
decision on behalf of the client, and it can revise that decision at any
time. {{RFC4786}} treated this as a property of the protocol being
distributed: the routing system's choice of node ought to be stable for
substantially longer than the expected transaction time. That framing
remains true, but it is no longer sufficient, because the transactions
are now long and the remedies are now known.

The effect of a catchment shift on a flow depends on the protocol:

* A single-datagram exchange, such as a DNS query over UDP, is
  unaffected except for any packet in flight.
* A TCP connection is typically reset: the new node receives a segment
  for a connection it does not know and responds with a RST.
* A TLS session over TCP fails in the same way, and the client must
  establish a new connection and, at best, resume the session.
* A QUIC connection either receives a stateless reset from the new node,
  if that node can generate one ({{interchangeable}}), or times out
  silently.

Catchment shifts have many causes, including BGP path changes anywhere
between client and service, withdrawal of a node for maintenance or
because it has failed health checks, re-hashing of equal-cost paths when
a link or next hop changes, and changes of policy in networks the
operator does not control.

For egress anycast the problem is structural rather than occasional. The
outbound packet leaves from one node; the reply is routed to whichever
node is nearest the remote peer, which may be a different node even when
nothing in the routing system has changed ({{egress}}).

Operators can reason about their exposure by comparing the distribution
of flow lifetimes for their service with the observed stability of their
catchments ({{catchment-stability}}). Exposure should be measured, not
assumed.

The sections that follow describe three complementary approaches:
anticipating disruption so that fewer flows are affected
({{anticipate}}), measuring disruption so that operators know when it
happens ({{measure}}), and repairing flows that arrive at the wrong node
({{repair}}).

# Anticipating Disruption {#anticipate}

## Routing Stability {#routing-stability}

The most effective way to protect flows is to avoid catchment shifts in
the first place. Announcements of Service Address routes should be
stable, and changes to them (prepending, communities, withdrawal)
should be infrequent and deliberate ({{route-flap-damping}}).

Some routing systems support equal-cost paths to the same destination.
Where multiple equal-cost paths lead to different Anycast Nodes, there
is a risk that packets of a single flow will be delivered to more than
one node. ECMP selection SHOULD be per flow rather than per packet, using
a hash over fields that are constant for the life of the flow
{{RFC2992}}. For IPv6, the flow label {{RFC6437}} can be included in the
hash, but this presents a risk to flow affinity if the label changes
during the life of a flow, for example because a middlebox rewrites it
or because the sending host selects a new label after a retransmission
timeout. Hash functions that minimise re-mapping of existing flows when
the set of next hops changes (consistent or resilient hashing) reduce
the disruption caused by the addition or removal of a path.

Per-packet load balancing (PPLB) across links to different neighbouring
autonomous systems that have selected different nodes for a Service
Address will distribute packets of a single flow across multiple nodes,
making the service unavailable to clients behind the router performing
PPLB. As {{RFC4786}} observed, networks that do this are pathological;
the observation still holds.

## Planned Changes Without Breakage {#draining}

Nodes are withdrawn routinely for maintenance. A withdrawal moves the
node's entire catchment at once, and every flow in that
catchment is disrupted unless it can be repaired.

Operators SHOULD drain a node before withdrawing it. Draining a node does
not remove its BGP advertisements, but instead tunnels or offloads
anycast service requests for new connections to another Anycast Node.
This allows existing connections to be served and finished without
breakage, and new ones to start on a new node. The duration of draining
should be informed by the distribution of flow lifetimes for the
service.

The node chosen to receive new connections should be the one to which
the routing system is predicted to deliver the same traffic once the
routes are withdrawn {{ANYOPT}}, so that the withdrawal does not disrupt
those connections in turn. A node's catchment may be divided between
several other nodes when it is withdrawn, so the prediction may differ
from one source to another.

After the node is drained, its BGP routes may be withdrawn, but the
internal forwarding plane MAY be kept intact for anycast. For example,
the NO_EXPORT community {{RFC1997}} may be used for this purpose, to
forward traffic internally even if there are neighbours whose routing is
stuck.

## Making Nodes Interchangeable {#interchangeable}

A node that can continue a flow it did not start needs no repair. The
less state is held exclusively at one node, the less a catchment shift
matters.

{{RFC4786}} discussed synchronisation of service data between nodes.
That advice is retained: where consistent responses depend on a data
set, the data must be synchronised, and synchronisation across public
networks should be authenticated and encrypted. Synchronisation will
generally involve transactions between non-anycast addresses.

The same principle now applies to keys and session secrets:

* keys used to generate and validate QUIC Retry tokens and stateless
  reset tokens {{RFC9000}}, so that any node can validate a token issued
  by another and can reset a connection it does not hold;
* TLS session ticket keys, so that a client whose flow has been moved can
  resume its session rather than perform a full handshake; and
* DNS cookie secrets {{RFC7873}}, for which {{RFC9018}} specifies an
  interoperable format designed with anycast in mind.

Sharing secrets between nodes reduces node autonomy ({{node-autonomy}})
and enlarges the impact of a compromise; the trade-off should be made
deliberately.

## Leaving Anycast After Setup {#leave-anycast}

{{RFC4786}} suggested that new protocols might split large transactions
into an initialisation phase handled by anycast servers and a sustained
phase handled by non-anycast servers. Several protocols now make this
possible:

* A QUIC server can supply a preferred address during the handshake
  ({{Section 9.6 of RFC9000}}); a client that migrates to it moves the
  connection to a unicast address.
* HTTP alternative services allow a server to direct subsequent requests
  to another endpoint.
* A DNS-based service can answer from an anycast address and direct
  clients to unicast addresses for the bulk of their traffic.

Moving flows off anycast gives up some of anycast's benefits, notably
resilience to denial-of-service attack and economy of address space, for
the flows concerned.

> Help wanted: experience with preferred_address in deployment, and
> discussion of server-initiated migration beyond the handshake.

# Measuring Disruption {#measure}

{{RFC4786}} recommended monitoring service availability from probes
distributed across the routing system, recording the identity of the
node answering each request, and monitoring the routing system itself.
That advice is retained. Reachability alone, however, does not reveal
whether flows are being disrupted.

## Catchment Stability {#catchment-stability}

Operators SHOULD measure how often sources move between catchments, not
only whether the service is reachable. Useful techniques include:

* active probing from distributed vantage points such as {{RIPE-ATLAS}},
  recording the node that answers each probe over time;
* mapping catchments from the service side, by sending probes from the
  anycast address to many destinations and observing which node
  receives each reply {{VERFPLOETER}}; and
* observing BGP from public route collectors and from the operator's own
  sessions.

Sources whose node changes frequently lie near the boundary between
catchments; the
proportion of traffic from such sources is a direct measure of exposure
to flow disruption.

## Flow-Level Signals at the Node {#flow-signals}

Each node can observe the arrival of flows it does not own. Useful
signals include:

* packets for unknown TCP connections, and the RSTs sent in response;
* QUIC packets with unknown connection IDs, and the stateless resets
  sent in response;
* where steering is deployed ({{steering}}), the rate at which packets
  are forwarded to another node; and
* for egress anycast, the rate at which replies arrive at a node other
  than the one that sent the request.

These are the direct evidence of catchment shifts affecting live traffic.

## Correlation

Flow-level signals become far more useful when correlated with routing
events, node withdrawals and draining. Correlation allows operators to
distinguish disruption caused by routing from faults in the application,
and to quantify the cost of each kind of routing event.

Tracking connection lifetimes, together with data such as the rate of
TCP resets and QUIC stateless resets {{RFC9000}}, is useful for
correlating the impact of events such as node drains. Connections that
end earlier than is usual for the service, or a rise in resets above the
normal level at the drained node or at the nodes that receive its
traffic, suggest that a drain has disrupted flows rather than allowed
them to complete. The same connection lifetime data can be used to
choose the duration of draining ({{draining}}).

> Help wanted: operator experience of correlating flow-level signals
> with routing events, and any published data on flows disrupted per
> event.

## Node Identification {#node-identification}

Troubleshooting is greatly facilitated if mechanisms to determine the
identity of the node serving a request are designed into the protocol.
Examples include the NSID option in the DNS {{RFC5001}}, response
headers that identify the serving node in HTTP, and the hostname in an
SMTP greeting. Provision of such in-band mechanisms for node
identification is strongly recommended for services distributed using
anycast. Node identification also allows clients and probes to observe
catchment shifts directly.

# Repairing Disrupted Flows {#repair}

When a packet arrives at a node that does not hold its flow's state,
the flow can still be saved if the receiving node can work out which
node does hold the state and forward the packet there. The approaches
below differ in how that information is obtained.

## Inter-Node Steering {#steering}

A node that receives a packet for a flow it does not own forwards the
packet to the node that does. The owner is identified using connection
tracking, consistent hashing over the flow's addresses and ports, or
both, and the packet is typically encapsulated for transport between
nodes. This is the approach described as "stabilised anycast" in
{{SRE-WORKBOOK}}.

Steering requires:

* a path between nodes that does not itself depend on the anycast
  routes, with sufficient capacity for the steered traffic;
* a shared or deterministic view of which node owns each flow;
* MTU headroom for encapsulation, or a means to avoid fragmentation;
  and
* a defined behaviour when the owning node is no longer available.

Steering deliberately couples nodes that {{RFC4786}} recommended keeping
autonomous ({{node-autonomy}}).

## Ownership in the Transport Tuple {#port-ownership}

Where many servers or nodes share one address, the layer-4 port space
of that address can be divided between them, so that the destination
port of a returning packet identifies the owner. A packet arriving at
the wrong node can then be steered by inspection of its header, without
per-flow state. This is the approach described as "soft-unicast" in
{{SOFT-UNICAST}}, where it is used principally for egress
({{egress}}).

Considerations include the per-server port budget and the risk of port
exhaustion; interaction with carrier-grade NAT and stateful firewalls
on the path; and the handling of ICMP errors, which carry the original
header inside their payload and need the same steering.

## Ownership in the Protocol {#quic-lb}

QUIC connection IDs are chosen by the server. {{I-D.ietf-quic-load-balancers}}
specifies how a server ID can be encoded in each connection ID it issues,
optionally encrypted, so that any load balancer or node with the
configuration can route a packet to the server that owns the
connection, even after the client's address has changed.

Server IDs SHOULD be encrypted. Exposing server mappings in connection
IDs allows observers to link connections and to target individual
servers ({{Section 2.6 of RFC9312}}).

## Choosing a Combination

> Help wanted: a table relating protocols (UDP request/response, TCP,
> TLS, QUIC) and deployment scale to the anticipate, measure and repair
> techniques that suit them. For small operators the honest answer may
> be that anticipation and measurement are sufficient and that the
> coupling required for repair is not worthwhile.

# Anycast as a Source Address {#egress}

Operators increasingly originate outbound traffic from anycast
addresses, to conserve IPv4 address space, to present a small and stable
set of egress addresses for allow-listing, and to manage the reputation
and apparent location of their egress traffic.

The central problem is return-path affinity. Replies are routed to the
node nearest the remote peer, which in general is not the node that
sent the request. Egress anycast therefore depends on repair: either
inter-node steering ({{steering}}) or division of the port space
between nodes ({{port-ownership}}).

Egress anycast also has effects outside the operator's network:

* geolocation databases may associate the address with a location that
  does not match the node actually in use;
* rate limiters and abuse-detection systems at the remote end see many
  users behind one address, and one user's abuse can affect the
  reputation of all; and
* strict reverse-path forwarding checks and stateful devices near the
  remote peer may drop traffic whose path is asymmetric.

> Help wanted: guidance from operators of egress anycast deployments,
> particularly on ICMP handling and on the treatment of port
> exhaustion.

# Design and Routing Considerations {#design}

## Node Placement and Customer Cones {#placement}

Decisions as to where Anycast Nodes should be placed depend on the goals
of the service, the likely traffic, the potential for flash crowds or
denial-of-service traffic, the stability of the local routing system,
and the failure modes with respect to node failure or local routing
system failure.

Catchments are shaped by commercial relationships before geography.
Most networks prefer routes learned from customers over routes learned
from peers, and both over routes learned from providers. A node
announced to a transit provider therefore attracts that provider's
entire customer cone, wherever those customers are located; a node
announced only to peers attracts only those peers' cones. Node
placement is as much a choice of which providers to buy from, and so
which customer cones to sit in, as a choice of locations. Tools such
as {{ASRANK}} help in understanding provider cones. Announcing to the
same tier of provider at every node makes AS_PATH length the dominant
factor in node selection {{ZHANG-THESIS}}, and catchments can be
predicted before deployment {{ANYOPT}}. {{PARETO}} discusses the
trade-offs between control, availability and stability that any
approach entails.

Operators SHOULD plan capacity on the assumption that a node's catchment
may land on its neighbours when it is withdrawn.

## Routing Systems

### Anycast within an IGP

Anycast within an IGP is commonly used to place services close to
users, to provide automatic fail-over, and to keep traffic off
wide-area links. The routing system is typically under the control of
the operator of the service, so the relationship between flow lifetimes
and routing stability is likely to be well understood. An IGP will
generally accept host routes, so no covering prefix is needed. By
reducing the scope of the IGP to the hosts providing service and their
gateway routers, the technique can be used to build server clusters;
the same principle underlies anycast to fleets of layer-4 load
balancers in data centres.

### Anycast within the Global Internet

Service Addresses anycast across the global Internet differ in two
principal respects: the routing system is, in general, controlled by
other people, and BGP and commonly-accepted practices in its deployment
impose additional constraints, described in the following sections.

## Signalling Service Availability

Since a node must be ready to accept requests before they arrive, a
coupling between the routing information and the availability of the
service at that node is desirable. Where a route corresponds to a single
service, availability of the service can trigger advertisement of the
route and non-availability can trigger its withdrawal; this is commonly
achieved by running a routing protocol implementation on the server
itself, driven by health checks. Where a route covers several services,
see {{multi-service}}.

Rapid oscillation between advertisement and withdrawal causes
operational problems. Nodes SHOULD be configured so that rapid
oscillations are avoided, for example by imposing a minimum delay after
withdrawal before re-advertisement ({{route-flap-damping}}). Planned
withdrawal SHOULD be preceded by draining ({{draining}}).

## Covering Prefix

In the global Internet it is not possible, in general, to propagate a
host route with confidence that it will be accepted throughout the
network. It is necessary instead to propagate a covering route that is
short enough to pass commonly-deployed import policies. For IPv4 this is
in practice a /24; for IPv6, a /48.

Where multiple Service Addresses are covered by the same route, the
coupling between the route and the availability of individual services
is lost ({{multi-service}}).

## Route Flap Damping {#route-flap-damping}

Route flap damping {{RFC2439}} suppresses routes that change frequently.
{{RFC4786}} was concerned that instability at one Anycast Node could
cause routes from other, stable nodes to be suppressed.

Damping state is kept per route per neighbour, not per prefix; it is
paths, not prefixes, that are damped. Instability at one node is seen by
a damping router only where that node's route is, or briefly becomes,
the best path offered by the router's neighbour, typically during path
exploration after a withdrawal. This is no worse than the path
exploration that follows a withdrawal from any heavily multihomed
network, which is what an anycast service looks like to the routing
system. No anycast-specific damping practice is therefore required:
operators should treat the service prefix as a multihomed prefix and
follow ordinary damping guidance {{RFC7196}} {{RFC7454}}.

Damping is, however, more widely deployed than was once believed.
Measurement has found it in use at 8% or more of autonomous systems
studied, including Tier 1 networks, with around 60% of those using
obsolete vendor default parameters {{RFD-BEACONS}} {{RFD-WILD}}. Under
such parameters a small number of withdraw-and-restore cycles can
suppress a node's route for up to an hour. Operators SHOULD assume that
damping with poor parameters exists somewhere on the paths to their
nodes, and SHOULD:

* limit the rate at which the announcements of each node change;
* prefer a single change of preference to repeated withdrawals,
  particularly during denial-of-service response ({{dos}}); and
* measure where damping applies to their own prefixes.

## Reverse Path Forwarding Checks

A collection of Anycast Nodes is largely indistinguishable from a
multihomed site to the routing system. Strict-mode reverse path
forwarding checks can drop legitimate traffic from multihomed sites
{{RFC3704}}, and the same risk applies to Anycast Nodes, even if
individual nodes are not multihomed. Each Anycast Node should be treated
as a multihomed network, and the recommendations of {{RFC3704}} heeded.
Egress anycast ({{egress}}) makes this consideration apply to the remote
peers of a service as well as to its own neighbours.

## Propagation Scope

Local Nodes provide service to a limited region and are deliberately
not visible to the whole Internet, for example to serve a region with
rich internal connectivity but unreliable or expensive external
connectivity. Local Nodes advertise anycast routes in such a way that
their propagation is restricted, using separate eBGP sessions where the
remote neighbour applies a downstream-only (peering) distribution
policy, or using communities such as NOPEER {{RFC3765}}, or the Only to
Customer attribute {{RFC9234}}.

Propagation MAY require the presence of explicit attributes rather than
rely on implicit default policy. In the absence of explicit attributes,
eBGP sessions could be separated in two to communicate anycast and
unicast propagation distinctly. A separate peering and origin AS MAY be
used for unicast versus anycast prefix advertisements. The usage of a
separate AS for unicast and anycast allows for unique upstream provider
intent for BGP Roles {{RFC9234}} and Autonomous System Provider
Authorization (ASPA) {{I-D.ietf-sidrops-aspa-verification}}.

A route leak, in which a route propagates beyond its intended scope
{{RFC7908}}, can overwhelm a Local Node and degrade service
network-wide.

## Other People's Networks

When anycast services are deployed across networks operated by others,
their reachability depends on routing policies and topology changes
that are unpredictable and sometimes difficult to identify. Routing
policies used by Anycast Nodes should be conservative, nodes should be
provisioned to support loads far above the average, and the service
should be monitored from many points ({{measure}}).

## Aggregation Risks

The propagation of a separate route for each anycast service does not
scale well, and the need for covering prefixes consumes address space.
Anycast remains a technique for a limited number of services on the
global Internet, and for networks where aggregation is not a concern.

## Addressing and Address Permanence

Service Addresses must be unique within the routing system that connects
all Anycast Nodes to all possible clients, and must be chosen so that
corresponding routes will propagate within that routing system. For
IPv6, anycast addresses are not distinguished from unicast addresses
{{RFC4291}}, and the same considerations apply.

A Service Address that is widely configured, for example in DNS root
hints, in the firmware of embedded devices as an NTP server, or in
software that will never be upgraded, should be treated as permanent.
Traffic to such addresses continues for decades after any attempt to
renumber, so the covering route can never usefully be withdrawn, and
renumbering adds a second address to be defended rather than replacing
the first.

> Help wanted: data on residual traffic to renumbered root server
> addresses would make this section concrete.

## Node Autonomy {#node-autonomy}

For a deployment whose goals include reliability through redundancy, it
is important to minimise the opportunity for a single defect to
compromise many nodes, or for failure of one node to cascade to others.
Co-dependencies are avoided by making each node as autonomous as
possible, by deploying both Global and Local Nodes, and by diversity of
implementation. These measures pull against operational simplicity, and
against the coupling between nodes that steering ({{steering}}) and
shared secrets ({{interchangeable}}) require. The balance should be
chosen deliberately.

## Multi-Service Nodes {#multi-service}

Where several services share a set of nodes and covering prefixes are
required, the operator must choose between one covering prefix per
service (tight coupling of route to service, at a cost in address
space); one prefix for all services, withdrawn if any service fails
(pessimistic withdrawal); or one prefix for all services with interior
connectivity between nodes, so that requests for an unavailable service
are forwarded to a node where it is available (at a cost in node
autonomy). The last of these is a special case of steering
({{steering}}).

# Routing Security and Origin ASNs {#routing-security}

## ROAs for Anycast Prefixes

Operators SHOULD publish Route Origin Authorizations for every prefix
used to announce anycast Service Addresses. The maxLength of each ROA
SHOULD match the prefix length actually announced {{RFC9319}}, so that
more-specific announcements by others are invalid.

## ASPA Objects for Anycast ASes {#aspa}

ASes running anycast services SHOULD sign an ASPA object
{{I-D.ietf-sidrops-aspa-profile}} wherein the provider list only contains
the absolute set of networks that should communicate anycast prefixes
upstream or laterally. A network that is only a lateral peer of the AS
should not be listed, since listing it would authorise it to propagate
the AS's routes further, and a route leak by that peer might then go
undetected.

The list must also be complete, since routes received through a provider
that is missing from it may be treated as invalid. It should cover the
providers used at every Anycast Node, together with any standby
providers, such as denial-of-service mitigation services, which
{{I-D.ietf-sidrops-aspa-verification}} recommends adding in advance.

An ASPA object applies to an AS as a whole and not to individual
prefixes. An operator whose anycast prefixes have different providers
from its unicast prefixes can only express that difference by using a
separate AS for each ({{propagation-scope}}).

## Choice of Origin ASN {#origin-asn}

Anycast Nodes for a service SHOULD originate the service's routes from a
single origin ASN. An operator with good reason to use more than one,
for example because nodes are operated by different organisations,
SHOULD keep the number small and document the reason.

Node identity in the control plane, where required, SHOULD be conveyed
using BGP communities, such as large communities {{RFC8092}}, rather
than by a distinct origin ASN. Optionally, the AGGREGATOR attribute
{{RFC4271}} MAY be used to identify the individual Anycast Node
originating a prefix. Node identity in the data plane is provided by
node identification mechanisms ({{node-identification}}).

This restores the recommendation of {{RFC4786}}, which advised that
Anycast Nodes use the same origin AS for their advertisements.

## Why RFC 6382 Is No Longer Best Current Practice {#why-not-6382}

{{RFC6382}} recommended that each node of a globally anycast service use
a unique origin ASN, and that monitoring systems treat inconsistent
origins for such prefixes as normal. In an Internet with widely
deployed Route Origin Validation that advice provides little benefit at
some cost:

* Route Origin Validation checks the origin, not the location. Every
  per-node ASN is a valid origin everywhere, so a hijacker can forge any
  one of them. {{RFC6382}} itself acknowledged that origin-based
  detection catches only accidental re-origination.
* Treating many origins for a prefix as normal suppresses exactly the
  alarm that a forged-origin hijack would raise.
* Each origin requires its own ROA for every prefix, multiplying the
  objects that must be kept correct, often across organisational
  boundaries.
* The scarcity of 16-bit ASNs that motivated special allocation policy
  no longer applies.
* The troubleshooting and attribution goals of {{RFC6382}} are better met
  by communities, catchment measurement ({{catchment-stability}}) and
  in-band node identification ({{node-identification}}).

## What RFC 6382 Got Right

Per-node origins limit the impact of an error in a single ROA to a
single node, and AS path verification {{I-D.ietf-sidrops-aspa-verification}}
may be more precise when each node's providers are declared separately.

> Help wanted: guidance on obtaining these benefits with a single origin
> ASN, or a frank statement of the trade-off.

## Hijack Detection

A hijack of an anycast prefix looks much like an additional node.
Catchment measurement ({{catchment-stability}}) and node identification
({{node-identification}}) reveal catchments served by nodes the operator
does not recognise, and so double as hijack detection.

# Operations

## Capacity Planning

When a node is withdrawn or fails, its catchment moves to neighbouring
nodes. Operators should know where each node's catchment will land and
ensure the receiving nodes can absorb it, including during
denial-of-service attack.

## ICMP

ICMP errors, including Packet Too Big messages that path MTU discovery
depends on, are addressed to the Service Address and may be delivered
to a node other than the one that sent the packet that provoked them.
{{RFC7690}} describes the problem and mitigations in the context of
equal-cost multipath. Steering ({{steering}}, {{port-ownership}})
should be applied to ICMP errors using the header they quote.

> Help wanted: operational experience of ICMP handling in anycast and
> egress anycast deployments.

# Anycast and Denial of Service {#dos}

{{RFC4786}} described two ways in which anycast mitigates
denial-of-service attack: a node can sink attack traffic from within its
catchment, protecting other nodes, and the task of separating attack
from legitimate traffic is distributed across all nodes. Both remain
true. Anycast also offers an operator something more: a distributed
vantage point.

## A Distributed Vantage Point

Each node sees only its own catchment's share of an attack. Comparing
what nodes see reveals properties of the attack that no single site can
observe.

## Characterising Sources

A real host lies in exactly one catchment at a time. A source address
that appears at many nodes simultaneously is therefore spoofed, or
shared by many hosts. Conversely, traffic claiming one source but seen at
several nodes with consistent per-node characteristics, such as
remaining hop counts, suggests several real senders. Using anycast
amplification honeypots in this way, {{SPOOFERS}} estimated that at least
21% of reflection attacks studied originated from more than one network
location.

## Locating Spoofed Senders

The node at which spoofed traffic arrives indicates the catchment in
which the real sender lies. Deliberately shifting catchments, by
prepending or withdrawing at selected nodes, and observing where the
traffic moves, narrows that location further.

## Sizing an Attack

Aggregating per-node measurements gives a better estimate of the volume
of an attack than any one site can, including sites whose links are
saturated and so under-report.

## Response Playbooks

During an attack an operator can absorb traffic across all nodes,
concentrate it on sacrificial nodes so that others remain available, or
move it to nodes with spare capacity. These responses rely on routing
controls that should be prepared and tested in advance; the routing
policies of a deployment can rule some of them out {{ANYCAST-AGILITY}}.

## Interaction with Flow Survivability

Every routing change made to respond to an attack also moves legitimate
flows, and counts against the route flap damping budget
({{route-flap-damping}}); a node damped mid-attack is unavailable when it
is needed most. The anticipation, measurement and repair techniques of
{{anticipate}}, {{measure}} and {{repair}} are what make aggressive
response affordable.

## Sharing Observations

Aggregating per-node telemetry requires capacity and attention to the
privacy of the data concerned. Sharing summarised observations with
upstream networks and with researchers improves the defence of others.

> Help wanted: operator experience of using anycast telemetry to
> characterise attacks, and guidance on what can safely be shared.

# Security Considerations

The use of anycast in the mitigation of denial-of-service attack is
discussed in {{dos}}, and routing security in {{routing-security}}.

## Service Compromise

Distributing a service across many nodes increases the burden of
monitoring and administration, which may reduce the effectiveness of
host and router security. The benefit of being able to take compromised
nodes off-line without loss of service can be realised only if there are
working procedures to do so quickly and reliably.

## Service Hijacking

An unauthorised party might advertise routes for anycast Service
Addresses and capture legitimate traffic. A rogue node may be difficult
to detect, since legitimate nodes are themselves observable in the
routing system. Protocols with robust authentication and integrity
protection should be used for anycast services that require them.

## New Considerations

* The paths used to steer packets between nodes are themselves an attack
  surface and should be authenticated and protected.
* Server identifiers carried in plaintext in connection IDs or implied
  by port ranges reveal internal topology.
* Secrets shared between nodes to make them interchangeable increase the
  impact of the compromise of any one node.
* Egress anycast allows the abuse of one user to affect the reputation of
  all users sharing an address, and complicates attribution by remote
  parties.
* Anycast services that answer unauthenticated UDP, such as the DNS and
  NTP, can be used as reflectors in amplification attacks.

# IANA Considerations

This document has no IANA actions.

--- back

# Deployed Examples {#examples}

This appendix describes deployments that demonstrate the techniques of
this document. They are cited as existence proofs; the guidance in the
body of the document does not depend on any one of them.

Stabilised anycast (Google):
: Packet-level load balancers at each site forward packets for flows
  owned by another site to that site, using consistent hashing and
  connection tracking, so that TCP connections survive route changes
  {{SRE-WORKBOOK}} {{MAGLEV}}. Illustrates {{steering}}.

Soft-unicast (Cloudflare):
: Egress addresses are shared between servers and data centres, each
  server owning a slice of the port space; returning packets are steered
  by destination port {{SOFT-UNICAST}}. Illustrates {{port-ownership}}
  and {{egress}}.

QUIC-LB:
: Server identifiers encoded, optionally encrypted, in QUIC connection
  IDs allow any load balancer to route packets to the owning server
  {{I-D.ietf-quic-load-balancers}}. Illustrates {{quic-lb}}.

Interoperable DNS cookies:
: A common cookie format and shared secrets allow any node of an anycast
  DNS service to validate cookies issued by another {{RFC9018}}.
  Illustrates {{interchangeable}}.

> Help wanted: the operators concerned are invited to review, correct or
> write these entries, and other operators to add their own.

# Changes from RFC 4786 {#changes}

| RFC 4786 section | Disposition | This document |
|---|---|---|
| 1 Introduction | Revised | {{introduction}} |
| 2 Terminology | Extended | {{terminology}} |
| 3.1 General Description | Revised | {{general-description}} |
| 3.2 Goals | Replaced by a survey of uses | {{uses-of-anycast}} |
| 4.1 Protocol Suitability | Replaced | {{flow-survivability}} to {{repair}} |
| 4.2 Node Placement | Revised | {{placement}} |
| 4.3 Routing Systems | Retained | {{routing-systems}} |
| 4.4.1 Signalling Service Availability | Revised | {{signalling-service-availability}}, {{draining}} |
| 4.4.2 Covering Prefix | Retained | {{covering-prefix}} |
| 4.4.3 Equal-Cost Paths | Moved | {{routing-stability}} |
| 4.4.4 Route Dampening | Rewritten | {{route-flap-damping}} |
| 4.4.5 Reverse Path Forwarding Checks | Retained | {{reverse-path-forwarding-checks}} |
| 4.4.6 Propagation Scope | Retained | {{propagation-scope}} |
| 4.4.7 Other Peoples' Networks | Retained | {{other-peoples-networks}} |
| 4.4.8 Aggregation Risks | Shortened | {{aggregation-risks}} |
| 4.5 Addressing Considerations | Extended | {{addressing-and-address-permanence}} |
| 4.6 Data Synchronisation | Generalised | {{interchangeable}} |
| 4.7 Node Autonomy | Retained | {{node-autonomy}} |
| 4.8 Multi-Service Nodes | Shortened | {{multi-service}} |
| 4.9 Node Identification by Clients | Moved | {{node-identification}} |
| 5.1 Monitoring | Expanded | {{measure}} |
| 6.1 Denial-of-Service Attack Mitigation | Replaced | {{dos}} |
| 6.2, 6.3 Compromise, Hijacking | Retained | {{security-considerations}} |
{: title="Disposition of RFC 4786 sections"}

New in this document: the flow survivability problem
({{flow-survivability}}), anticipation, measurement and repair of
disrupted flows ({{anticipate}}, {{measure}}, {{repair}}), egress anycast
({{egress}}), routing security and the reversal of {{RFC6382}}
({{routing-security}}), and anycast as a vantage point on
denial-of-service attack ({{dos}}).

# Open Issues {#open-issues}

This appendix is to be removed before publication.

1. Venue: GROW is the target. QUIC working group review of
   {{quic-lb}} and {{leave-anycast}} is likely to be needed in any case.
2. Normative tone: how far should this document use BCP 14 keywords, as
   opposed to the advisory tone of {{RFC4786}}?
3. Scope of egress anycast: in this document, or in a companion?
4. Scope of data-centre anycast: in this document, or left to the
   load-balancing literature?
5. Relationship to the CATS working group's computing-aware traffic
   steering.
6. Whether to merge {{RFC7094}} into this document.
7. Origin ASNs: is the recommendation strictly one origin ASN per
   service, or one per hosting organisation where several organisations
   operate nodes? Should the authors of {{RFC6382}} be consulted before
   this draft goes further?
8. Cross-node damping: has anyone measured instability at one node
   causing another node's route to be damped? If not,
   {{route-flap-damping}} will say the threat is theoretical.
9. Measurement data on catchment stability and flows disrupted per
   routing event, to ground {{flow-survivability}} and {{measure}}.
10. Server migration in QUIC beyond the handshake.

# Acknowledgements
{:numbered="false"}

This document is a revision of {{RFC4786}}, whose acknowledgements
are incorporated by reference.

This document was prepared with the help of an AI tool. Claude Code
(Claude Opus 5.5, Anthropic) was used to explore ideas, to research prior work, to check
statements about other documents and IANA registries, and to check the
document for internal consistency. The text was written and edited by
the authors and by the tool, and it is difficult to assess precisely
how much each contributed. The authors reviewed the final text and are
responsible for its content.
