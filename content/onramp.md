---
title: OnRamp
layout: component
short: Blueprints and tooling to assemble, deploy and operate Aether on your own hardware.
lede: OnRamp makes it easy to assemble a customized configuration of Aether and deploy it on your own hardware.
diagram:
  src: /wp-content/uploads/sites/11/2024/05/OnRamp_1715201402.webp
  alt: OnRamp pipeline. Code moves through continuous integration into an artifact repository, then continuous deployment combines it with a configuration repository to create a local Aether deployment.
resources:
  - {name: Guide, kind: Docs, url: 'https://docs.aetherproject.org/onramp/overview.html'}
  - {name: Source code, kind: GitHub, url: 'https://github.com/opennetworkinglab/aether-onramp'}
---

It provides an incremental path for users to learn about all the moving parts in Aether; customize Aether for different target environments; experiment with scalable edge apps; and operate Aether with live 5G traffic.

OnRamp defines a set of blueprints, starting with the *QuickStart* blueprint that installs SD-Core and the gNBsim workload generator in a single VM, and scaling up to a full Kubernetes cluster running SD-Core connected to a combination of emulated and physical gNBs. A separate, optional blueprint runs the [Aether Near-RT RIC](/sd-ran/) alongside SD-Core.
