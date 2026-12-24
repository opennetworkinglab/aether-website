---
title: Frequently asked questions
---

## Is Aether a managed service?

Aether was originally designed as a managed cloud service, with a dedicated ops team at ONF supporting 24/7 service at multiple edge sites. From 2019 through 2023 sites joined Aether by working jointly with the ONF ops team to bring up a local Aether cluster. Today, Aether has been re-packaged as an open source software platform that anyone is free to download, deploy, and operate on their own hardware, with [OnRamp](/onramp/) providing the deployment machinery users engage to configure their local installation.

## Does Aether support private 5G?

Yes. [Aether is designed](https://5g.systemsapproach.org) to provide local breakout for enterprise deployments, with the 5G User Plane running on-prem and the 5G Control Plane running either locally or in a central cloud. An API gives enterprises control over a cloud-managed Connectivity-as-a-Service, including the ability to add devices, create slices that connect select devices to edge applications, and set both slice-wide and per-device QoS parameters.

## Are SD-Core and Aether Near-RT RIC stand-alone components?

Yes. Both [SD-Core](/sd-core/) and [Aether Near-RT RIC](/sd-ran/) (formerly SD-RAN) are implemented as Kubernetes workloads that can be installed on their own, or in combination with other components to build an end-to-end Aether connectivity service. Each possible combination, including both emulated and physical radios, corresponds to an [OnRamp](/onramp/) blueprint. Users are also free to directly download the Helm Charts and Docker Images that implement SD-Core and Aether Near-RT RIC, respectively, and install them using their own deployment machinery.

## What is Aether's backstory?

Aether was originally developed by the engineering team at the Open Networking Foundation ([ONF](https://opennetworking.org/)) as part of a DARPA-funded program to build a *programmable and verifiably correct 5G network with closed-loop control*. In collaboration with researchers at Stanford, Princeton, and Cornell, the ONF team leveraged its decade long experience building SDN solutions and platforms, including [ONOS](https://opennetworking.org/onos/) (Open Network Operating System), [CORD](https://opennetworking.org/cord/) (Central Office Rearchitected as a Datacenter), and the [P4](https://p4.org) programming language. The Aether Project moved from [ONF to the Linux Foundation](https://www.linuxfoundation.org/press/onf-merges-market-leading-portfolio-of-networking-projects-into-linux-foundation) in February 2024.

## How do I get involved?

There are many ways you can get involved:

- [Join the Aether Project as a member](https://enrollment.lfx.linuxfoundation.org/?project=aether-fund)
- [Attend meetings](https://zoom-lfx.platform.linuxfoundation.org/meetings/aether-fund)
- [Sign up for the Aether mailing list](https://lists.aetherproject.org/g/announce)
- [Join the Aether Slack channel](https://aether5g-project.slack.com/)
- [View the Aether v2.2.0-dev webinar](https://youtu.be/XsqAnBNUlIY)
- [Review the Aether documentation](https://docs.aetherproject.org/)
