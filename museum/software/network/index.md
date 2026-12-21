---
title: Network
layout: default
description: Explore networking projects by Arno den Hond, including mesh networking, chat clients, and simulation tools.
toc: true
---

<nav class="table-of-contents" aria-label="Table of Contents" markdown="1">
<p class="toc-title">Table of Contents</p>

* Contents
{:toc}
</nav>

[DARPA](http://en.wikipedia.org/wiki/Darpa) 2.0

Distributed Adaptive Routing Protocol by Arno

---

1. spam
2. dont send a message twice
3. store direction of sender. if destination known, dont spam
4. dont send a message back
5. multicast
6. count hops

[Fallacies](http://en.wikipedia.org/wiki/Fallacies_of_Distributed_Computing)

![](networkflow.png)

## Clients

### PingPongProgram (J2SE)

![](pingpongprogram.jpg)
![](MultiPing1.jpg)
![](MultiPing2.jpg)
![](MultiPing3.jpg)
[pingpong.zip](pingpong.zip)

### MultiChat (J2ME)

A chat midlet for use over ArNet. Designed for group conversations.

![](multichat1.jpg)
![](multichat2.jpg)
![](multichat3.jpg)
![](multichat4.jpg)
![](multichat5.jpg)
[MultiChat.jar](MultiChat.jar)

## Servers

### LocalAccess (J2SE)
![](localaccessdiagram.jpg)
![](state1.jpg)
![](state2.jpg)
[LocalAccess.zip](LocalAccess.zip)

### ArNet (J2ME)

A mesh networking node. Connects to other nodes over TCP/IP and routes messages according to protocol.

![](arnetdiagram.jpg)
![](arnet1.jpg)
![](arnet2.jpg)
![](arnet3.jpg)
![](arnet4.jpg)
[ArNet.jar](ArNet.jar)

## Simulators

### Router Playing Game (2001)

  ![](rpg.jpg)

[rpg.zip](rpg.zip)


### LoadSim (2003)

[LoadSim.zip](LoadSim.zip)

### NetSim (2005)

![](netsimdiagram.jpg)

![](netsim.jpg)

[netsim.zip](netsim.zip)

[NetSim.jar](NetSim.jar)

---

[ArNet and MultiChat sourcecode](micronet.zip)

