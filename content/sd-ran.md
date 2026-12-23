---
title: Aether Near-RT RIC
layout: component
short: An open source near real-time RIC and exemplar xApps for monitoring and controlling an O-RAN compliant RAN.
lede: Aether Near-RT RIC, formerly SD-RAN™, is an open source near real-time RAN Intelligent Controller with a set of exemplar xApps. It is an optional building block of Aether.
logo: /wp-content/uploads/sites/11/2024/06/SD-RAN.png
diagram:
  src: /wp-content/uploads/sites/11/2024/07/nRT-RIC.png
  alt: Aether near real-time RIC architecture. xApps and the non-real-time service management layer sit above the RIC services, which connect to RAN elements over E2.
resources:
  - {name: White paper, kind: PDF, url: /wp-content/uploads/sites/11/2024/05/SD-RAN-v2.0.pdf}
  - {name: Guide, kind: Docs, url: 'https://docs.sd-ran.org/master/index.html'}
  - {name: SD-RAN v1.5 techinar, kind: Video, url: 'https://www.youtube.com/watch?v=IiyyBCnqsZw'}
  - {name: Near-RT RIC report, kind: PDF, url: /wp-content/uploads/sites/11/2025/03/Near-RTRICComparison_v1.0.pdf}
videos:
  - {id: FwOLEjALDaQ, title: Watch the SD-RAN video}
---

The Aether Near-RT RIC connects over the E2 interface to a RAN that you provide separately, and its xApps use that connection to monitor and control the RAN. It is not itself a RAN: it does not include a base station (CU, DU or RU). The project was previously called SD-RAN, and that name still appears in its documentation, videos and earlier announcements.

The Aether Near-RT RIC is cloud native and builds on ONF’s well established open source [ONOS SDN Controller](https://opennetworking.org/onos/).

The Aether Near-RT RIC both leverages and supports the O-RAN architecture. As the O-RAN specifications evolve, the Aether Near-RT RIC will continue to adopt them. As the project creates new functionality, all extensions and learnings will be contributed back to the O-RAN, informing future specifications.
