---
id: "distancionnoe-zondirovanie-zemli"
title: "Earth Remote Sensing: What Satellite Images Can Tell You"
description: "Learn about Earth remote sensing using a reservoir as an example. Compare aerial and satellite imaging and learn how to trace a shoreline in GIS."
language: "en"
category: "geography"
published: "2026-12-06"
source_url: "https://www.tezzy.kz/blog/distancionnoe-zondirovanie-zemli"
author: "Tezzy"
license: "CC-BY-4.0"
keywords: ["Earth remote sensing", "examples of remote sensing applications", "aerial and satellite imaging", "how to read satellite images", "satellite image resolution", "satellite imagery in GIS"]
---

# Earth Remote Sensing: What Satellite Images Can Tell You

How to spot a shoreline change in two satellite images, choose the right level of detail, and compare the outlines in GIS.

Earth remote sensing means gathering information about Earth's surface from far away, for example from an aircraft or satellite. Satellite images can help you track changes in the outline of a reservoir. High-resolution images show finer details of the shore.

## How Do Aerial and Satellite Imaging Differ?

**In aerial imaging**, the image is taken from the air. A drone works well for a small section of shoreline. Before taking the image, mark on the map which stretch of shoreline must fit entirely in the frame.

**In satellite imaging**, a satellite takes images of Earth's surface. When you need to trace the outline of the whole reservoir, look for an image that covers it entirely. If you want to see how the shoreline changed over time, choose images of the same area taken on different dates.

When choosing an image, check both coverage and resolution. Even if the whole reservoir fits in the frame, a small bend in the shoreline may be hard to see. To compare that bend, you need an image in which you can make out its outline.

> **Test trap.**
>
> Zooming in on your screen enlarges the image that was already captured. If you can't make out a small shoreline feature in the original image, you'll need another image that shows it.

## How Do You Read a Satellite Image and Transfer the Result to GIS?

> **Example.**
>
> Imagine two images of the same reservoir. Both show the same headland, and in the later image, the water next to it covers an area that previously looked like dry land. Your task is to mark where the water's edge changed.

1. **Find the same location in both images.** Start at the headland and follow the shoreline from there. This lets you compare the same stretch even if the reservoir takes up slightly more of the frame in one image.
2. **Trace the boundary wherever you can do so confidently.** This is part of image interpretation: you identify a feature and trace its outline. If you can see the line at the headland but lose it farther along, mark the section you can see clearly. In your conclusion, specify which part of the shore your observation applies to.
3. **Georeference the images using a coordinate system.** This puts the headland in the correct place on the map in both images. In a geographic information system (GIS), trace each outline on a separate layer to see where the lines overlap and where they diverge.

![Aligning shorelines using the same headland](https://www.tezzy.kz/blog/figures/distancionnoe-zondirovanie-zemli/shoreline.svg)

Write your conclusion for the stretch you marked: in the later image, the water near the headland covered an area beyond the previous shoreline.

## Where Can You Use This Method?

You can use the same steps to compare the water's edge before and after a river floods. If you want to know what causes flooding, continue with the article on [rivers and other bodies of water](https://www.tezzy.kz/blog/gidrosfera-chto-eto). The [guide to map scale and coordinates](https://www.tezzy.kz/blog/masshtab-karty) will help you work with an image on a map. The article on [geoinformatics and GIS](https://www.tezzy.kz/blog/gis-chto-eto) shows how digital layers work in more detail.

## How Can You Remember the Steps from Image to Map?

Draw a headland and trace the shore with two lines as if you were adding outlines from different images. Point to the part of the shoreline where the lines diverge and say which of the two outlines comes from the later image.

## Check What You Learned

### Check Your Understanding

**1. How is an image of a reservoir taken from space?**

- A) A drone takes it above the shoreline
- B) A satellite takes it
- C) An aircraft takes it

<details><summary>Answer</summary>

**B) A satellite takes it** — Images from space are taken by satellites. Aircraft and drones are used for aerial imaging.

</details>

**2. What determines the level of detail in an image?**

- A) The order of the layers on the map
- B) The image resolution
- C) The size of the window displaying the image

<details><summary>Answer</summary>

**B) The image resolution** — At higher resolution, you can make out more small features of the terrain.

</details>

**3. What will help you compare the water's edge at the same location?**

- A) Georeferencing the images and comparing the outlines in GIS
- B) Opening the later image in full-screen mode
- C) Choosing the image in which the water looks brighter

<details><summary>Answer</summary>

**A) Georeferencing the images and comparing the outlines in GIS** — Coordinates let you align data for the same area, and the layers show the positions of both boundaries.

</details>

## How to Study This Topic in Tezzy

1. Open [“Study Notes”](https://www.tezzy.org/app/conspects), choose Geography, and find “Fundamentals of Geoinformatics.” Start with the chapter on remote sensing, then look at “Key Points” and the reference sheet. Find the part that explains why an image needs to be georeferenced.
2. Turn on audio playback while you're on the go. The current paragraph is highlighted, and you can set the speed up to 2×. When you come across a familiar term, try explaining it using the headland and shoreline as examples.
3. After the topic, answer about 30 questions to check your understanding. Revisit the questions you had to guess after reading the relevant chapter. Try explaining your choice aloud.

**What else the notes cover:** geographic databases, geographic data visualization, navigation systems, and geoinformatics in Kazakhstan.

> **Study notes on this topic** are available in [Tezzy](https://www.tezzy.kz/konspekty/geography): a topic aligned with the UNT (ENT) specifications, audio, and a test right after the reading.

## Frequently Asked Questions

**Can you spot a shoreline change from a single image?**

A single image shows the shore as it was when the image was taken. To make a comparison, you need another image of the same area taken at a different time.

**How can you take an aerial image of a small section of shoreline?**

You can use a drone to capture a small area. Make sure the entire stretch of shoreline you need is visible in the image.

**Why does a satellite image need to be georeferenced?**

Georeferencing helps you position the image on a map and compare it with other data for the same area.

---

*Source: [Tezzy — UNT preparation](https://www.tezzy.kz/blog/distancionnoe-zondirovanie-zemli). Published by Tezzy under CC BY 4.0: credit Tezzy and link to the original when reusing.*

**About Tezzy.** [Tezzy](https://www.tezzy.kz) is a UNT (ENT) preparation app in Kazakh and Russian: 60,000+ questions in 16 subjects, a full mock UNT with AI review, 220 topic notes with almost 98 hours of voice-over, 489 video lessons and 133 interactives. Free: a [mini mock exam](https://www.tezzy.kz/probnyj-ent) without sign-up, the first topic of every subject in the [notes](https://www.tezzy.kz/konspekty) and one [interactive](https://www.tezzy.kz/interaktivy) per subject. Web app [tezzy.org](https://www.tezzy.org), iPhone and Android apps.
