---
title: "Use Cases and Applicability for Discovery of Agents With Names"
abbrev: "DAWN Use Cases"
category: info
docname: draft-kay-dawn-use-cases-03
submissiontype: IETF
number:
date:
consensus: false
v: 3
area: "Internet"
workgroup: "Discovery of Agents With Names"
keyword:
  - discovery
  - agents
  - workloads
  - named entities
  - DAWN
venue:
  group: "Discovery of Agents With Names"
  type: "Working Group"
  mail: "dawn@ietf.org"
author:
  -
    name: Daniel King
    org: Lancaster University
    email: "d.king@lancaster.ac.uk"
  -
    name: Kehan Yao
    org: China Mobile
    email: "yaokehan@chinamobile.com"
  -
    name: Ken Adler
    org: Indeed
    email: "kadler@indeed.com"
  -
    name: Rajiv Ramdhany
    org: BBC
    email: "rajiv.ramdhany@bbc.co.uk"
  -
    name: Loránd Jakab
    org: Cisco Systems
    email: "lojakab@cisco.com"
  -
    name: Linda Dunbar
    org: Futurewei
    email: "ldunbar@futurewei.com"
normative:
  I-D.farrel-dawn-terminology:
informative:
  I-D.akhavain-moussa-dawn-problem-statement:
  I-D.king-dawn-requirements:
  I-D.mozley-aidiscovery:
  I-D.agentic-ai-usecases-requirements:
  I-D.scrm-aiproto-usecases:
  I-D.dunbar-dawn-infra-assisted-discovery:

--- abstract

This document describes use cases and applicability for Discovery of Agents
With Names (DAWN). It illustrates how clients discover AI resources and obtain
the minimum information needed for subsequent interaction within a local
network, within an organisation, or between cooperating organisations with
trust relationships.

This document does not define a discovery protocol, a registration procedure, a
selection algorithm, or an agent-to-agent communication protocol.

--- middle

# Introduction

Artificial Intelligence (AI) systems may depend on resources whose capabilities,
locations, or communication methods are not configured in advance. Discovery
allows a client to locate a resource and obtain the minimum information needed
to attempt a subsequent interaction.

Discovery of Agents With Names (DAWN) initially focuses on AI agents and their
capabilities, including discovery of other resources used in AI systems. This
document uses "entity" for a discoverable component in that context. Such
entities may include agents, tools, services, tasks, data sources, models,
inference services, workloads, brokers, and application endpoints. Skills may be
discoverable attributes of those entities. Reuse in other discovery contexts is
desirable, but does not extend the initial scope to general resource discovery.

The DAWN problem statement {{I-D.akhavain-moussa-dawn-problem-statement}}
provides background for this work. These use cases are intended as a common
foundation for the DAWN requirements {{I-D.king-dawn-requirements}} and for
the Discovery Architecture, which will define the minimum discovery
information. The mapping between requirements and use cases is maintained in
the requirements document, not here.

This document first presents five scenarios in {{scenarios}}. It then draws out
the discovery characteristics and common pattern they share, and defines the
following categories of entity discovery:

1. Capability-Oriented Discovery, where an entity needs to discover another
   entity that can provide a function or capability.
2. Resource-Oriented Discovery, where discovery identifies resources
   used in AI systems.
3. Administrative Scope Extensions, where discovery crosses organisational,
   delegation, or tenancy boundaries within the applicable trust relationships.
4. Operational Discovery, where discovery supports operation, audit,
   troubleshooting, compliance, or automation.

The first two categories are base cases. The others describe common extensions
or deployments of those base cases.

Other Internet-Drafts describe agentic AI discovery use cases and communication
protocol requirements, including {{I-D.mozley-aidiscovery}},
{{I-D.agentic-ai-usecases-requirements}}, and
{{I-D.scrm-aiproto-usecases}}.

# Limitations of this Document

This document describes discovery within a local network, within an
organisation, or between cooperating organisations with trust relationships
over the public Internet. It does not describe the full lifecycle of an entity
or establish those trust relationships.

The following are in scope:

* discovery of a specific named AI resource;
* discovery of candidate AI resources by capability or other discovery
  properties within the applicable deployment;
* discovery of tasks as resources in an AI system;
* discovery initiated by an agent, workload, service, application, or human
  operator;
* discovery of supporting resources used by AI agents and applications;
* exchange of the minimum discovery information, directly or by indirection,
  before selection, invocation, or communication can take place.

The following are out of scope:

* registration of entities for discovery;
* authentication or attestation of registrations;
* design, definition, or governance of naming systems;
* identity management of AI agents, tools, and skills;
* trust management and trust evaluation beyond protecting content exchanged
  between discovery participants;
* selection among candidate entities returned by discovery;
* exchange of capability information beyond the minimum discovery information
  defined by the Architecture work;
* capability negotiation after discovery;
* all application communication beyond the discovery process;
* task orchestration;
* standalone certificate or key lookup services; and
* AI resource indexing across the wider Internet, general search, ranking,
  or marketplace discovery.

Clients may query an organisation's catalogue or a cooperating discovery
service within these boundaries. They may follow references to obtain minimum
discovery information. Fetching a richer capability description is a subsequent
application exchange, even when discovery supplies its reference.

# Terminology

Terminology for DAWN is defined in {{I-D.farrel-dawn-terminology}}.

Attention is drawn to the following specific terms defined in
{{I-D.farrel-dawn-terminology}} that are key to this document:

* discovering entity
* discovered entity
* discoverable object
* discovery information
* minimum discoverable information

The client initiating discovery is the discovering entity. In this document,
"minimum discovery information" refers to the minimum discoverable information
whose content is to be defined by the Architecture requirements.

The scenarios in {{scenarios}} also use the following implementation term:

Agent harness
: Software that supports an AI agent's execution, such as interaction with
  models, invocation of tools, management of context and state, and application
  of execution controls. It may support discovery on behalf of the agent. This
  document does not specify its internal operation. Open-source examples of an
  agent harness include OpenClaw and Hermes.

# Applicability {#applicability}

The categories in {{categories-of-discovery}} apply in three settings:

| Deployment | Illustrative discovery need | Applicability condition |
| --- | --- | --- |
| Local network | An assistant finds a nearby inference service advertised on its local network. | Discovery visibility is local; using the service remains subject to application permissions. |
| Within an organisation | An enterprise assistant finds an internal data source or tool. | Publication and access follow the organisation's existing administrative and trust arrangements. |
| Between cooperating organisations | An assistant finds a partner's calendar-coordination agent. | The organisations have a trust relationship; discovery finds resources within that relationship. |

Organisations publish independently and may use delegation or federation under
existing trust arrangements. Knowing an organisation's name does not establish
trust. Conversely, a partner's agents and endpoints may be unknown even when
the organisational relationship is established.

DNS and mDNS are possible discovery mechanisms; others may also be suitable.
Protocol work should reuse existing IETF mechanisms where possible.

# Example Scenarios {#scenarios}

The five scenarios in this section ground the rest of the document. The first
follows a personal assistant coordinating an appointment across an
organisational boundary. The second follows a media orchestration agent
provisioning edge compute within a broadcaster and its cooperating providers.
The third follows the same personal assistant discovering the agents of an
unfamiliar building from the local network it has joined. The fourth
illustrates infrastructure-assisted discovery in a managed enterprise
network. The fifth shows a personal assistant discovering a local-service
business's authoritative booking agent through delegation from the business's
own domain to a multi-tenant hosted platform, and rediscovering it after a
platform migration. The discovery characteristics, pattern, and categories in
the following sections draw on them.

## Cross-Organisation Appointment Coordination {#appointment-coordination}

Alice asks her AI assistant, Hermes, to review her schedule and arrange lunch
with Bob at another organisation, including a restaurant table for two near
the office. Later, she asks to move both the appointment and the reservation
to a different day.

The example combines capability and resource discovery across an organisational
boundary, then shows how Hermes can reuse what it has learned.

### Actors and Assumptions

Hermes Agent provides the agent harness for Alice's assistant. The running
assistant, called Hermes here, is the discovering entity. Alice talks to it
through a conversational interface. Her calendar service is already configured;
Hermes can read it but cannot change it.

Alice's and Bob's organisations are assumed to cooperate under an established
trust relationship. Their calendar agents have not previously interacted.
Hermes knows Bob's organisation but not its calendar-agent endpoints. Bob's
agent can coordinate appointments and create events, subject to permission.

The restaurant-booking service is assumed to be available through a cooperating
provider with an established trust relationship. OpenTable is used as an
illustrative provider; the example assumes a suitable agent-accessible interface
and does not claim that a particular integration or trust arrangement exists.

Alice is assumed to supply enough context to distinguish the intended Bob.

### Initial Discovery at a Known Organisation

Alice asks Hermes to find a time for lunch with Bob on Thursday and book a
table for two near the office. Hermes reads her calendar, then needs to find a
calendar-coordination agent at Bob's organisation. It knows the organisation
and required capability, and may have constraints on the communication
protocol.

Hermes locates the organisation's discovery entry point and queries its
catalogue for calendar-coordination agents. The result identifies candidates
and their contact information. DNS could provide the entry point; the example
does not depend on a particular bootstrap or catalogue protocol.

A candidate may serve the whole organisation or particular users. Hermes needs
to determine whether it can handle the request concerning Bob. The application
then selects a candidate, obtains any necessary authorisation, and exchanges
proposed times. Bob's agent creates the event in his calendar. Hermes still has
no permission to write to Alice's calendar; invitation handling is an
application matter.

### Supporting Resource Discovery and Restaurant Reservation

Hermes obtains free/busy information through the calendar services. Alice's
calendar was already known, so reading it required no discovery. It discovers
any additional data source it needs before querying that source.

With a suitable time identified, Hermes proceeds as follows:

1. Discover the restaurant-booking service through the cooperating provider's
   discovery entry point. The result identifies the booking capability and how
   to contact it.
2. Query the service for restaurants near the office with a table for two at
   the proposed time. Availability, price, and booking conditions come from the
   service's application interface.
3. Present a suitable option to Alice and ask her to confirm the restaurant,
   time, and any booking conditions.
4. On confirmation, request the reservation through the service and retain its
   booking reference. Report whether the reservation succeeded.

The discovery target is the booking service. Restaurant search, table
availability, and reservation are subsequent application activities. The table
is reserved through the service, not through DAWN.

The following exchanges show the restaurant-booking part of the example.
The discovery steps also apply to finding Bob's calendar agent, using his
organisation's discovery entry point instead of the booking provider's.

~~~
 Alice            Hermes              Provider's              Booking
                                       discovery              service
   |                 |                     |                     |
   |--Lunch request-->                     |                     |
   |                 |                     |                     |
  Discovery
   |                 |-Booking capability-->                     |
   |                 <-Name, URI, protocol-|                     |
   |                 |                     |                     |
  Application exchange
   |                 |----------Time, area, party size----------->
   |                 <--------Options, price, conditions---------|
   <-Booking option--|                     |                     |
   |-----Confirm----->                     |                     |
   |                 |----------Reserve selected table----------->
   |                 <---------Result, booking reference---------|
   <-Booking result--|                     |                     |
   |                 |                     |                     |
~~~

### Reconnection and Rediscovery

Alice asks Hermes to move the lunch to Friday. Hermes has cached discovery
information for both the calendar agent and the booking service, including
their names, endpoints, protocols, and available freshness information. If
these remain usable, it can reconnect without repeating the catalogue queries.

An expired record or changed endpoint may require a refresh. If the agent
cannot be found or no longer offers calendar coordination, Hermes can return
to the organisation's discovery entry point. A temporary connection failure
alone does not establish that the agent has been withdrawn.

The application may also need to retrieve a changed capability card and
reassess the agent. Finding a replacement does not establish that it holds
the original booking or has permission to change it.

Hermes checks Friday's calendar availability and asks the booking service
whether the reservation can be moved. It presents the revised arrangements
and any changed conditions to Alice for confirmation, then requests both
changes through the respective services. If only one succeeds, Hermes reports
the outstanding change to Alice. Discovery does not make the two updates a
single transaction.

The services below are contacted separately. If cached information is still
usable, the discovery exchanges are skipped. Availability checks and booking
changes use application interfaces.

~~~
 Alice            Hermes               Discovery           Calendar /
                                     entry points             booking
                                                             services
   |                 |                     |                     |
   |-Move to Friday-->                     |                     |
   |                 |                     |                     |
  Reuse cached discovery information if still valid.
  If refresh or rediscovery is needed:
   |                 |-Name or capability-->                     |
   |                 <---Contact details---|                     |
   |                 |                     |                     |
  Application exchanges with each service
   |                 |--Friday availability / booking reference-->
   |                 <------Options and changed conditions-------|
   <--Revised plan---|                     |                     |
   |-----Confirm----->                     |                     |
   |                 |-----Change appointment / reservation------>
   |                 <-----Separate results for each change------|
   <-----Outcome-----|                     |                     |
   |                 |                     |                     |
~~~

### Discovery Information Needed in This Scenario

The first requests identify an organisation and a capability: calendar
coordination or restaurant booking. Reconnection starts with a known agent or
service. In either case, useful results include:

* the entity's name, type, and a service or capability identifier;
* reachability information and supported communication methods; and
* references used to obtain that minimum information through indirection.

The Architecture defines the minimum field set. A reference may lead to
further discovery information or to richer application information. Fetching
a capability card beyond that minimum, detailed policy, live calendar data,
or table availability is outside discovery. Booking references are application
state, separate from cached discovery information.

### Security, Privacy, and Operational Considerations

All cross-organisation discovery information is integrity-protected under the
assumed trust arrangements, including information obtained through references.
Hermes checks its origin and freshness. An authentic publication does not prove
that an agent may act for Bob. A version comparison can reveal change, but
does not establish authenticity.

The discovery query may reveal Alice's interest in Bob's organisation and its
scheduling service. Calendar contents and personal details can be restricted
to the subsequent authorised exchange. Discovery records may also need access
controls.

For troubleshooting, operators may need to know which source Hermes used,
whether it used cached information, and why it repeated discovery. Logs can
record
these decisions, subject to privacy and retention controls.

## Provisioning Edge Compute for Personalised Live Media {#personalised-live-media}

A broadcaster offers a personalised live programme [object-based media
delivery]. Viewers may choose different audio, graphics, or accessibility
features. Some devices cannot combine these media objects themselves, so
nearby edge compute renders part or all of the programme for them.

Before the broadcast, an operator asks a media orchestration agent to arrange
enough compute for the expected audience, balancing delay, cost, and energy
use. The agent needs to find the services and information sources that can
help it do this.

### Actors and Assumptions

The media orchestration agent coordinates the request. A compute allocation
agent arranges resources at suitable sites, using an optimisation tool to
compare options. Data services provide audience forecasts and information
about compute and network conditions.

These entities operate within the broadcaster's organisation or cooperating
providers with established trust relationships. The discovery entry points are
known, but individual service endpoints may not be.

[Agentic Resource Discovery (ARD)](https://agenticresourcediscovery.org/)
is a possible interface to a provider's catalogue in this scenario. It
provides a common way to describe and search agents, tools, and services.
A provider could expose its compute allocation and telemetry services through
ARD, allowing the media agent to find candidates without preconfiguring every
service endpoint or loading every service description into its context. Here,
queries would be limited to the organisation or cooperating providers. ARD is
an illustrative option; protocol choice remains open. Resource allocation and
invocation continue through the service's own interfaces.

### Discovery and Provisioning

1. The media agent queries the relevant discovery entry points for a compute
   allocation capability and any required data services. Results identify the
   entities and how to contact them.
2. The allocation agent discovers suitable site controllers and
   media-processing services, including GPU rendering where needed. It obtains
   their names, service identifiers, endpoints, and supported communication
   methods.
3. Through the services' application interfaces, the agents obtain audience
   forecasts, current capacity, and cost, energy, and delay estimates. The
   optimisation tool uses these inputs and the operator's priorities to
   propose a placement.
4. Subject to the operator's policy and authorisation, the allocation agent
   requests provisioning through the site controllers. It reports the result,
   or explains why the available resources cannot meet the request.

The diagram summarises discovery and the later application exchanges. The
agents contact each service separately.

~~~
 Media / allocation       Discovery             Data services /
 agents                  entry points          site controllers
   |                          |                       |
   |--Required capability---->|                       |
   |<--Name, URI, protocol----|                       |
   |                          |                       |
   |--Forecast / resource information request-------->|
   |<--Demand, capacity, cost, energy, delay----------|
   |                                                  |
   |  Compare options using the optimisation tool     |
   |                                                  |
   |--Provision selected resources------------------->|
   |<--Result / resource references-------------------|
~~~

Discovery provides the information needed to contact an entity. Comparing
sites, reserving compute, steering traffic, and delivering media are
application activities outside DAWN.

### Changes During the Broadcast

Audience demand or site availability may change. The agents can reuse valid
discovery information and query current conditions through the data services.
Changed or expired discovery records may require a refresh or a new query.
Moving workloads or adding capacity remains an application decision.

### Security and Privacy

Discovery information is integrity-protected, including across provider
boundaries, and its origin and freshness are checked. Finding a controller
does not grant permission to provision resources. Viewer details and detailed
capacity data are restricted to authorised application exchanges.

## Visitor Assistance in an Unfamiliar Building {#visitor-assistance}

Alice visits Bob's office for a meeting. The building is shared by several
organisations and run by a facilities operator. On arrival, she joins the
building's guest Wi-Fi network and asks Hermes to check her in and show her the
way to the meeting room.

The example shows discovery that starts from the network a client has joined,
rather than from a name. The same applies to visitors at a conference venue,
hotel, hospital, airport, or stadium.

### Actors and Assumptions

Hermes, Alice's assistant from {{appointment-coordination}}, runs on her phone
and is the discovering entity. The facilities operator runs a reception agent,
which checks visitors in and notifies their hosts, and a wayfinding agent,
which gives directions inside the building. Both are advertised on the guest
network.

Hermes knows neither the operator's name nor any catalogue it publishes, and
has no prior relationship with it. The operator's agents are not published at
the discovery entry point of Bob's organisation. The network Alice has joined
is the only starting point Hermes has.

Joining the network is outside discovery. Using the discovered agents remains
subject to application permissions.

### Discovery from the Joined Network

With Alice's phone attached to the guest network, Hermes proceeds as follows:

1. Request the agents advertised on the network it has joined. The request
   names no organisation, entity, or capability: the network bounds it, as the
   organisation's discovery entry point bounds the requests in
   {{appointment-coordination}}. DNS-based Service Discovery over multicast DNS
   could provide this; the example does not depend on a particular discovery
   protocol.
2. Receive, for each advertised agent, its name, its communication protocol,
   and how to contact it, possibly with a reference to a richer description.
   The names, such as "Reception" and "Wayfinding", are meant to be read by
   people. An agent may support more than one protocol, for example A2A and
   MCP, in which case Hermes uses one that it supports.
3. Present the names to Alice, who picks the agents to use. Alternatively,
   Hermes can retrieve the referenced descriptions and decide which agents fit
   her request. Either way, the choice is made after discovery.
4. Check Alice in through the reception agent, which notifies Bob, then ask
   the wayfinding agent for directions to the meeting room.

The discovery target is the set of agents the building advertises. Choosing
among them, checking in, and finding the way are subsequent application
activities. To notify Bob, the reception agent may itself discover an agent at
the discovery entry point of his organisation, as in
{{appointment-coordination}}.

~~~
 Alice            Hermes              Building's          Reception /
                                     guest network         wayfinding
                                                              agents
   |                 |                     |                     |
   |---Check me in--->                     |                     |
   |                 |                     |                     |
  Discovery within the joined network
   |                 |--Advertised agents-->                     |
   |                 <-Name, URI, protocol-|                     |
   |                 |                     |                     |
   <---Agent names---|                     |                     |
   |---Pick agents--->                     |                     |
   |                 |                     |                     |
  Application exchanges with each agent
   |                 |--------------Check in Alice--------------->
   |                 <---------Checked in, host notified---------|
   |                 |-----------Route to meeting room----------->
   |                 <----------------Directions-----------------|
   <---Directions----|                     |                     |
   |                 |                     |                     |
~~~

### Changes During the Visit

While Alice is in the building, Hermes can reuse the discovery information it
has obtained. Agents may appear or be withdrawn during her visit; an agent that
serves a single event, for example, is withdrawn when the event ends. A changed
or withdrawn agent may require a refresh or a new request.

The information applies only to the network on which it was obtained. When
Alice leaves the building, Hermes stops relying on it; at another building it
discovers again. If Alice returns the next day, Hermes cannot assume that the
same agents are still advertised.

In a large building or campus, the guest network may span several network
segments. Alice expects the same agents to be discoverable wherever she is
attached, so the operator may make the same discovery information available
across those segments. How it does so is a deployment matter.

The operator also decides which agents are visible on which network. Agents
for staff, such as building-control agents, are not advertised on the guest
network.

### Discovery Information Needed in This Scenario

The request identifies no organisation, entity, or capability; the joined
network bounds it. As in {{appointment-coordination}}, useful results include
the entity's name, reachability information and supported communication
methods, and references used to obtain further information. The starting point
differs, but discovery on a local network adds no fields to the minimum
discovery information.

Names are most useful when they are meaningful to people, because Alice may
choose among the agents directly. Evaluating what an agent can do, beyond the
minimum discovery information, is outside discovery.

### Security and Privacy

Like a well-run enterprise network, the building's network can offer some
protection against rogue advertisements. The operator can isolate guest devices
from one another, or accept advertisements on the guest network only from its
own infrastructure, so that another visitor cannot advertise an agent named
"Reception". These measures complement integrity protection and an origin check
of the discovery information, as in the other scenarios, but do not replace
them: not every network is run this way, and locality alone does not establish
trust.

An authentic advertisement does not entitle an agent to Alice's personal
details. Checking in shares her name and Bob's with the operator, in an
application exchange that Alice authorises.

A request bounded by the joined network names no organisation or capability,
so it reveals little about Alice's intent, although other devices on the
network may observe it. Advertisements on the guest network are visible to
every visitor, so the operator publishes there only what all visitors may see,
without exposing its internal structure or its tenants.

## Infrastructure-Assisted Discovery in a Managed Enterprise Network {#infrastructure-assisted-managed-enterprise}

An enterprise operates multiple campuses and edge-compute sites. Field engineers
use an AI Operations Assistant to diagnose equipment and network problems.
Troubleshooting Agents may be deployed at site, regional-edge, or shared-cloud
locations.

The Operations Assistant may need to obtain the information required to connect
to an identified Troubleshooting Agent or troubleshooting service. In a managed
deployment, some information useful to discovery may already be available from
enterprise infrastructure. For example, hosting infrastructure may know the
resource's current endpoint and communication protocol, while network
infrastructure may know the requester's current site, tenant, VPN, edge region,
or other deployment context.

This infrastructure-provided information may contribute to the minimum
discovery information used by the discovery mechanism. How the information is
obtained,
maintained, or supplied is deployment-specific and outside the scope of this
scenario.

### Actors and Assumptions {#infra-assisted-actors}

The Operations Assistant is the discovering entity used by the field engineer.
A Troubleshooting Agent or troubleshooting service is the discoverable entity.

The enterprise hosting environment maintains current discovery-relevant
information about the resource, such as its identifier, externally reachable
endpoint, and supported communication protocol.

The enterprise network also has information about the Operations Assistant's
current administrative or network context, such as site, tenant, VPN, network
slice, or edge region. The Operations Assistant does not need to understand or
explicitly signal these infrastructure-specific details. Where useful, an
abstract representation of this context may form part of the minimum
discovery information.

These forms of infrastructure assistance correspond to the Resource State Hook
and Attachment Context Hook described in
{{I-D.dunbar-dawn-infra-assisted-discovery}}. Resource registration,
deployment-state maintenance, network-context derivation, and enterprise-policy
configuration are outside the scope of this scenario.

### Discovery and Use of the Troubleshooting Agent {#infra-assisted-discovery-use}

An engineer at Site A asks the Operations Assistant to diagnose a problem.

An application or enterprise function identifies the Troubleshooting Agent or
service to be contacted. DAWN discovery is then used to obtain the minimum
information needed to connect to that resource.

For example, the discovery input may identify:

~~~
   Troubleshooting-Agent.Site-A
~~~

At the same time, infrastructure may have requester context such as:

~~~
   Site A
   Engineering VPN
   Operations tenant
~~~

and current resource state such as:

~~~
   Endpoint: https://troubleshoot-a.example
   Protocol: A2A
~~~

Requester context may help determine the appropriate discovery domain, resolver
view, local discovery scope, or bootstrap entry point. Current resource state may
help ensure that the returned endpoint and protocol information are current.

Conceptually:

~~~
              Resource State Hook
                      |
                      v
Requester -----> DAWN Discovery -----> Discovery Information
                      ^
                      |
              Attachment Context Hook
~~~

The requester context is used to assist bootstrap discovery; it is not used by
DAWN to compare or select among Troubleshooting Agents. Resource identification,
capability evaluation, selection, authorisation, diagnosis, telemetry access, and
remediation occur outside the DAWN discovery process.

The same model applies to remote troubleshooting. An engineer attached at Site A
may be troubleshooting equipment at Site B. An application or enterprise
function identifies the relevant Site-B resource, while DAWN obtains the
information needed to connect to it. The requester's Site-A context may still
help determine the appropriate discovery domain or resolver view.

### Changes in Attachment or Deployment {#infra-assisted-changes}

Requester context and resource state may change independently.

If the engineer moves from Site A to Site B, a subsequent discovery may use a
different discovery domain, resolver view, local discovery scope, or bootstrap
entry point.

Similarly, a Troubleshooting Agent may move to another hosting environment or
receive a new externally reachable endpoint while retaining the same logical
identity.

Infrastructure-assisted discovery allows subsequent discovery to use current
requester context and resource state without requiring the Operations Assistant
to understand how the underlying deployment changed.

How mobility, reassociation, endpoint changes, or policy mappings are detected
and maintained is outside DAWN.

### Security and Privacy {#infra-assisted-security-privacy}

Infrastructure-provided information used for discovery needs appropriate
integrity, origin, and freshness protection.

Requester context may be derived from enterprise-sensitive information such as
tenant identifiers, VPNs, network slices, edge locations, or internal topology.
An abstract requester context can allow these details to remain hidden from the
discovering entity and avoid encoding them directly in the discovery request.

Infrastructure assistance does not authorise use of the discovered AI resource
or access to enterprise systems. Authentication, authorisation, trust evaluation,
and subsequent interaction occur after discovery.

## Delegated Booking Agent Discovery for a Local-Service Business {#delegated-service-booking}

Alice wants to book a private session at Cedarwood Studio, an independent
local-service business whose domain name (`cedarwood.example`) she already
knows. Cedarwood Studio does not operate its own booking infrastructure;
instead, it delegates its booking agent to a multi-tenant hosted platform
(`bookings.platform.example`). Months later, Cedarwood Studio migrates its
booking service to a different hosted platform
(`reserve.otherplatform.example`) while keeping its own domain name.

The example illustrates discovery that starts from a business's own domain
name and crosses an administrative delegation boundary to a multi-tenant
hosted platform, then handles platform migration without changing the
business's public identity.

### Actors and Assumptions

Hermes, Alice's assistant from {{appointment-coordination}}, is the
discovering entity. Alice provides Cedarwood Studio's domain name
(`cedarwood.example`) and asks Hermes to book a session. Hermes does not
search a marketplace or rank competing businesses; discovery is scoped to
the named business. Alice is an existing customer of Cedarwood Studio,
which gave her its domain name and intends its customers' assistants to
use it for booking. The example relies on that relationship and on the
studio's arrangement with its platform.

Cedarwood Studio controls `cedarwood.example` and has an established
administrative relationship with a multi-tenant booking platform
(`bookings.platform.example`) that operates booking agents on behalf of
many local businesses. Cedarwood Studio publishes discovery delegation
information under `cedarwood.example` pointing to its tenant-scoped
booking agent at the hosted platform.

Hermes has no prior relationship with the hosted platform and does not
know in advance which platform currently represents Cedarwood Studio.

### Initial Discovery via Domain Delegation

With `cedarwood.example` and the service-booking capability as inputs,
Hermes proceeds as follows:

1. Query the discovery entry point for `cedarwood.example` for a
   service-booking agent. DNS or a well-known entry point under
   `cedarwood.example` could provide the bootstrap; the example does not
   depend on a particular discovery protocol.
2. Receive a delegation reference from `cedarwood.example` identifying
   `bookings.platform.example` as the currently authorised host for
   Cedarwood Studio's booking agent, along with the tenant-scoped
   reference needed to resolve it.
3. Follow the reference to `bookings.platform.example` and obtain the
   minimum discovery information for Cedarwood Studio's booking agent, for
   example its entity identifier, reachability information, supported
   communication protocols, and optional reference to a richer capability
   description.
4. Proceed to subsequent application exchanges with Cedarwood Studio's
   booking agent (such as checking live availability, placing a hold, or
   confirming a booking), which are outside discovery.

~~~
 Alice            Hermes         cedarwood.example    bookings.platform
                                                          .example
   |                 |                    |                    |
   |--Book session-->|                    |                    |
   |                 |                    |                    |
  Discovery starting from the business domain
   |                 |--Booking agent?--->|                    |
   |                 |<-Delegation ref----|                    |
   |                 |                    |                    |
   |                 |----------Resolve tenant ref------------->
   |                 |<--Entity ID, URI, protocol, desc ref----|
   |                 |                    |                    |
  Application exchange (outside discovery)
   |                 |-------Check slots / book session-------->
   |                 |<-----------Booking outcome--------------|
   |<----Outcome-----|                    |                    |
   |                 |                    |                    |
~~~

### Platform Migration and Reconnection

Hermes may cache the minimum discovery information for Cedarwood Studio's
booking agent for subsequent interactions, such as rescheduling or booking
a follow-up session.

Later, Cedarwood Studio ends its relationship with
`bookings.platform.example` and migrates to
`reserve.otherplatform.example` (or begins self-hosting its booking
agent). Cedarwood Studio updates the delegation published under
`cedarwood.example` to point to the new host.

When Alice asks Hermes to book another session, Hermes checks the
freshness of its cached discovery information. If the cached record has
expired, or if contacting the previously cached endpoint fails or
indicates that it no longer serves `cedarwood.example`, Hermes repeats
discovery starting from `cedarwood.example` and obtains the new
authoritative endpoint at `reserve.otherplatform.example`. Once cached
records expire, clients that repeat discovery reach the new host. Finding
the new agent does not establish that it holds bookings made through the
former platform. Alice does not need to learn a new business name or
platform address.

### Discovery Information Needed in This Scenario

The initial request identifies the business's domain (`cedarwood.example`)
and a service-booking capability. As in {{appointment-coordination}},
useful results include:

* the entity's name, type, and service or capability identifier;
* reachability information and supported communication methods;
* indirection references used to follow delegation from the business's
  domain to the hosted platform; and
* publishing or responsible-party metadata sufficient to associate the
  hosted endpoint with `cedarwood.example`.

Following a delegation reference adds no application fields to the
minimum discovery information. Live slot availability, pricing, holds,
deposits, cancellation terms, and booking references are application
state exchanged after discovery.

### Security and Privacy

Delegation from `cedarwood.example` to `bookings.platform.example` must
be integrity-protected, and its origin verified, so that an unauthorised
third-party aggregator cannot claim to be Cedarwood Studio's authoritative
booking agent. When Cedarwood Studio migrates to
`reserve.otherplatform.example`, freshness and origin checks limit how
long the former platform can continue to be accepted as authorised for
`cedarwood.example` to the remaining lifetime of cached records.

An authentic delegation shows which endpoint Cedarwood Studio has
designated for booking discovery, but does not by itself authorise
payment or disclose Alice's personal details; those remain subject to
subsequent application-layer authorisation.

Because `bookings.platform.example` is a multi-tenant host, resolving the
delegated reference for `cedarwood.example` should return only the
discovery information scoped to Cedarwood Studio and should not allow a
client to enumerate other businesses hosted on the same platform. As in
{{appointment-coordination}}, the discovery query itself may reveal
Alice's interest in `cedarwood.example` to observers along the lookup
path.

# Discovery Characteristics

The scenarios in {{scenarios}} share a common question: what must a client
discover before it can attempt interaction with an entity? The following
characteristics are drawn from them.

* Discovery may be initiated by autonomous software or by a human operator.
  Alice's assistant discovers on her behalf in {{appointment-coordination}};
  an operator's request leads agents to discover further services in
  {{personalised-live-media}}.
* The discovered target may be a specific named entity or a set of entities
  determined by properties or classification. The assistant first looks for a
  calendar-coordination capability at a known organisation, and later
  reconnects to the specific agent it found. In
  {{infrastructure-assisted-managed-enterprise}}, the target is an already
  identified Troubleshooting Agent.
* The starting point of discovery varies: an organisation's name in
  {{appointment-coordination}}, known discovery entry points in
  {{personalised-live-media}}, only the network the client has joined in
  {{visitor-assistance}}, and a business's domain name delegating to a
  multi-tenant hosted platform in {{delegated-service-booking}}. The minimum
  discovery information returned is the same in each case. In
  {{infrastructure-assisted-managed-enterprise}}, enterprise infrastructure
  helps determine the starting point from the requester's attachment context.
* Capability is often an important discovery input, but it is not the only one.
  Organisation, jurisdiction, locality, protocol, policy, and responsible party
  also appear in several use cases.
* The minimum discovery information may change over time. Freshness and caching
  therefore matter even when detailed runtime properties are obtained later
  through application interaction. The scenarios reuse cached discovery
  information and refresh it when it has expired or changed (including when a
  business changes hosted platforms in {{delegated-service-booking}}), while
  calendar contents, table availability, slot availability, and site capacity
  are obtained from the services themselves.
* Discovery may need to account for entities that are dynamic, mobile, or
  available only in a particular context. Agents are advertised and
  withdrawn during a visit in {{visitor-assistance}}; the engineer and the
  Troubleshooting Agent may each move in
  {{infrastructure-assisted-managed-enterprise}}.
* Trust in discovery information is different from trust in the discovered
  entity. A discovery mechanism can help protect discovery metadata, but it
  does not decide whether the discovered entity should be used. An authentic
  record for a calendar agent does not show that the agent may act for Bob,
  and finding a site controller does not grant permission to provision
  resources.
* Brokers and aggregators may serve an organisation or cooperating group.
  Discovery supports independent publication rather than requiring a single
  central registry or an index of resources across the wider Internet.

# Discovery Pattern

The scenarios in {{scenarios}} follow a common pattern.

1. A discovering entity has a task, intent, policy requirement, or operational
   need.
2. The discovering entity needs to find an entity, or class of entities, that
   can satisfy that need.
3. The discovering entity forms a discovery request using information such as
   a name, organisation, entity type, capability, location, jurisdiction,
   communication protocol, or policy constraint.
4. The discovery mechanism returns information about one or more candidate
   entities.
5. The discovering entity uses that information to decide whether selection,
   authorisation, capability exchange, or communication should be attempted.

The last step is outside the scope of discovery. However, discovery has to
return enough information for this step to be possible.

In {{appointment-coordination}}, Alice's lunch request creates the need
(step 1) for a calendar-coordination agent at Bob's organisation (step 2).
The assistant queries that organisation's discovery entry point by capability
(step 3) and receives candidates with their contact information (step 4).
Choosing a candidate, obtaining authorisation, and exchanging proposed times
are step 5. In {{personalised-live-media}}, the same steps are repeated for
the compute allocation capability, the data services, and the site
controllers. In {{visitor-assistance}}, the request in step 3 names no
organisation, entity, or capability: the network the assistant has joined
bounds it. In {{infrastructure-assisted-managed-enterprise}}, the request in
step 3 names an identified resource, and infrastructure-provided requester
context helps determine the discovery domain or entry point used. In
{{delegated-service-booking}}, the request in step 3 starts with a business's
domain name and service-booking capability, follows a delegation reference to
the currently authorised multi-tenant platform, and receives tenant-scoped
information in step 4.

The Architecture determines which query properties belong in minimum discovery
information. Other constraints are evaluated by the application.

Discovery may take several steps. A client may follow a reference, refresh a
cached result, or repeat a query when the information is no longer sufficient.

# Categories of Discovery {#categories-of-discovery}

The categories generalise the scenarios in {{scenarios}}. Each category
includes assumptions, discovery impacts, and examples within the settings in
{{applicability}}.

## Capability-Oriented Discovery

A client needs to find an entity that provides a particular function or
capability, such as an agent, tool, task, service, or model-serving endpoint.

### Assumptions

The client can express the required function using the discovery properties
supported by the architecture. A service type or capability identifier may be
sufficient. The result identifies the function and how to reach the entity,
and may include a reference to a capability card.

### Discovery Impacts

Capability-oriented discovery suggests support for discovery by function,
capability, skill, entity type, and protocol. The returned discovery information
needs to include enough information to allow later selection, authorisation,
capability exchange, or communication to be attempted.

### Examples

A scheduling assistant needs to find a calendar-coordination agent at a
partner organisation and learn how to contact it. This is the scenario in
{{appointment-coordination}}.

An agentic workflow decomposes a user request into several subtasks. The
workflow needs to discover agents, tools, services, or tasks that can
participate in the work. Discovery provides candidate entities and their
published properties; the workflow then performs selection and orchestration
outside DAWN.

## Resource-Oriented Discovery

A client needs to discover resources supporting an AI system, such as data
sources, knowledge bases, models, inference services, or compute services.

### Assumptions

This discovery category assumes that the discovered resource may have
properties that are partly static and partly dynamic. For example, a dataset
description may be relatively stable, while freshness or access policy may
change. A compute resource may have stable hardware properties but rapidly
changing availability, load, price, or locality.

It also assumes that some discovery information may be sensitive. Data
classification, model provenance, jurisdiction, permitted use, and operational
capacity may need visibility controls.

### Discovery Impacts

Discovery returns the minimum information needed to locate and contact the
resource. It may return a pointer to an application service for current state,
detailed policy, or authorisation. Accessing an already known data source to
read its contents is an application query, not resource discovery.

Properties such as jurisdiction, format, freshness, and access method may
motivate discovery requirements. The Architecture work determines which belong
in the minimum discovery information. Richer descriptions, live availability,
and detailed policy information are obtained outside the discovery process.

### Examples

An enterprise agent needs to find a data source for retrieval-augmented
generation. Discovery identifies a relevant internal source and how to contact
it. The application subsequently checks detailed freshness, format, and access
conditions and retrieves data through the source's native interface.

A scheduler for an AI workload needs to find a compute service within its
organisation or a cooperating provider. Discovery identifies the service and
its contact information. Checking accelerator availability, jurisdictional
constraints, and allocation policy can require subsequent application queries.
The scenario in {{personalised-live-media}} is an instance of this example.

An AI application needs to find an inference service for a particular modality.
Discovery supplies the relevant service type and communication information.
Detailed model provenance, safety classification, and permitted use are assessed
outside discovery where they exceed the minimum information.

A user or agent needs to discover a model-serving resource for inference.
Discovery supplies its function and access method; subsequent interaction
obtains richer model information when needed.

## Administrative Scope Extensions

Discovery crosses organisational, administrative, or tenancy boundaries.
A client may need to find a partner's resource, or a provider may expose
different discovery views to its tenants, customers, or departments.

### Assumptions

Organisations control what they publish and who can see it. Cooperation and
authority to act for a user rely on existing arrangements. Discovery information
may identify the publishing domain or responsible party to support later checks.

### Discovery Impacts

DAWN discovery needs to support discovery across administrative domains without
requiring a single central registry. It also needs to support scoped discovery
where the information returned depends on tenant, customer, department, network,
or policy context.

Publication scope helps the client interpret a result. Discovery must also
avoid exposing sensitive tenant or organisational structure to unauthorised
parties.

### Examples

An enterprise agent acting for an employee needs to discover an agent at a
cooperating supplier. The discovery result indicates how to contact the
supplier's agent and provides information needed by later authorisation and
policy checks.

A software-as-a-service provider hosts agents or tools for multiple customers.
Each customer needs discovery information scoped to its own tenancy. The same
provider may also need different discovery views for internal operators and
cooperating customers.

A research consortium operates AI services across several cooperating
institutions with established trust relationships. Each institution publishes
information about its own agents, data services, and tools. Collaborators need
to discover entities by capability while respecting institutional boundaries
and trust models.

## Operational Discovery

A human operator, management system, or AI operations agent needs to locate
AI resources and supporting tools for troubleshooting, audit, incident response,
or compliance review.

### Assumptions

This discovery category assumes that discovery is useful for both autonomous
systems and human-operated tools. It also assumes that operational environments
may be multi-vendor, multi-domain, and partly private.

Operational discovery needs to identify relevant resources and how to contact
them. An operational client may subsequently obtain detailed runtime state,
observability data, or compliance information. Those exchanges are outside
discovery and may require separate permissions.

### Discovery Impacts

DAWN discovery may need to support tooling and operational inspection, not only
agent-to-agent workflows. Discovery metadata may need to be logged, auditable,
and understandable by operators.

Management and diagnostics for the discovery system itself may also be needed
so that operators can understand discovery behaviour and failures.

Brokers, directory services, and operational tools may themselves be discovery
targets when they support an AI system.

Observability of the discovery process is a separate operational consideration.
Recording a discovery result or logging a later action does not itself
constitute discovery of an operational resource.

### Examples

A human operator needs to locate the AI agents maintained by a team within an
organisation. Discovery provides their service types and communication
information. Inspection of their runtime behaviour occurs subsequently.

An AI-assisted network operations system needs to discover telemetry sources,
topology systems, control points, and remediation tools within an organisation
or cooperating group. DAWN can help identify these supporting AI resources and
their communication methods. Diagnosis, correlation, action recommendation,
and remediation remain outside discovery. The managed-enterprise scenario in
{{infrastructure-assisted-managed-enterprise}} illustrates how
infrastructure-provided resource state and requester context can assist this
bootstrap discovery.

An edge deployment includes lightweight agents that need fast and cacheable
discovery because local connectivity is constrained. Discovery provides enough
stable information for connection bootstrapping while avoiding reliance on
rapidly changing operational state.

# Classes of Use Case

The taxonomy in {{I-D.akhavain-moussa-dawn-problem-statement}} provides
background for classifying AI resources and their supporting entities.

## AI Agent

TBD

## Software Service

TBD

## Compute Workload

TBD

## Network Function

TBD

## Application Endpoint

TBD

# Security Considerations

The use cases in this document involve discovery information that may affect
which entity is contacted, what protocol is used, and what trust indicators are
presented. Incorrect or malicious discovery information could cause a
discovering entity to contact the wrong entity, disclose information to an
attacker, or use an unsuitable service.

Outside a local network, all discovery information exchanged between DAWN
participants requires integrity protection. Local deployments may also provide
such protection. Where it is absent, the deployment needs to account for the
risks of unprotected discovery information; locality alone does not establish
trust.

Discovery mechanisms also need to address authenticity, freshness, and access
controls using established security mechanisms and trust arrangements. A
cached digest or version comparison detects change but does not independently
authenticate discovery content. This document does not select a protection
mechanism or define new trust-evaluation methods.

Security of discovery metadata is distinct from trust in the discovered entity.
Authentication, authorisation, attestation, and policy checks for later
interaction are outside discovery.

Identity management and establishing trust relationships are also outside
DAWN's initial scope; an authentic publication does not establish authority to
act for a particular person.

# Privacy Considerations

Discovery queries may reveal information about the intent, capability needs, or
operational state of the discovering entity. Published discovery information may
also reveal information about deployed services, agents, data sources, models,
or organisational relationships.

This suggests that a DAWN discovery mechanism will need to consider what
information is public, what information is restricted, and what information
should not be exposed through discovery.

Privacy-sensitive information can include proprietary capabilities, deployment
location, capacity, runtime state, model or dataset metadata, requester
identity, search history, and query intent.

# Operational Considerations

Enterprise, cloud, and edge deployments have different needs for publication,
caching, freshness, authorisation, observability, and operational control.

Dynamic information such as current load, availability, price, or status may
change too frequently to be carried directly in a general discovery mechanism.
Such application state can be obtained outside discovery through a referenced
service. The minimum discovery information has its own freshness needs: an
endpoint or supported protocol may also change.

A client may refresh retained information or repeat discovery when it is no
longer sufficient. A changed description need not imply a different entity, and
a temporary communication failure need not imply withdrawal. Recovery of
application state or transfer of an existing task to a replacement is outside
discovery.

Across administrative domains, operational considerations include publication
authority, caching, freshness, visibility controls, logging, abuse handling, and
failure behaviour.

# IANA Considerations

This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank Adrian Farrel and Jim Mozley for early discussion in the
creation of this document, and their ongoing reviews and comments.

We also thank the following people for their DAWN mailing-list comments:
Tommy Jensen (concrete use cases), Mohamed Boucadair (discovery starting
points), Sumit Ahuja (capability discovery), Roman Danyliw (security and
privacy), Matthew Quick (cross-domain applicability), Pete Resnick (agent
identity considerations), and Mirja Kuehlewind (discovery steps).

Finally, we thank the following for their contribution to the use case practical
examples:

* Revika Anand, Lancaster University
* Edward Revika, Lancaster University
