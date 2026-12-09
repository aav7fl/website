---
layout: post
title: 'Cataloging Birds at My Feeders with a Security Camera and Local AI'
date: '2026-12-06 22:52'
#updated: '2026-12-06 22:52'
comments: true
image:
  path: /assets/img/2026/12/bird-feeder-collage.jpg
  height: 1080
  width: 1440
alt: Collage of bird species that my bird feeder camera has captured in the last few months
published: true
tag: "large project"
description: "Using a security camera, Frigate, and YA-WAMF to identify the birds seen at my feeders and compare them with what BirdNET-Go hears."
amp:
  - video
---

I always hear stories about how developers eventually hit a point in their career where they decide to run their own homestead, turn their garage into a woodworking shop, or rebuild an engine. It seems to be about doing something with your hands. My arc has me completely aligned me with birding.

For me it's about noticing and appreciating the abundance and diversity of the things around you. This can apply plants or bugs, but for me it was birds. Each species has its own specific traits, variations in plumage, season behavioral changes, songs, and more. 

To become more tuned into these observations, I keyed into the part of sound last year when I learned about BirdNET-Go. Simply put, that project takes the audio from my security cameras and runs realtime species detections. These detections are recorded and saved, which sometimes alert me of certain species.

- [{{ '/blog/2025/05/backyard-bird-tracking-with-ai' | absolute_url }}](/blog/2025/05/backyard-bird-tracking-with-ai)

But this only covers _part_ of an observation. When birding, they won't always make noise. Especially during their nonbreeding season. Instead, one needs to rely on sight. 

[BirdNET-Go](https://github.com/tphakala/birdnet-go) is my ears at home, but I wanted something to be my eyes. 👀

<!-- ## Table of Contents -->

{% include toc.html %}

<!-- If an HTML tag has an attribute markdown="block", then the content of the tag is parsed as block level elements. -->
<!-- https://kramdown.gettalong.org/syntax.html#html-blocks -->
<!-- <details markdown="block">

<summary>Changelog</summary>

> - 2026-07-13: Changelog Entry #1
> - 2026-07-14: Changelog Entry #2
> - 2026-07-15: Changelog Entry #3

</details> -->

## TODO

- Add some kind of link with Home Assistant. Automations/camera/tracking? What does the API provide.
- include favorite feeder posts. raccoons, downy/hairy, busy feeder record (and note this)
- Convert images (except banner?) to webp? Keep 800 - 1200 wide

## The Eyes Have It

At the time of writing, I have had the privilege to observe and _photograph_ 193 different bird species! 

- [{{ '/birds' | absolute_url }}](/birds)

I've been slowing building up different skills for listening at spotting birds. In the United State, spring warblers were singing their songs and wearing bright colors. The sound of their songs would lead you right to them. But once fall came around, they lost their bright colors and rarely made any noise.

This contrast made it painfully obvious to me that my BirdNET-Go instance at home was probably missing many bird families in the fall whom were staying quiet. (Obviously not warblers, those generally don't visit a feeder)

Smart bird feeders are a product that have existed for a number of years. They help by offering visual identification of birds who visit a feeder. But I never seemed satisfied with their implementation. 

Commercial smart bird feeders usually:

- Need internet
- Require an ongoing subscription
- Restrict the owner to a single type of feed (although a few support different stations on the feeder)
- Distort the bird with a fish-eye lens
- Operate over wifi
- Lack fine tuning the video image

Like every other post here, I'm going to do it my way to cover the things I find important.

My smart feeder wishlist:

- Good image quality
- Accurate
- Capture multiple feeding stations
- Run without internet
- Notify me with birds of interest

## Setting Up The Eyes

Before I could get into the software side of things, I would need some kind of camera to actually _see_ the birds. There was _no way_ the wide-angle camera mounted above my deck was going to be able to resolve the details my bird feeders 15 feet away. I would need something a bit closer to the feeders.

Trying to make my life easy, I bought a wireless camera (Reolink Lumus Pro 4K) to stream my feeders. It had a high resolution, Reolink seemed to be favorable among Home Assistant users, and I was trying to avoid another permanent PoE run for a new camera. 

Going wireless (or at least Reolink) was a mistake. 

The wireless settings on the Reolink camera were _limited_. The iframes were far too infrequent, my shutter speed choices were limited (rolling shutter was so bad), and the entire stream was bitrate starved. I returned it after a few weeks.

![A Baltimore Oriole flying in front of the security camera](/assets/img/2026/12/baltimore-oriole.jpg)*Blown out highlights, blurry bird feathers, slow rolling shutter, and an unstable RTSP stream from the Reolink Camera.*

Instead, I brought out my networking tools and fished a new cable to install a PoE camera. Specifically the `EmpireTech IPC-T58IR-ZE-S3 1/1.8" CMOS 8MP IR 2.7mm–12mm Vari-focal Turret Network Camera`. I chose this because it had:

- A varifocal lens (didn't need the full PTZ) so I could properly frame my feeder setup during seasons
- _All_ of the manual options I could hope fore (framerate, bitrate, codec settings)
- A fair sized sensor to handle the morning light at the feeder

![A security camera mounted to a pole on a deck railing watching two bird feeders](/assets/img/2026/12/bird-feeder-camera-setup.jpg)*My security camera pointed directly at two of my bird feeders*

I mounted my camera by attaching a J Type wall bracket to an HDPE block (with silicone feet) clamped to my deck railing. It's easy to un-clamp and move, and the standoffs provide drainage between the HDPE block and the deck railing.

> Shout out to [chasem12345](https://github.com/chasem12345) and their [AWESOME implementation of an idea](https://github.com/chasem12345/BackyardBirding). They use one camera to detect where a bird has landed on their post of feeders, and command a second PTZ camera to zoom in on that spot to produce a _super high quality_ image for their AI detection. I didn't go this route, but I really want other people to know about it.


## Identifying What is Seen

With sufficient hardware set up, I had to figure out what tool I was going to use to identify what was in each frame.

### Frigate

[Frigate](https://frigate.video/) is what I use with my cameras to locally process different objects (like people, vehicles, or animals). One type of object that it _does_ detect are birds. It seemed like the Logical choice to try using Frigate to ID the birds at my feeder.

When I first started using Frigate to detect birds at my feeder, it wasn't doing very well. It would get _some_, but it would miss _so many_. I'm going to guess the dataset for birds on security cameras isn't terribly large. So any unique bird feeder setup won't have many examples in the dataset to train off of. 

I initially lowered my confidence threshold pretty far before Frigate would detect some of the birds (along with a large handful of false positives).

It took a few rounds of fine-tuning the models throughout the summer before I ended up with something I was happy with.

Right now, I have ~2,000 labeled bird examples at my feeders. I have a large number of training examples submitted because many birds visit my feeder _at the same time_ when it's busy. 

When I first started out, each event was lasting 2-3 seconds because the detection confidence would drop below the threshold and end. Normally, one could make a configuration change to ignore detections "disappearing". But since so many birds visit my feeder, it's _very possible_ for a bird to leave and then _different_ bird to appear in the same spot. If this happened, it could "steal" the detection event and I could miss a bird entirely. There might be some ways around this, but they can get pretty unwieldly when dealing with 1,000+ events each day.

In fact, I have a game where I like to see how many different backyard bird species I can get on my feeders at the same time within a 30 second window. In this record I hit 7! Here's a compressed clip from my camera of my record.

{% include video.html
  src="/assets/files/2026/12/bird-feeder-busy.mp4"
  poster="/assets/files/2026/12/bird-feeder-busy.jpg"
  controls=""
%}

*(1) Black-capped chickadee, (2) White-crowned sparrow, (3) White-breasted nuthatch, (4) Song sparrow, (5) House finch, (6) Tufted titmouse, (7) Northern cardinal.*

If I can keep a high enough confidence score on each bird during Frigate's _detection pipeline_, it will continue recording to the same event. The fewer events I have, the fewer times I need to run a detection pipeline.

However, Frigate was still lacking. All of the bird species would fall under a single filter. There wasn't an easy way to display trends, group birds together, or notify me when certain species visited. I had to find something _more_.

I recalled hearing about [mmcc-xx/WhosAtMyFeeder](https://github.com/mmcc-xx/WhosAtMyFeeder) a few years ago. It was a sidecar app to Frigate that would help identify the species of any bird detected by Frigate. But it was pretty lacking and hadn't been updated in years.

### Yet Another WhosAtMyFeeder (YA-WAMF)

This past summer, I learned of `Yet Another WhosAtMyFeeder`. It was relatively new, but had a promising foundation.

[Jellman86/YetAnother-WhosAtMyFeeder](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder), or YA-WAMF, has a self fulfilling name. It's another "Who's at my feeder" project.

The project defines itself as:

> YA-WAMF (Yet Another WhosAtMyFeeder) is an open-source, AI-powered bird-identification app for Frigate NVR that classifies birds at your feeder using local TensorFlow Lite models and shows them in a real-time dashboard.

_Perfect_. That sounded like everything I wanted.

![YetAnother-WhosAtMyFeeder dashboard showing the most recent species detected](/assets/img/2026/12/ya-wamf-explore.jpg)*YA-WAMF's explore tab showing the most recent species detected.*

Just like the original project, this one takes the bird events detected by Frigate and tries to identify the species. But this had a few tricks over the original project. Just to name my favorites:

1. Detection Models are easily swapped out to accommodate different hardware or accuracy requirements. (This overhead can be a drawback on weaker hardware)
2. Supports using CPU, Intel iGPU/NPU (OpenVINO), and NVIDIA GPU (CUDA) on compatible detector models.
3. It runs its analysis over multiple frames from the video clips and can detect multiple birds from each clip.
4. Ingests BirdNET-Go data into the same timeline to help cross-correlate detections.
5. Just like BirdNET-Go, starred detections get saved.
6. Native alert system.
7. Actively developed by someone who seems very passionate about this.

- Docs overview: https://github.com/Jellman86/YetAnother-WhosAtMyFeeder/blob/main/docs/index.md

It allows a user to select whichever model they feel is most appropriate for whatever hardware they want to throw at this. When I first started, I was using `RoPE ViT-B14`. It worked pretty well on my hardware, but it was frequently having trouble differentiating the differences between the Downy Woodpecker and Hairy Woodpecker on my camera setup seen below.

![Collage showing a Downy Woodpecker, Hairy Woodpecker, Hairy Woodpecker, and Red-bellied Woodpecker on the same suet cake feeder.](/assets/img/2026/12/suet-cake-collage.jpg)*(Left photo) Downy Woodpecker (smaller) facing a  Hairy Woodpecker (larger). <br>(Right photo) Hairy Woodpecker getting surprised by a Red-bellied Woodpecker.*

So I opted for the `EVA-02-Large` model, which has performed much better (but it is definitely more demanding). In fact, on my busiest days, my server was falling behind with a load peaking at 700% of my system's capacity! I'd go to bed and I'd still be waiting for it to process 400 clips! My poor computer just couldn't keep up with everything else I was running (like BirdNET-Go!). 

I used this as an excuse to update my old 8th Intel Nuc to a 14th gen. (I'm certain that if your camera is closer to the bird, you can get away with a lighter model). The new hardware blew my old one out of the water according to the benchmarking tool. So I continued using `EVA-02-Large`.

![Graph showing the performance improvement on bird detection models between an Intel NUC 8 (i7-8559U) and a ASUS NUC 15 Pro+ (Ultra 9)](/assets/img/2026/12/Mean-Latency-(ms)-Comparison-Grouped-by-Model.svg)*Bird model detection performance improved substantially between my Intel NUC 8 and my ASUS NUC 15 Pro+.* 

## Misclassifications

How often does YA-WAMF get everything right? Pretty often. 

YA-WAMF can "learn from my corrections". Which they say will "use your manual corrections to re-rank future predictions for the same camera and model." If you keep correcting its hairy woodpecker as a downy woodpecker, it will learn from those choices and do better in the future. 

Every manual species correction is logged with a timestamp in `speciesid.db` (`classification_feedback`). Looking at my last ~7 weeks of data (186 corrections across ~11,200 detections on `eva02_large_inat21`), my correction rate has been cut in half:

## TODO: Format table with CSS or some other table format to make it readable on blog post page. Columns and rows have no border right now. Look at previous blog posts for examples

| Window | Detections | Corrections | Corrections / Day | Correction Rate |
| --- | ---: | ---: | ---: | ---: |
| First 24 days (Oct 19 – Nov 11) | 6,137 | 125 | 5.4 | **2.04%** |
| Next 24 days (Nov 12 – Dec 5) | 5,092 | 52 | 2.1 | **1.02%** |
| Last 14 days (Nov 23 – Dec 6) | 2,840 | 29 | 2.1 | **1.02%** |

I'm correcting ~1% (2 detections) per day. The top two chronic misclassifications both dropped by ~40–50% over the month, while most remaining corrections are either classic lookalikes (Downy vs. Hairy Woodpecker) or newly arrived winter birds the model hasn't seen as much feedback on yet.

Honestly, that's pretty good.

> Looking back, I completely had forgotten that I had actually blocked a _large_ number of species in the very beginning. But I think most (or all?) of these are resolved now that proper range filtering is taking place in YA-WAMF. That wasn't really working when I first started the project earlier this year.

## Foraging Through Data

YA-WAMF has some really nice charts that help visualize recorded data from the cameras. One chart shows a larger view of the detections over time.

![YetAnother-WhosAtMyFeeder dashboard showing the species detected over time](/assets/img/2026/12/ya-wamf-captures-over-time.png)*YA-WAMF's detections over time.*

Another helps understand what hours (or days) the feeder is most busy. It can be further filtered by species.

![YetAnother-WhosAtMyFeeder dashboard showing a heatmap of when birds visit the feeder](/assets/img/2026/12/ya-wamf-feeder-heatmap.png)*A heatmap showing when the feeders are the busiest in the last 30 days.*

But the biggest boon was confirming my theory that there were _backyard birds_ who were still around, but I didn't notice because I didn't hear them on BirdNET-Go. Now they were seen.

In this visual, I am filtering bird detections from the last 30 days for birds that are _only seen_ and not heard. To my surprise, I've had 198 visits¹ from Tufted Titmice!

_¹A visit is a group of detections at the feeder with no more than 60 seconds between each detection._

![YetAnother-WhosAtMyFeeder dashboard showing birds that were only seen](/assets/img/2026/12/ya-wamf-seen.jpg)*YA-WAMF showing which birds were seen the most, but have no matching BirdNET-Go audio detection nearby.*

But when I look to see detections that were _both_ seen and heard, the Tufted Titmouse isn't even in the top 6! That is a bird who was clearly present but completely flying under my radar.

![YetAnother-WhosAtMyFeeder dashboard showing birds that were seen and heard](/assets/img/2026/12/ya-wamf-seen-and-heard.jpg)*YA-WAMF showing which bird detections were seen along with a matching BirdNET-Go audio detection nearby.*

## Acting on My Data with Home Assistant

How can I act on my new data?

I've built two useful integrations into Home Assistant involving my bird feeders. 

> Note that YA-WAMF has been introducing new features like bird feeder refill tracking and cataloging garden animals. Keep an eye on the project as it's continuing to grow.

### Notification to Bring Feeder Inside

The first is using a custom MobileNetV2 classification model to detect when my bird feeders are still outside, and to remind me to bring them in.

https://docs.frigate.video/configuration/custom_classification/state_classification/

### Cross-Confirmed Audio/Video detections

The second extends my BirdNET-Go sparkline card to show any birds that have been confirmed by my camera, and raise any species that have been _seen_ by my camera but _not_ heard.

> This section is going to be about building an extension from the Home Assistant and BirdNET-Go cards I built last year. If you don't have those integrated or set up, this probably won't be as useful to you. [Check out that post here](/blog/2025/05/backyard-bird-tracking-with-ai/).

I extend my BirdNET-Go sparkline card to show any birds that have been confirmed by my camera, and raise any species that have been _seen_ by my camera but _not_ heard.

When it's nonbreeding season, some birds don't make many sounds. Examples I've tracked include:

- Song sparrow
- Carolina wren
- Northern house wren
- Baltimore oriole

## Image


![Home Assistant dashboard cards showing bird detections and sightings](/assets/img/2026/12/bird-detections-and-sightings.png)*Cross-confirmed detections and sightings between BirdNET-Go and Yet Another WhosAtMyFeeder (YA-WAMF)*


![A birdbath sitting behind the bird feeder camera setup](/assets/img/2026/12/birdbath.jpg)*A birdbath with a powered fountain (for sound) is a great way to draw passing birds into the feeder setup.*

![A raccoon eating from a bird feeder in the middle of the night](/assets/img/2026/12/raccoon.jpg)*A raccoon finding something interesting in my bird feeder.*




![Collage of 20 different birds recorded by my bird feeder camera](/assets/img/2026/12/bird-feeder-collage.jpg)*Collage of bird species that my feeder camera has captured in the last few months* 

TODO: UPDATE ME

## Remove Metadata

```bash
exiftool -all= -overwrite_original -r .

exiftool -gpslatitude .
```

## Line Numbers

{% highlight bash linenos %}
exiftool -all= -overwrite_original -r .

exiftool -gpslatitude .
{% endhighlight %}

## Table

{: .table-post}
| Syntax      | Description | Test Text     |
| :---        |    :----:   |          ---: |
| Header      | Title       | Here's this   |
| Paragraph   | Text        | And more      |


## Overview

Below is an overview of the components in my bird feeder setup and how data flows between them. I'll dig into the pieces in more detail further down.

```mermaid
%%{init: {
  "themeVariables": {"edgeLabelBackground": "#ffffff"}
}}%%
graph TD
    accTitle: Bird Feeder Tracking System Overview
    accDescr: Architecture diagram showing how the feeder camera streams video to Frigate and audio to BirdNET-Go, how MQTT connects Frigate and BirdNET-Go to YA-WAMF for species identification and audio cross-referencing, and how Home Assistant displays the combined data and sends feeder reminders.

    Cam(["Feeder Camera"])
    Frigate["Frigate NVR<br/>Bird Detection & Feeder State"]
    BirdNET["BirdNET-Go<br/>Audio Species Detection"]
    MQTT[("MQTT Broker<br/>(Mosquitto)")]
    YAWAMF["YA-WAMF<br/>Species ID & Cross-Reference"]
    HA["Home Assistant<br/>Dashboard & Automations"]
    Alerts(["Phone Notifications"])

    Cam -->|"RTSP Video"| Frigate
    Cam -->|"RTSP Audio"| BirdNET

    Frigate -->|"Bird Events"| MQTT
    BirdNET -->|"Audio Detections"| MQTT

    MQTT -->|"Events & Audio"| YAWAMF
    Frigate -.->|"Snapshots & Clips"| YAWAMF

    YAWAMF -->|"Visits & Snapshots"| HA
    BirdNET -->|"Species Summary API"| HA
    Frigate -->|"Live Feed & Feeder State"| HA

    YAWAMF -->|"Bird Sighting Alerts"| Alerts
    HA -->|"Feeder Left Out Alerts"| Alerts

    style Cam fill:#f4ebf8,stroke:#9b26b6,stroke-width:2px,color:#000
    style Frigate fill:#e1f0fa,stroke:#1771b9,stroke-width:2px,color:#000
    style BirdNET fill:#dcf6f9,stroke:#09acc2,stroke-width:2px,color:#000
    style MQTT fill:#f5f5f5,stroke:#616161,stroke-width:2px,color:#000
    style YAWAMF fill:#e8f4eb,stroke:#1e7e22,stroke-width:2px,color:#000
    style HA fill:#feefe0,stroke:#e97b10,stroke-width:2px,color:#000
    style Alerts fill:#fff3cd,stroke:#d39e00,stroke-width:2px,color:#000
```

---

- **Feeder Camera**: An outdoor IP security camera pointed directly at my bird feeders. It streams `RTSP` video to Frigate and audio to BirdNET-Go.
- [Frigate](https://github.com/blakeblackshear/frigate): Runs local object detection on the camera stream to spot birds (and raccoons!) and publishes bird events over MQTT. It also runs custom state classification to track whether my bird feeder is `present` or `absent`.
- [BirdNET-Go](https://github.com/tphakala/birdnet-go): Listens to `RTSP` audio streams from my outdoor cameras (and [remote microphone](/blog/2026/09/birdnet-go-remote-mic/)) to identify bird species by sound. I [wrote about this setup last year](/blog/2025/05/backyard-bird-tracking-with-ai/).
- [Mosquitto (MQTT Broker)](https://github.com/eclipse-mosquitto/mosquitto): Acts as the message bus tying the services together. Frigate publishes bird events here and BirdNET-Go publishes live audio detections so YA-WAMF (and Home Assistant) can pick them up right away.
- [YetAnother-WhosAtMyFeeder (YA-WAMF)](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder): Listens for Frigate bird events over MQTT, pulls the snapshot from Frigate, runs a local AI model to identify the species, and cross-references those sightings with BirdNET-Go's audio detections. It also handles my bird sighting notifications natively.
- [Home Assistant](https://www.home-assistant.io/): Brings everything together on a single Birds dashboard with cross-referenced BirdNET-Go and YA-WAMF cards, my live feeder camera, and an automation (using Frigate's feeder state) to remind us if we left the feeder outside at night.

## Details

<!-- If an HTML tag has an attribute markdown="block", then the content of the tag is parsed as block level elements. -->
<!-- https://kramdown.gettalong.org/syntax.html#html-blocks -->
<details markdown="block">

<summary>[YAML] Example Configuration</summary>

```yaml
{% raw %}
template:
  - trigger:
      - platform: time_pattern
        # Let's be honest, we don't need to check often. 
        # But 5 minutes should be reactive enough if I need to correct an event date.
        minutes: "/5" 
{% endraw %}
```
</details>


## Home Assistant Sensors

Just like in my [previous BirdNET-Go post](/blog/2025/05/backyard-bird-tracking-with-ai/#home-assistant-sensors), I'm using [Home Assistant](https://www.home-assistant.io/) to pull in data from [YetAnother-WhosAtMyFeeder (YA-WAMF)](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder) and combine it with my existing BirdNET-Go sensors.

Unlike BirdNET-Go, I didn't need to build any custom `command_line` or `template` sensors in YAML this time around. YA-WAMF has its own Home Assistant integration (available through the [YetAnother-WhosAtMyFeeder repository](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder)) that brings in everything my dashboard needs:

- `sensor.ya_wamf_visits_today`: Total feeder visits since midnight in Home Assistant's local time zone. Its `species` attribute holds today's species list (up to the 30 busiest), with each species' `name`, `scientific_name`, `visits`, `captures`, and `last_seen` timestamp.
- `sensor.ya_wamf_last_bird_detected`: The most recently identified species, along with its confidence `score` and camera name.
- `sensor.ya_wamf_last_detection_time`: Timestamp of the most recent feeder sighting.
- `sensor.ya_wamf_bird_count_24h`: Rolling 24-hour bird count.
- `camera.ya_wamf_latest_bird_snapshot`: Cropped snapshot of the latest feeder visitor.

Since the integration queries YA-WAMF directly on a 30-second polling interval, today's species list stays in sync even if I delete or reclassify a false positive in the YA-WAMF web UI.

> Note: The `sensor.ya_wamf_visits_today` entity (with `last_seen` timestamps) requires YA-WAMF `v2.26.4` or newer (Home Assistant integration `v1.2.0+`). If you assign the YA-WAMF device to a Home Assistant area, newer versions of Home Assistant may prefix the entity ID with your area name (for example, `sensor.back_ya_wamf_visits_today`). If that happens, either rename its entity ID to `sensor.ya_wamf_visits_today` or update the card templates below to match.

### Recorder Notes

In my BirdNET-Go post, I excluded the summary sensors from Home Assistant's `recorder` so the large species list wouldn't bloat the database on every change. I also paired those sensors with `persisted_data` template sensors so my notification automations wouldn't lose track of `from_state` and `to_state` across a reboot.

You don't need either workaround for YA-WAMF. The integration already marks the `species` attribute on `sensor.ya_wamf_visits_today` as unrecorded inside Home Assistant. That means Home Assistant only records the lightweight visit count in its database, while the dashboard cards still read the full live `species` attribute. And since YA-WAMF handles my bird sighting notifications directly, nothing is watching `from_state` / `to_state` on it anyway.

## Home Assistant Cards

![Home Assistant dashboard cards showing bird detections and sightings](/assets/img/2026/12/bird-detections-and-sightings.png)*Cross-confirmed detections and sightings between BirdNET-Go and Yet Another WhosAtMyFeeder (YA-WAMF)*

Now that both YA-WAMF and BirdNET-Go are feeding data into Home Assistant, I updated my bird dashboard to cross-reference what's being _seen_ at the feeders with what's being _heard_ around the yard.

On the left is an updated version of my BirdNET-Go daily sparkline card. On the right is a "Latest Sightings" section with my feeder camera, the latest YA-WAMF snapshot and cross-referenced info, and a few basic YA-WAMF entities underneath.

### Card: Daily Species Summary With Sparklines (Cross-Referenced)

> Requires: The [native YA-WAMF integration](#home-assistant-sensors) (`sensor.ya_wamf_visits_today`) and [Sensor for Daily Species Summary (BirdNET-Go)](/blog/2025/05/backyard-bird-tracking-with-ai/#sensor-for-daily-species-summary)

This is an updated version of the [Daily Species Summary With Sparklines](/blog/2025/05/backyard-bird-tracking-with-ai/#card-daily-species-summary-with-sparklines) markdown card from my BirdNET-Go post. It still shows today's BirdNET-Go detections, eBird links, and the 14-bar sparklines from 6AM-6PM. The difference is that it now pulls in `sensor.ya_wamf_visits_today` to mix in the feeder sightings (filtering out `"Unknown Bird"` entries so unidentified captures don't skew the named species list).

At the top of the card, it checks if any species visited the feeder today without being heard by BirdNET-Go. If there are any, it lists them out under `🔇 Seen at Feeder, Not Heard Today:` along with their visit count and last seen time. If every species seen at the feeder was _also_ heard on BirdNET-Go, it shows a short confirmation line instead.

Inside the main BirdNET-Go table, any species that also showed up at the feeder today gets a `📸` icon next to its name. At the bottom, the footer shows the totals for both Audio Detections and Feeder Visits for the day.

<details markdown="block">

<summary>[Yaml] Home Assistant Card - Daily Summary with Sparklines (Cross-Referenced)</summary>

{% raw %}
```yaml
# version 1.0
type: markdown
content: |-
  {% if has_value('sensor.birdnet_daily_summary') %}
  {% set species_data = state_attr('sensor.birdnet_daily_summary', 'species_list') %}
  {%- set feeder_data = (state_attr('sensor.ya_wamf_visits_today', 'species') or []) | rejectattr('name', 'eq', 'Unknown Bird') | list -%}
  {%- set seen_names = feeder_data | map(attribute='name') | map('lower') | list -%}
  {% if species_data and species_data | count > 0 %}
  {%- set heard_names = species_data | map(attribute='common_name') | map('lower') | list -%}
  {%- set ns = namespace(silent=[]) -%}
  {%- for f_bird in feeder_data -%}
    {%- if (f_bird.name | lower) not in heard_names -%}
      {%- set ns.silent = ns.silent + [f_bird] -%}
    {%- endif -%}
  {%- endfor -%}
  {%- if ns.silent | count > 0 -%}
  **🔇 Seen at Feeder, Not Heard Today:**
  {% for b in ns.silent %}
  {%- set seen_dt = as_datetime(b.last_seen, none) -%}
  - {{ b.name }} ({{ b.visits }} {{ 'visit' if b.visits == 1 else 'visits' }}{% if seen_dt != none %}, last seen {{ seen_dt | as_local | as_timestamp | timestamp_custom('%H:%M', true) }}{% endif %})
  {% endfor %}
  ---
  {% elif feeder_data | count > 0 -%}
  ✅ **All {{ feeder_data | count }} feeder species seen today were also heard on BirdNET-Go.**

  ---
  {% endif -%}
  Last Heard | Species | Count | Sparkline (6AM-6PM)
  :-- | :-- | :-- | --
  {% for bird in species_data | sort(attribute='latest_heard', reverse=true) | sort(attribute='count', reverse=true) %}
  {#- Basic Info -#}
  {%- set time = bird.get('latest_heard', '00:00:00') -%}
  {%- set name = bird.get('common_name', 'Unknown') -%}
  {%- set count = bird.get('count', 0) -%}
  {%- set species_code = bird.get('species_code', '') -%}
  {%- set ebird_url = "https://ebird.org/species/" ~ species_code -%}
  {%- set badge = ' 📸' if (name | lower in seen_names) else '' -%}
  {#--- Sparkline Calculation (Full Day Aggregated - 14 slots) ---#}
  {%- set hourly = bird.hourly_counts -%}
  {%- set sparkline_str = "N/A" -%} {#- Default value -#}
  {%- if hourly is defined and hourly is iterable and hourly | count == 24 -%}
    {#- Aggregate counts: [0-6], 6..18, [18-24] (14 slots total, safe concatenation) -#}
    {%- set early_sum = hourly[0:6] | sum -%}
    {%- set middle_part = hourly[6:18] -%}
    {%- set late_sum = hourly[18:24] | sum -%}
    {%- set aggregated_counts = [early_sum] + middle_part + [late_sum] -%}

    {# Check if list has expected count before finding max #}
    {%- if aggregated_counts | count == 14 -%}
      {#- Find Max for Scaling -#}
      {%- set max_val = aggregated_counts | max -%}

      {#- Define Sparkline Characters (7 levels, U+2581 to U+2587) -#}
      {%- set spark_chars = ['▁', '▂', '▃', '▄', '▅', '▆', '▇'] -%}
      {%- set sparkline = namespace(text="") -%}

      {%- for v in aggregated_counts -%}
        {#- Map value to character index (0-6), scale factor 7, max index 6 -#}
        {%- set char_index = ([0, (v * 7 / max_val)|int , 6] | sort)[1] if max_val > 0 else 0 -%}
        {#- Append character -#}
        {%- set sparkline.text = sparkline.text ~ spark_chars[char_index] -%}
      {%- endfor -%}
      {%- set sparkline_str = sparkline.text -%}
    {%- else -%}
      {%- set sparkline_str = "?" * 12 -%}
    {%- endif -%}
  {%- endif -%}
  {#--- End Sparkline Calculation ---#}

  {#- Output Row -#}
  {{ today_at(time) | as_timestamp | timestamp_custom('%H:%M', true) }} | {% if species_code | length >= 1 and species_code | length <= 7 %}[{{ name }}]({{ ebird_url }}){% else %}{{ name }}{% endif %}{{ badge }} | {{ count }} | {{ sparkline_str }}
  {% endfor %}

  ---
  {{ species_data | sum(attribute='count') | int }} Audio Detections ({{ species_data | count }} Species)
  {%- if feeder_data | count > 0 %}
  {{ feeder_data | sum(attribute='visits') | int }} Feeder Visits ({{ feeder_data | count }} Species 📸)
  {%- endif %}
  {% else %}
  No bird species data available or list is empty.
  {% endif %}
  {% else %}
  BirdNET-Go API is not available.
  {% endif %}
```
{% endraw %}

</details>

### Card: Latest Sightings

> Requires: The [native YA-WAMF integration](#home-assistant-sensors) and both [BirdNET-Go sensors](/blog/2025/05/backyard-bird-tracking-with-ai/#home-assistant-sensors) (`sensor.birdnet_daily_summary` and `sensor.birdnet_species_summary`)

Next to the sparkline card, I have a "Latest Sightings" section on my dashboard that puts all of the feeder cards together in one spot. It's built as a `grid` section in Home Assistant's Sections view and includes a few pieces.

First, on the left half under the **Latest Sightings** heading is a `picture-entity` card for `camera.bird_cam_1`. This gives me a quick live look at the feeders right next to the most recent sighting. You'll want to swap `camera.bird_cam_1` out for your own camera entity (or remove that card altogether if you only want the snapshot stack).

Next to it on the right half is a `vertical-stack` that pairs YA-WAMF's cropped bird snapshot (`camera.ya_wamf_latest_bird_snapshot`) with a markdown card underneath. Tapping the snapshot opens the standard `more-info` dialog if I want a closer look.

The markdown card grabs the species and timestamp from `sensor.ya_wamf_last_bird_detected` and `sensor.ya_wamf_last_detection_time`. It then checks that species against `sensor.ya_wamf_visits_today` and both BirdNET-Go sensors. If it finds a matching `species_code` in `sensor.birdnet_species_summary`, it turns the bird's name into an eBird link. It also shows YA-WAMF's confidence score, how long ago the bird visited, and how many times that species has visited today.

Underneath that, it checks BirdNET-Go to see if the bird in the photo has been heard too. Depending on what it finds, it shows one of three things:

- `🔊 Heard Today` with the detection count and last heard time
- `🔇 Silent Visitor Today` if BirdNET-Go has heard it before, just not today (along with when it was last heard)
- `🔇 Visual-Only Species` if BirdNET-Go has _never_ detected that species

Before the first bird visits in the morning, the card switches over to show `🌙 No feeder visits yet today.` along with the previous visitor. That way it doesn't sit there looking broken or stale.

Last, right below the cameras is a **Who's At My Feeder?** heading with a simple `entities` card. It shows the basic native YA-WAMF sensors (`sensor.ya_wamf_bird_count_24h`, `sensor.ya_wamf_last_bird_detected`, and `sensor.ya_wamf_last_detection_time`) for a quick look at the rolling 24-hour count and last detection time.

> Note: Since this YAML is a full `type: grid` section from a Home Assistant Sections view, you can paste it into a section using `Edit section > Edit in YAML`. If you're using a Masonry view, you can pull out the individual `vertical-stack` and `entities` cards instead.

<details markdown="block">

<summary>[Yaml] Home Assistant Section - Latest Sightings &amp; Who's At My Feeder</summary>

{% raw %}
```yaml
# version 1.0
type: grid
cards:
  - type: heading
    heading: Latest Sightings
    heading_style: title
    icon: mdi:home-sound-in
  - show_state: false
    show_name: false
    camera_view: auto
    fit_mode: cover
    type: picture-entity
    entity: camera.bird_cam_1
    camera_image: camera.ya_wamf_latest_bird_snapshot
    show_entity_picture: false
    name:
      type: entity
    grid_options:
      columns: 6
      rows: auto
    aspect_ratio: '14:9'
  - type: vertical-stack
    cards:
      - type: picture-entity
        entity: camera.ya_wamf_latest_bird_snapshot
        name: Latest Feeder Visitor
        show_state: false
        show_name: false
        tap_action:
          action: more-info
      - type: markdown
        content: |-
          {%- set entity_bird = 'sensor.ya_wamf_last_bird_detected' -%} {%- set entity_time = 'sensor.ya_wamf_last_detection_time' -%}
          {%- set seen_bird = states(entity_bird) -%} {%- set seen_time = states(entity_time) -%} {%- set seen_conf = state_attr(entity_bird, 'score') -%}
          {%- if seen_bird not in ['unknown', 'unavailable', 'None', 'none', ''] -%}
            {%- set seen_dt = as_datetime(seen_time, none) -%}
            {%- set seen_str = relative_time(seen_dt) ~ ' ago' if seen_dt != none else seen_time -%}
            {%- set seen_today = seen_dt != none and (seen_dt | as_local).date() == now().date() -%}

            {%- set daily_list = state_attr('sensor.birdnet_daily_summary', 'species_list') or [] -%}
            {%- set overall_list = state_attr('sensor.birdnet_species_summary', 'species_list') or [] -%}
            {%- set feeder_list = state_attr('sensor.ya_wamf_visits_today', 'species') or [] -%}

            {%- set daily_match = daily_list | selectattr('common_name', 'match', '(?i)^' ~ seen_bird ~ '$') | list -%}
            {%- set overall_match = overall_list | selectattr('common_name', 'match', '(?i)^' ~ seen_bird ~ '$') | list -%}
            {%- set feeder_match = feeder_list | selectattr('name', 'match', '(?i)^' ~ seen_bird ~ '$') | list -%}

            {%- set code = overall_match[0].get('species_code', '') if overall_match else '' -%}
            {%- set title = '[' ~ seen_bird ~ '](https://ebird.org/species/' ~ code ~ ')' if (code | length >= 1 and code | length <= 7) else seen_bird -%}

            {%- set conf_num = seen_conf | float(0) -%}
            {%- set conf_pct = (conf_num * 100) | round(0) if conf_num <= 1.0 else conf_num | round(0) -%}

            {%- if seen_today -%}
              {%- set species_visits = feeder_match[0].get('visits', 1) if feeder_match else 1 -%}
              {%- if daily_match | count > 0 -%}
                {%- set b = daily_match[0] -%}
                {%- set heard_t = today_at(b.latest_heard) if ':' in (b.latest_heard | string) and 'T' not in (b.latest_heard | string) else as_datetime(b.latest_heard, none) -%}
                {%- set audio_line = '🔊 **Heard Today:** ' ~ b.count ~ ' times (last heard at ' ~ (heard_t | as_timestamp | timestamp_custom('%H:%M', true) if heard_t != none else b.latest_heard) ~ ')' -%}
              {%- elif overall_match | count > 0 -%}
                {%- set last_heard_dt = as_datetime(overall_match[0].last_heard, none) -%}
                {%- set audio_line = '🔇 **Silent Visitor Today:** Not heard today on BirdNET-Go (last heard ' ~ (relative_time(last_heard_dt) if last_heard_dt != none else overall_match[0].last_heard) ~ ' ago)' -%}
              {%- else -%}
                {%- set audio_line = '🔇 **Visual-Only Species:** Seen at the feeder, but *never* detected by BirdNET-Go' -%}
              {%- endif -%}
          ### {{ title }}{% if conf_num > 0 %} ({{ conf_pct }}%){% endif %}
          📸 **Seen at Feeder:** {{ seen_str }} ({{ species_visits }} {{ 'visit' if species_visits == 1 else 'visits' }} today)<br>{{ audio_line }}
            {%- else -%}
              {%- if daily_match | count > 0 -%}
                {%- set b = daily_match[0] -%}
                {%- set heard_t = today_at(b.latest_heard) if ':' in (b.latest_heard | string) and 'T' not in (b.latest_heard | string) else as_datetime(b.latest_heard, none) -%}
                {%- set audio_line = '🔊 **Heard Today:** ' ~ b.count ~ ' times (last heard at ' ~ (heard_t | as_timestamp | timestamp_custom('%H:%M', true) if heard_t != none else b.latest_heard) ~ ')' -%}
              {%- elif overall_match | count > 0 -%}
                {%- set last_heard_dt = as_datetime(overall_match[0].last_heard, none) -%}
                {%- set audio_line = '🔊 **Last Heard on BirdNET-Go:** ' ~ (relative_time(last_heard_dt) ~ ' ago' if last_heard_dt != none else overall_match[0].last_heard) -%}
              {%- else -%}
                {%- set audio_line = '🔇 **Visual-Only Species:** Never detected by BirdNET-Go' -%}
              {%- endif -%}
          ### {{ title }}{% if conf_num > 0 %} ({{ conf_pct }}%){% endif %}
          🌙 **No feeder visits yet today.**<br>📸 **Previous Visitor:** {{ seen_str }}<br>{{ audio_line }}
            {%- endif -%}
          {%- else -%} No recent feeder detections. {%- endif -%}
    grid_options:
      columns: 6
  - type: heading
    icon: mdi:greenhouse
    heading: Who's At My Feeder?
    heading_style: title
  - type: entities
    entities:
      - entity: sensor.ya_wamf_bird_count_24h
      - entity: sensor.ya_wamf_last_bird_detected
      - entity: sensor.ya_wamf_last_detection_time
```
{% endraw %}

</details>

## Notifications

Unlike my [BirdNET-Go post](/blog/2025/05/backyard-bird-tracking-with-ai/#notifications), I didn't end up writing any Home Assistant automations for bird detection notifications this time around. YA-WAMF already handles notifications well on its own. It has built-in species filtering, confidence thresholds, and snapshots, so I didn't see much reason to rebuild that in Home Assistant.

I _do_ have one bird feeder automation in Home Assistant though. It's all about keeping raccoons away.

### Notify When the Bird Feeder Is Missing or Left Out

If we leave our bird feeder outside overnight, raccoons will find it and make a mess of things. Because of that, we bring the feeder inside at night and hang it back out in the morning. The problem is that it's _really_ easy to forget to bring it in after dark, or forget to put it back out the next morning.

> I also have an automation that detects when a racocoon is present. It will turn the lights on and leave a persistant chip on my Home Assistant dashboard until I acknoledge it. That allows me to review and remove whatever the raccoons were going after. So far I haven't seen any in a few months since I started removing the bird feeders overnight.



Since `camera.bird_cam_1` is already pointed right at the feeders and running through [Frigate](https://frigate.video/), I used Frigate's **Custom State Classification** feature to keep track of whether the feeder is out there.

Frigate's normal object detection looks for moving things like birds, people, or raccoons. Custom state classification works differently. You pick a fixed crop on your camera frame and train a small local model to recognize the _state_ of that spot. People use it for things like checking if a garage door is open or closed, or if trash bins are at the curb. In my case, I cropped the area where the feeder hangs and trained it on two states: `present` and `absent`.

Setting it up is pretty straightforward. You define the crop region in Frigate, label a bunch of `present` and `absent` example images right in the Frigate UI, and let it train the model locally. Once it's running, the Frigate integration in Home Assistant automatically creates a sensor for it. Mine showed up as `sensor.bird_cam_1_backyard_bird_feeder_classification`.

From there, I wrote a single Home Assistant automation to handle both reminders.

Here's what triggers a notification:

- When the sun dips below `-3°` elevation at night, if we're home (`input_boolean.home_occupied` is `on`) and the feeder is still `present`, it grabs a snapshot from `camera.bird_cam_1` and sends a reminder to bring it inside.
- If we weren't home when the sun went down, it checks again when `input_boolean.home_occupied` flips from `off` to `on` (as long as the sun is still below `-3°` and the feeder is `present`).
- At `07:55` in the morning, if we're home and the feeder is _not_ `present`, it sends a snapshot reminding us to hang it back out.

Once we move the feeder, the automation also cleans up after itself. When `sensor.bird_cam_1_backyard_bird_feeder_classification` flips from `present` to `absent` (or the other way around) and holds for ~2 minutes, it sends a `clear_notification` message with the matching `tag`. That dismisses the alert from our phones automatically. The 2-minute delay keeps brief classification flickers from clearing the notification early.

> The whole automation is gated behind an `input_boolean.mobile_notifications` toggle that I use as a master switch for alerts. In my personal setup, the nighttime branch also runs a QuickBars script to pop `camera.bird_cam_1` up on our TV. I've removed that part from the YAML below since it's specific to my setup.
>
> If you're adapting this, swap out `camera.bird_cam_1`, `sensor.bird_cam_1_backyard_bird_feeder_classification`, and `notify.family` for your own entities (and remove `input_boolean.home_occupied` or `input_boolean.mobile_notifications` if you don't use those). You'll also need `/config/www/tmp/` to exist so `camera.snapshot` has somewhere to save the image.

<details markdown="block">

<summary>[Yaml] Home Assistant Automation - Notify Bird Feeder Missing or Left Out</summary>

<a href="https://my.home-assistant.io/redirect/automations/" target="_blank" rel="noreferrer noopener"><img src="https://my.home-assistant.io/badges/automations.svg" alt="Open your Home Assistant instance and show your automations." style="margin-left: unset"/></a> <!-- https://my.home-assistant.io/create-link/ -->

{% raw %}
```yaml
# Automation
# version 1.0
alias: Notify backyard bird feeder missing or left out
description: Notify us when the backyard bird feeder is missing or has been left outside at night.
triggers:
  - trigger: numeric_state
    entity_id: sun.sun
    attribute: elevation
    below: -3
    alias: Sun dips below -3
    id: night-time-trigger
  - trigger: time
    at: "07:55:05"
    id: day-time-trigger
  - trigger: state
    entity_id:
      - input_boolean.home_occupied
    from: "off"
    to: "on"
    id: home-occupied-trigger
  - trigger: state
    entity_id:
      - sensor.bird_cam_1_backyard_bird_feeder_classification
    from:
      - present
    to:
      - absent
    for:
      hours: 0
      minutes: 2
      seconds: 5
    id: feeder-removed
  - trigger: state
    entity_id:
      - sensor.bird_cam_1_backyard_bird_feeder_classification
    from:
      - absent
    to:
      - present
    for:
      hours: 0
      minutes: 2
      seconds: 5
    id: feeder-added
conditions:
  - condition: state
    entity_id: input_boolean.mobile_notifications
    state: "on"
actions:
  - choose:
      - conditions:
          - condition: trigger
            id:
              - day-time-trigger
          - condition: state
            entity_id: input_boolean.home_occupied
            state: "on"
          - condition: not
            conditions:
              - condition: state
                entity_id: sensor.bird_cam_1_backyard_bird_feeder_classification
                state:
                  - present
        sequence:
          - parallel:
              - alias: Send Notifications
                sequence:
                  - action: camera.snapshot
                    target:
                      entity_id: camera.bird_cam_1
                    data:
                      filename: /config/www/tmp/snapshot_camera_proxy_bird_cam_1.jpg
                  - delay:
                      hours: 0
                      minutes: 0
                      seconds: 1
                      milliseconds: 0
                  - action: notify.family
                    data:
                      title: 🌽 Backyard bird feeder missing!
                      message: The backyard bird feeder is missing. Put it out?
                      data:
                        notification_icon: mdi:bird
                        group: bird-alert
                        channel: bird-alert
                        tag: bird-feeder-not-present-alert
                        image: /local/tmp/snapshot_camera_proxy_bird_cam_1.jpg
                        ttl: 0
                        priority: high
                        push:
                          interruption-level: time-sensitive
      - conditions:
          - condition: trigger
            id:
              - night-time-trigger
          - condition: state
            entity_id: input_boolean.home_occupied
            state: "on"
          - condition: state
            entity_id: sensor.bird_cam_1_backyard_bird_feeder_classification
            state:
              - present
        sequence:
          - parallel:
              - alias: Send Notifications
                sequence:
                  - action: camera.snapshot
                    target:
                      entity_id: camera.bird_cam_1
                    data:
                      filename: /config/www/tmp/snapshot_camera_proxy_bird_cam_1.jpg
                  - delay:
                      hours: 0
                      minutes: 0
                      seconds: 1
                      milliseconds: 0
                  - action: notify.family
                    data:
                      title: 🌽 Backyard bird feeder left out
                      message: The backyard bird feeder has been left out. Bring it in?
                      data:
                        notification_icon: mdi:bird
                        group: bird-alert
                        channel: bird-alert
                        tag: bird-feeder-not-inside-alert
                        image: /local/tmp/snapshot_camera_proxy_bird_cam_1.jpg
                        ttl: 0
                        priority: high
                        push:
                          interruption-level: time-sensitive
      - conditions:
          - condition: trigger
            id:
              - home-occupied-trigger
          - condition: sun.elevation
            options:
              threshold:
                type: below
                value:
                  active_choice: number
                  number: -3
          - condition: state
            entity_id: sensor.bird_cam_1_backyard_bird_feeder_classification
            state:
              - present
        sequence:
          - parallel:
              - alias: Send Notifications
                sequence:
                  - action: camera.snapshot
                    target:
                      entity_id: camera.bird_cam_1
                    data:
                      filename: /config/www/tmp/snapshot_camera_proxy_bird_cam_1.jpg
                  - delay:
                      hours: 0
                      minutes: 0
                      seconds: 1
                      milliseconds: 0
                  - action: notify.family
                    data:
                      title: 🌽 Backyard bird feeder left out
                      message: The backyard bird feeder has been left out. Bring it in?
                      data:
                        notification_icon: mdi:bird
                        group: bird-alert
                        channel: bird-alert
                        tag: bird-feeder-not-inside-alert
                        image: /local/tmp/snapshot_camera_proxy_bird_cam_1.jpg
                        ttl: 0
                        priority: high
                        push:
                          interruption-level: time-sensitive
      - conditions:
          - condition: trigger
            id:
              - feeder-removed
        sequence:
          - action: notify.family
            data:
              message: clear_notification
              data:
                group: bird-alert
                channel: bird-alert
                tag: bird-feeder-not-inside-alert
                ttl: 0
                priority: high
                push:
                  interruption-level: time-sensitive
      - conditions:
          - condition: trigger
            id:
              - feeder-added
        sequence:
          - action: notify.family
            data:
              message: clear_notification
              data:
                group: bird-alert
                channel: bird-alert
                tag: bird-feeder-not-present-alert
                ttl: 0
                priority: high
                push:
                  interruption-level: time-sensitive
mode: single
```
{% endraw %}

</details>

## Conclusion

Not every bird makes calls year-round. This allows me to be aware what birds are at my feeder so I can ajust and put ou the appropriate food throughout the year.
