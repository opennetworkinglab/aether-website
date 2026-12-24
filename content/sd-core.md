---
title: SD-Core
headTitle: 'Aether SD-Core: open source 5G core'
description: Aether SD-Core is an open source, cloud native 5G core for private 5G networks. It is based on 3GPP Release 18 and runs on Kubernetes.
layout: component
short: An open source, cloud native 5G mobile core, and the centerpiece of Aether.
lede: Aether SD-Core is an open source, cloud native 5G core for private 5G networks, and the centerpiece of Aether.
logo: /wp-content/uploads/sites/11/2024/06/SD-CORE_LOGO.png
diagram:
  src: /wp-content/uploads/sites/11/2024/05/SD-Core-Arch_1705076412.webp
  alt: SD-Core architecture. The 5G control plane functions and the deprecated 4G control plane functions share one UPF, which connects base stations to the Internet.
  caption: The 4G control plane, at the bottom of the diagram, is deprecated.
resources:
  - {name: SD-Core guide, kind: Docs, url: 'https://docs.sd-core.aetherproject.org/'}
  - {name: Quick start, kind: Docs, url: 'https://docs.aetherproject.org/onramp/start.html'}
  - {name: Source code, kind: GitHub, url: 'https://github.com/omec-project'}
  - {name: Helm charts, kind: GitHub, url: 'https://github.com/omec-project/sdcore-helm-charts'}
  - {name: White paper, kind: PDF, url: /wp-content/uploads/sites/11/2024/05/SD-Core-Technical-White-Paper-FINAL-1.pdf}
videos:
  - {id: OGAPuLmZBdc, title: Watch the SD-Core video}
---

SD-Core provides the network functions of a 5G standalone core as containers, with Helm charts to deploy them on Kubernetes. It can run as part of Aether, as a stand-alone mobile core, or as individual components in your own design.

SD-Core is based on the 3GPP Release 18 specifications and implements a subset of them. See the [supported procedures, interfaces and services](https://docs.sd-core.aetherproject.org/overview/3gpp-compliance-5g.html).

## Features

- **5G control plane:** AMF, SMF, NRF, AUSF, UDM, UDR, PCF and NSSF.
- **User plane:** a software UPF based on BESS, with DPDK, AF_XDP and AF_PACKET modes. One control plane can manage many UPFs across edge sites.
- **Network slicing and QoS:** set slices, subscribers and QoS parameters at runtime through an API.
- **Voice and Wi-Fi:** an Application Function (AF) that requests QoS for IMS calls, and an N3IWF for access over untrusted networks such as Wi-Fi.
- **Monitoring:** telemetry that third-party applications can use for closed-loop control of edge applications.

## Try it on one machine

The [OnRamp quick start](https://docs.aetherproject.org/onramp/start.html) installs Kubernetes and SD-Core on a single server, then runs emulated 5G traffic through it with gNBsim. You need:

- An x86-64 CPU with AVX2 and at least 4 cores (8 is ideal)
- 16 GB of RAM (32 GB is ideal)
- A clean install of Ubuntu Server 22.04, 24.04 or 26.04

To install the Helm charts yourself, follow the [5G deployment guide](https://docs.sd-core.aetherproject.org/deployment/deployment5G.html).

## Connect a radio network

OnRamp has blueprints that connect SD-Core to emulated, software and physical radios:

- **Emulated:** [gNBsim](https://docs.aetherproject.org/onramp/gnbsim.html) and [UERANSIM](https://docs.aetherproject.org/onramp/ueransim.html)
- **Software:** [OCUDU](https://docs.aetherproject.org/onramp/ocudu.html), [srsRAN 5G](https://docs.aetherproject.org/onramp/srsran.html) and [OAI 5G](https://docs.aetherproject.org/onramp/oai.html)
- **Physical:** [gNBs](https://docs.aetherproject.org/onramp/gnb.html)

## Who uses SD-Core

Canonical, IOS-MCN and ngKore build on SD-Core. [See the deployments](/aether-deployments/).

## Is 4G supported?

SD-Core 4G, which also provides 5G non-standalone, is deprecated. It is still packaged in the Helm charts, but it is no longer developed or maintained and will be removed in a future release. Use the 5G core for new deployments.
