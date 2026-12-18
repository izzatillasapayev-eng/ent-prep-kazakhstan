---
id: "kompyuternye-seti"
title: "Computer networks: IP addresses, protocols, and security"
description: "Computer networks explained simply: how devices find each other using IP addresses, why protocols matter, and how to protect your data."
language: "en"
category: "informatics"
published: "2026-08-04"
source_url: "https://www.tezzy.kz/blog/kompyuternye-seti"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["computer networks", "IP address", "information security", "computer networks explained", "computer networks computer science", "types of computer networks"]
---

# Computer networks: IP addresses, protocols, and security

Follow data as it travels across a network, learn what IP addresses and protocols do, and pick up some practical rules for staying safe online.

**Computer networks** are groups of computers and other devices connected to exchange data and share resources. When you open a website or send a file to a classmate, the network has to find the recipient, transfer the data according to shared rules, and prevent anyone else from intercepting it.

Imagine a delivery in Almaty: the IP address tells the courier where to take the parcel, the protocol sets the rules for handing it over, and information security prevents anyone else from taking or replacing the contents. The analogy simplifies the technical details while showing what each of the three concepts does.

## What are computer networks, and how are they classified?

A computer network connects devices through communication channels and lets them share data and equipment. For example, computers in a classroom can use the same printer, and a phone and laptop at home can connect through the same router.

Networks are classified by four criteria: geographic coverage, organizational ownership, transmission speed, and the medium used to transmit data. Focus here on how the classification works. You can study the individual types separately.

To make sense of the classification, start by asking: **which criterion are we using?** Then it becomes clear that “local” describes the network's geographic reach and “wireless” describes its transmission medium.

If you want to start by identifying the parts of a device, read the article on [how a computer works](https://www.tezzy.kz/blog/ustroystvo-kompyutera). This will help you tell computer components apart from the elements of a network.

## How do IP addresses and protocols get data to its destination?

An **IP address** is a network address used to locate nodes and send and receive information between them. A node can be any device with access to the network. An IPv4 address is written as four decimal numbers from 0 to 255, separated by dots, for example `192.168.10.43`.

An address alone is insufficient. Devices need shared rules for communicating. A **protocol** is a shared rule that computers follow when sending and receiving information on a network. TCP/IP standardizes how data is split into packets, how those packets are addressed and delivered, how data is reassembled, and how the transfer is checked for errors.

> **Example.**
>
> You send a photo to a friend. The network sends the file in separate packets, and the recipient's device puts them back together to recreate the original file. IP helps route the packets, while TCP helps transmit and check the data.

This ties into [information encoding](https://www.tezzy.kz/blog/kodirovanie-informacii): what travels across the network is the digital data that represents the photo or music.

## What does information security mean?

Information security protects three properties of information:

- **availability** means that a service you need can be accessed within a reasonable time
- **integrity** means that information remains unaltered
- **confidentiality** means that unauthorized users cannot access it.

You can assess a situation with three questions. Can I access the data? Has anyone changed it? Has anyone seen it who should not have? If a website does not respond, availability is affected. If someone replaces the contents of a message, integrity is affected. If an unauthorized person learns your password, confidentiality is affected.

**Phishing** is the theft of internet users' private information, usernames, and passwords. Check a suspicious email before clicking its links. On public Wi-Fi, disable automatic connections and avoid sending usernames or passwords.

> **Test trap.**
>
> A strong password cannot make a suspicious page safe. If you enter it on a fake site, the attacker will get the very password you worked so hard to come up with.

## How can you remember IP addresses, protocols, and the three properties of information security?

Draw the journey of a message in three panels:

1. **Address:** Where is the packet going?
2. **Rule:** How do the devices exchange it?
3. **Protection:** Can its owner access it, is it intact, and is it hidden from unauthorized users?

Then cover your drawing and recreate it from memory. This is [active recall](https://www.tezzy.kz/blog/aktivnoe-pripominanie): you bring the definitions to mind without rereading them. For a complex classification, you can make a [mind map](https://www.tezzy.kz/blog/intellekt-karta) with the network in the centre and the four classification criteria on the branches.

## Where will you encounter this topic again?

You will need IP addresses and protocols when you study websites, cloud services, databases, and Internet of Things devices. A good next step is to see how networks relate to [current IT trends](https://www.tezzy.kz/blog/it-trendy-i-startapy).

> **Tip.**
>
> On the UNT (ENT), first decide whether the question is asking about a device's address, a rule for exchanging data, or a security property. This helps you rule out similar terms.

## Short quiz

### Check your understanding

**1. What helps you locate a node and send information to it?**

- A) Topology
- B) IP address
- C) Antivirus
- D) Printer

<details><summary>Answer</summary>

**B) IP address** — An IP address is needed to locate nodes and send and receive information between them.

</details>

**2. What sets a shared rule for exchanging data?**

- A) Local area network
- B) Password
- C) Protocol
- D) Workstation

<details><summary>Answer</summary>

**C) Protocol** — A protocol defines the rules that computers follow to send and receive information.

</details>

**3. Which property is compromised if the contents of a message are secretly changed?**

- A) Availability
- B) Integrity
- C) Speed
- D) Scalability

<details><summary>Answer</summary>

**B) Integrity** — Integrity means keeping information unaltered.

</details>

**4. What is safer to do on public Wi-Fi?**

- A) Send a password in a message
- B) Enable automatic connections
- C) Avoid sending usernames and passwords
- D) Open a suspicious link

<details><summary>Answer</summary>

**C) Avoid sending usernames and passwords** — Avoid sending usernames or passwords over public Wi-Fi, and disable automatic connections.

</details>

## What else should you know about this topic?

Network topologies, servers and workstations, network equipment, bandwidth, wireless technologies, encryption, backups, and viruses and antivirus software.

In Tezzy, you can take tests on this topic and get an AI explanation for each question, including a brief rationale, a hint, and an explanation of the incorrect choices.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty), with coverage based on the UNT specifications, audio, and a test right after the reading.

## Frequently asked questions

**What is a computer network in simple terms?**

It is a group of computers and other devices connected through communication channels so they can exchange data and share resources.

**What is an IP address used for?**

An IP address helps you locate the right node on a network, send it information, and receive a response.

**What is a network protocol?**

It is a shared rule that computers follow to represent, send, and receive information on a network.

**What does information security consist of?**

It is based on the availability, integrity, and confidentiality of information. Security measures must preserve all three properties.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/kompyuternye-seti). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
