---
layout: talk
active: bob2027
title: "Developing and deploying unikernels in OCaml"
speaker: Calascibetta
time: 17:00–18:30
type: Tutorial
language: english
head: 2027
portrait: calascibetta.webp
---

Our cooperative, Robur, has been developing and deploying unikernels for several years, and drawing on this experience, we have developed a new workflow for developers and operators with the goal of 'democratising' the production and use of unikernels.

We have therefore developed new tools (unic and mfetch) as well as new libraries (Miou, mkernel and mnet) to offer a completely new workflow for developing unikernels with OCaml 5.

This new workflow allows us both to integrate components from js_of_ocaml, which was not the case with MirageOS. The libraries providing the building blocks required for unikernels (scheduler, TCP/IP stack, file system, etc.) have been designed based on our experience over the last 10 years to make them easier for newcomers to use.
 
In this tutorial, the aim will be to develop a small website offering a chatroom as a unikernel and to deploy it on our infrastructure. This will introduce participants to the development and use of unikernels using Albatross. Finally, we will also present a way to monitor these unikernels.

We'll use this tutorial to explore some of the unikernels that our cooperative has developed, to give participants ideas about what is currently possible with unikernels (from VPNs to email services and even a simple website).


### Calascibetta
Fediverse: [@dinosaure@mastodon.social](https://mastodon.social/@dinosaure)

I work for a co-operative, robur.coop, developing and deploying unikernels. I work alongside other members of the community such as INRIA, OCamlPro, Ahrefs and Tarides. My hobby is creating more unikernels!