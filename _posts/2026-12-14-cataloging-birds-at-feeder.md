---
layout: post
title: 'Cataloging Birds at My Feeders with a Security Camera and Local AI'
date: '2026-12-14 20:48'
#updated: '2026-12-14 20:48'
comments: true
image:
  path: /assets/img/2026/12/bird-feeder-collage.webp
  height: 1080
  width: 1440
alt: Collage of different bird species that my bird feeder camera has captured in the last few months. (Left to right) (Row 1) European Starling, American Robin, Northern House Wren, Carolina Wren, Song Sparrow, House Sparrow. (Row 2) Black-capped Chickadee, Northern Cardinal, Ruby-throated Hummingbird, Blue Jay, Dark-eyed Junco, Red-winged Blackbird. (Row 3) Baltimore Oriole, American Goldfinch, White-breasted Nuthatch, House Finch, Cooper's Hawk, White-crowned Sparrow. (Row 4) Mourning Dove, Tufted Titmouse, Downy Woodpecker, Hairy Woodpecker, Red-bellied Woodpecker, White-throated Sparrow.
published: true
tag: "large project"
description: "Using a security camera, Frigate, and YA-WAMF to identify the birds seen at my feeders and compare them with what BirdNET-Go hears."
amp:
  - video
---

I always hear stories about how developers eventually hit a point in their career where they decide to run their own homestead, turn their garage into a woodworking shop, or rebuild an engine. It probably has something to do with using your hands and how Patch Tuesday won't suddenly deprecate your chisel. My arc has completely aligned me with birding.

For me it's about noticing and appreciating the abundance and diversity of the things around me. This could apply to trees, plants, or bugs. But for me it was birds. Each species has its own specific traits, variations in plumage, seasonal behavioral changes, songs, and more. 

To become more in tune with these observations, I focused on the sound that birds made last year when I started using [BirdNET-Go](https://github.com/tphakala/birdnet-go). That project takes the audio from my security cameras and runs realtime species detections on it. These detections are recorded and saved, and it sometimes sends me an alert when it hears a species I'm interested in.

- [{{ '/blog/2025/05/backyard-bird-tracking-with-ai' | absolute_url }}](/blog/2025/05/backyard-bird-tracking-with-ai)

But BirdNET-Go only covers _part_ of an observation. Sometimes birds stay quiet. Especially during their nonbreeding season. Instead, one needs to rely on sight to find them. 

BirdNET-Go is my ears at home, but I wanted something to be my eyes. 👀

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

## The Eyes Have It

At the time of writing, I have had the privilege to observe _and photograph_ 194 different bird species! [My gallery can be viewed here](/birds).

I've been slowly building up different skills for listening to and spotting birds. In the United States, spring warblers sing their songs and wear bright colors. The sound of their songs leads you right to them. But once fall comes around, they lose their bright colors and rarely make any noise.

This contrast made it painfully obvious to me that my BirdNET-Go instance at home was probably missing birds in the fall who were staying quiet. I needed to find some eyes (except warblers aren't known to visit feeders).

Smart bird feeders are a product that have existed for a number of years. They help by offering visual identification of birds who visit a feeder. But I never seemed satisfied with their implementation. Commercial smart bird feeders usually:

- Need internet
- Require an ongoing subscription
- Restrict the owner to a single type of feed (although a few support different stations on the feeder)
- Distort the bird with a fish-eye lens
- Operate over wifi
- Lack fine-tuning for video quality

Like every other post here, I'm going to do it my way to cover the things I find important. My smart feeder wishlist:

- Good image quality
- Accurate detections
- Capture multiple feeding stations
- Function without internet
- Notify me with birds of interest

## Setting Up The Eyes

Before I could get into the software side of things, I would need some kind of camera to actually _see_ the birds. There was _no way_ the wide-angle camera mounted above my deck was going to be able to resolve the details of the feathers on a bird 15 feet away. I would need something placed a bit closer to the feeders.

Trying to make my life easy, I bought a wireless camera (Reolink Lumus Pro 4K) to stream my feeders. It had a high resolution, Reolink seemed to be favorable among Home Assistant users, and I was trying to avoid another permanent PoE run for a new camera. 

Going wireless (or at least Reolink) was a mistake. 

The wireless settings on the Reolink camera were _limited_. The I-frames were far too infrequent, my shutter speed choices were restrained (rolling shutter was so bad), and the entire stream was bitrate-starved. I returned it after a few weeks.

![A Baltimore Oriole flying in front of the security camera](/assets/img/2026/12/baltimore-oriole.webp)*An out-of-focus Baltimore Oriole with blown out highlights, blurry bird feathers, slow rolling shutter, and an unstable RTSP stream from the Reolink camera.*

Instead, I brought out my networking tools and fished a new cable to install a PoE camera. Specifically the `EmpireTech IPC-T58IR-ZE-S3 1/1.8" CMOS 8MP IR 2.7mm–12mm Vari-focal Turret Network Camera`. I chose this because it had:

- A varifocal lens (didn't need the full PTZ) so I could properly frame my feeder setup after changes
- _All_ of the manual options I could hope for (framerate, bitrate, codec settings)
- A fair-sized sensor to handle the early morning light at the feeder

![A security camera mounted to a pole on a deck railing watching two bird feeders](/assets/img/2026/12/bird-feeder-camera-setup.webp)*My security camera pointed directly at two of my bird feeders*

I mounted my camera by attaching a J Type wall bracket to an HDPE block (with silicone feet) clamped to my deck railing. It's easy to unclamp and move, and the standoffs provide drainage between the HDPE block and the deck railing.

![A birdbath sitting behind the bird feeder camera setup](/assets/img/2026/12/birdbath.webp)*A birdbath with a powered fountain (for sound) is a great way to draw passing birds into the feeder setup.*

> Shout out to [chasem12345](https://github.com/chasem12345) and their [AWESOME implementation of an idea](https://github.com/chasem12345/BackyardBirding). They use one camera to detect where a bird has landed on their array of feeders, and command a second PTZ camera to zoom in on that spot to produce a _super high quality_ image for their AI detection. I didn't go this route, but I really want other people to know about it.

## Identifying What is Seen

With sufficient hardware ready, I had to figure out what tool I was going to use to identify what bird was in each frame.

### Frigate

[Frigate](https://frigate.video/) is what I use with my cameras to locally detect and process different objects (like people, vehicles, or animals). One type of object that it _does_ detect is birds.

When I first started using Frigate to detect birds at my feeder, it wasn't doing very well. It would get _some_, but it would miss _so many_. I'm going to guess the dataset for birds on security cameras isn't terribly large. So any unique bird feeder setup won't have many examples in the dataset to train off of. 

I initially lowered my confidence threshold pretty far before Frigate would detect some of the birds (along with a large handful of false positives).

It took a few rounds of fine-tuning the models throughout the summer ([using Frigate+](https://frigate.video/plus/)) before I ended up with something I was happy with.

Right now, I have ~2,000 labeled bird examples at my feeders. I have a large number of training examples submitted because many birds visit my feeder _at the same time_ when it's busy. 

When I first started out, each event was lasting 2-3 seconds because the detection confidence would drop below the threshold and end. Normally, one could make a configuration change to ignore detections "disappearing". But since so many birds visit my feeder, it's _very possible_ for a bird to leave and then a _different_ bird to appear in the same spot. If this happened, it could "steal" the detection event and I could miss a bird entirely. There might be some ways around this, but they can get pretty unwieldy when dealing with 1,000+ events each day.

In fact, I have a game where I like to see how many different backyard bird species I can get to visit my feeders within a 30-second window. In this record I hit 7! Here's the compressed clip from my camera.

{% include video.html
  src="/assets/files/2026/12/bird-feeder-busy.mp4"
  poster="/assets/files/2026/12/bird-feeder-busy.jpg"
  controls=""
%}

*(1) Black-capped Chickadee, (2) White-crowned Sparrow, (3) White-breasted Nuthatch, (4) Song Sparrow, (5) House Finch, (6) Tufted Titmouse, (7) Northern Cardinal.*

If I can keep a high enough confidence score on each bird during Frigate's _detection pipeline_, it will continue recording to the same event. The fewer events Frigate creates, the fewer times the downstream species identification pipeline has to run.

However, Frigate was still lacking. All of the bird species were difficult to filter through in the UI. There wasn't an easy way to display trends, group birds together, or notify me when certain species visited. I had to find something _more_.

I recalled hearing about [mmcc-xx/WhosAtMyFeeder](https://github.com/mmcc-xx/WhosAtMyFeeder) a few years ago. It was a sidecar app to Frigate that would help identify the species of any bird detected by Frigate. But it was pretty lacking and hadn't been updated in years.

### Yet Another WhosAtMyFeeder (YA-WAMF)

This past summer, I learned of `Yet Another WhosAtMyFeeder`. It was relatively new, but had a promising foundation.

[Jellman86/YetAnother-WhosAtMyFeeder](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder), or YA-WAMF, has a self-explanatory name. It's _another_ "Who's at my feeder" project.

The project defines itself as:

> "an open-source, AI-powered bird-identification app for Frigate NVR that classifies birds at your feeder using local TensorFlow Lite models and shows them in a real-time dashboard."

_Perfect_. That looked like everything I wanted.

![YetAnother-WhosAtMyFeeder dashboard showing the most recent species detected](/assets/img/2026/12/ya-wamf-explore.webp)*YA-WAMF's Explore page showing the most recent species detected at my feeders.*

Just like the original project, YA-WAMF takes the bird events detected by Frigate and tries to identify the species. But this has a few tricks over the original project. Just to name my favorites:

1. Detection models are easily swapped out to accommodate different hardware or accuracy requirements. (Heavier models can be a drawback on weaker hardware)
2. Supports using CPU, Intel iGPU/NPU (OpenVINO), and NVIDIA GPU (CUDA) on compatible detector models.
3. It runs its analysis over multiple frames from the video clips and can detect multiple birds from each clip.
4. Ingests BirdNET-Go data into the same timeline to help cross-correlate detections.
5. Just like BirdNET-Go, starred detections get saved.
6. Native alert system.
7. Actively developed by someone who seems very passionate about this.

[YA-WAMF Docs overview](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder/blob/main/docs/index.md)

It allows a user to select whichever model they feel is most appropriate for whatever hardware they want to throw at this. When I first started, I was using `RoPE ViT-B14`. It worked pretty well on my hardware, but it was frequently having trouble differentiating between the **Downy Woodpecker** and **Hairy Woodpecker** on my camera setup seen below.

![Collage showing a Downy Woodpecker, Hairy Woodpecker, Hairy Woodpecker, and Red-bellied Woodpecker on the same suet cake feeder.](/assets/img/2026/12/suet-cake-collage.webp)*(Left photo) Downy Woodpecker (smaller) facing a Hairy Woodpecker (larger). <br>(Right photo) Hairy Woodpecker getting surprised by a Red-bellied Woodpecker.*

So I opted for the `EVA-02-Large` model, which has performed much better (but it is definitely more demanding). In fact, on my busiest days, my server was falling behind with CPU usage peaking at 700% (7 of 8 threads pegged)! I'd go to bed and I'd still be waiting for it to process 400 clips! My poor computer just couldn't keep up with everything else I was running (like BirdNET-Go). 

I used this as an excuse to update my old 8th gen Intel NUC to a Core Ultra Series 2 (15th gen) ASUS NUC. I'm certain that if your camera is closer to the bird, you can get away with a lighter model, but I had loftier goals. The new hardware blew my old setup out of the water according to the benchmarking tool. So I continued using `EVA-02-Large`.

![Graph showing the performance improvement on bird detection models between an Intel NUC 8 (i7-8559U) and an ASUS NUC 15 Pro+ (Ultra 9)](/assets/img/2026/12/Mean-Latency-(ms)-Comparison-Grouped-by-Model.svg)*Bird model detection performance improved substantially between my Intel NUC 8 and my ASUS NUC 15 Pro+. (Lower is better)* 

## Misclassifications

How often does YA-WAMF get everything right? Pretty often. 

YA-WAMF can "learn from my corrections," which will "use your manual corrections to re-rank future predictions for the same camera and model." If you keep correcting its Hairy Woodpecker as a Downy Woodpecker, it will learn from those choices and do better in the future. 

Every manual species correction is logged with a timestamp in `speciesid.db` (`classification_feedback`). Looking at 8 weeks of data on `eva02_large_inat21` (263 corrections across 15,112 detections from Oct 20 to Dec 14), I'm correcting about 1.7% of detections overall:

{: .table-post}
| Window | Detections | Corrections | Corrections / Day | Correction Rate |
| :--- | ---: | ---: | ---: | ---: |
| Weeks 1-2 (Oct 20 - Nov 2) | 2,943 | 46 | 3.3 | **1.56%** |
| Weeks 3-4 (Nov 3 - Nov 16) | 4,258 | 86 | 6.1 | **2.02%** |
| Weeks 5-6 (Nov 17 - Nov 30) | 2,360 | 27 | 1.9 | **1.14%** |
| Weeks 7-8 (Dec 1 - Dec 14) | 5,551 | 104 | 7.4 | **1.87%** |
| **Total (8 weeks)** | **15,112** | **263** | **4.7** | **1.74%** |

The rate dropped down near 1% in late November, then went back up in December once big flocks of House Finches started hitting the feeders. Over half of my corrections in those last two weeks (63 out of 104) were just fixing Pine Siskin back to House Finch. Female House Finches are streaky brown and easy to mix up with a Pine Siskin on a security camera. Most of the rest were Hairy vs. Downy Woodpecker (15) or winter birds the model hadn't gotten much feedback on yet.

Without the Pine Siskin mix-ups, everything else was down to 0.74% over the last two weeks. Even with them, it's still getting over 98% of detections right.

Honestly, that's pretty good.

> Looking back, I had completely forgotten that I had actually blocked a _large_ number of species in the very beginning. But I think most (or all?) of these are resolved now that proper range filtering is taking place in YA-WAMF. That wasn't really working when I first started using the project earlier this year.

## Foraging Through Data

YA-WAMF has some really nice charts that help visualize recorded data from the cameras. This chart shows a larger view of the detections over time. I can see the tail end of some of the fall migrations spike in early November.

![YetAnother-WhosAtMyFeeder dashboard showing the species detected over time](/assets/img/2026/12/ya-wamf-captures-over-time.webp)*YA-WAMF's detections over time.*

Another helps understand what hours (or days) the feeder is most busy. It can be further filtered by species.

![YetAnother-WhosAtMyFeeder dashboard showing a heatmap of when birds visit the feeder](/assets/img/2026/12/ya-wamf-feeder-heatmap.webp)*A heatmap showing when the feeders are the busiest by day and hour (based on stored captures).*

But the biggest boon was confirming my theory that there were _backyard birds_ who were still around, but I didn't notice because I didn't hear them on BirdNET-Go. Now they were seen.

In this visual, I am filtering detections from the last 30 days to only what was _seen_ on camera. To my surprise, I had 198 visits¹ from Tufted Titmice!

_¹A visit at my feeder is a group of detections with no more than 60 seconds between each detection. This can inadvertently lump together multiple birds of the same species into the same visit._

![YetAnother-WhosAtMyFeeder dashboard showing the top birds seen on camera](/assets/img/2026/12/ya-wamf-seen.webp)*YA-WAMF showing the top birds seen on camera at my feeders over the last 30 days.*

But when I switch to _both_ camera visits and BirdNET-Go audio calls combined, the Tufted Titmouse isn't even in the top 6! That is a bird who was clearly visiting the feeders constantly, yet flying under my radar on audio because it was rarely making any calls.

![YetAnother-WhosAtMyFeeder dashboard showing combined camera visits and BirdNET-Go audio calls](/assets/img/2026/12/ya-wamf-seen-and-heard.webp)*YA-WAMF combining camera visits and BirdNET-Go audio calls over the same 30-day window.*

## Acting on My Data with Home Assistant

How can I act on my new data?

I've built two useful integrations into Home Assistant involving my bird feeders. 

> Note that YA-WAMF has been introducing new features like bird feeder refill tracking and cataloging garden animals. Keep an eye on the project as it continues to grow.

### System Overview

Below is an overview of all the components in my bird feeder setup and how data flows between them into Home Assistant.

```mermaid
%%{init: {
  "themeVariables": {"edgeLabelBackground": "#ffffff"},
  "flowchart": {"wrappingWidth": 160}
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

The feeder camera streams `RTSP` video to [Frigate](https://github.com/blakeblackshear/frigate) and audio to [BirdNET-Go](https://github.com/tphakala/birdnet-go) (alongside my other outdoor cameras and [remote microphone](/blog/2026/09/birdnet-go-remote-mic/)). Frigate handles local object detection for birds (and raccoons), plus a custom state classifier that checks if the bird feeder is `present` or `absent`. Both Frigate and BirdNET-Go publish their events to my [Mosquitto](https://github.com/eclipse-mosquitto/mosquitto) MQTT broker.

From there, [YA-WAMF](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder) picks up the MQTT events, grabs the snapshots and clips from Frigate, runs its local model to ID the species, and matches sightings against BirdNET-Go's audio detections. YA-WAMF sends my bird sighting alerts directly, while [Home Assistant](https://www.home-assistant.io/) pulls everything into my `Birds` dashboard and handles the reminder if we leave a feeder outside at night.

### Notification to Bring Feeder Inside

Unlike my [BirdNET-Go post](/blog/2025/05/backyard-bird-tracking-with-ai/#notifications), I didn't end up writing any Home Assistant automations for bird detection notifications this time around. YA-WAMF already handles notifications well enough. It has built-in species filtering, confidence thresholds, and snapshots. So I didn't feel a particular need to further customize that in Home Assistant.

I _do_ have one bird feeder automation in Home Assistant though. It's all about keeping raccoons away.

![A raccoon eating from a bird feeder in the middle of the night](/assets/img/2026/12/raccoon.webp)*A raccoon finding something interesting in my bird feeder.*

If we leave our bird feeders outside overnight, raccoons will find them and knock things down. Because of that, we bring some feeders inside at night and hang them back out in the morning. The problem is that it's _really_ easy to forget to bring them in after dark, or forget to put them back out the next morning.

> I also have an automation that detects when a raccoon is present. It will "attempt" to spook it by turning the lights on and leave a persistent chip on my Home Assistant dashboard until I acknowledge it. That allows me to review and remove whatever the raccoons were going after. So far I haven't seen any in a few months since I started removing the bird feeders overnight.

Since `camera.bird_cam_1` is already pointed right at the feeders and running through Frigate, I'm able to detect whether a feeder is present using Frigate's custom MobileNetV2 classification model.

- <https://docs.frigate.video/configuration/custom_classification/state_classification/>

![Frigate custom state classification training UI showing a grid of cropped feeder images selected for the present class](/assets/img/2026/12/frigate-custom-model-training.webp)*Labeling training examples in Frigate's custom state classification UI for when the suet feeder is present.*

In the Frigate UI, I drew a crop box around where the feeder hangs and labeled a bunch of `present` and `absent` examples so Frigate could train the model locally. Once it's running, the Frigate integration in Home Assistant creates a sensor for it automatically (mine showed up as `sensor.bird_cam_1_backyard_bird_feeder_classification`).

Here's what triggers a notification:

- When the sun dips below `-3°` elevation at night, if we're home and the feeder is still `present`, it grabs a snapshot from `camera.bird_cam_1` and sends a reminder to bring it inside. (The snapshot gives me a secondary piece of evidence in case my sensor was wrong.)
- If we weren't home when the sun went down, it triggers again when we _do_ get home.
- At `07:55` in the morning, if we're home and the feeder is _not_ `present`, it reminds us to put it back out.

![Home Assistant phone notification reminding that the backyard bird feeder has been left out, with a dusk camera snapshot of the feeders](/assets/img/2026/12/feeder-left-out-notification.webp)*My notification reminding us to bring the feeder inside after sunset.*

Once we bring the feeder in (or hang it back up), the automation clears the alert off our phones automatically. If `sensor.bird_cam_1_backyard_bird_feeder_classification` flips state and stays there for ~2 minutes, it fires a `clear_notification` with the matching `tag`. I added that 2-minute buffer so a quick classification flicker doesn't dismiss the reminder early.

> The whole automation is gated behind an `input_boolean.mobile_notifications` toggle that I use as a master switch for alerts.
>
> If you're adapting this, swap out `camera.bird_cam_1`, `sensor.bird_cam_1_backyard_bird_feeder_classification`, and `notify.family` for your own entities (and remove `input_boolean.home_occupied` or `input_boolean.mobile_notifications` if you don't use those). 
> 
> You'll also need `/config/www/tmp/` to exist so `camera.snapshot` has somewhere to save the image (unless you choose a different method to send images with your notifications).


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

### Cross-Confirmed Audio/Video Detections

The second integration with Home Assistant extends my BirdNET-Go sparkline card to show any birds that have been confirmed by my camera, and raise any species that have been _seen_ by my camera but _not_ heard.

> This section is going to be about building an extension from the Home Assistant and BirdNET-Go cards I built last year. If you don't have those integrated or set up, this probably won't be as useful to you. [Check out that post here](/blog/2025/05/backyard-bird-tracking-with-ai/).

During their nonbreeding season, I've had a handful of birds detected at my feeders that didn't make any sound. These would be highlighted in my new card:

- Song Sparrow
- Carolina Wren
- Northern House Wren
- Baltimore Oriole

#### Home Assistant Sensors

Just like in my [previous BirdNET-Go post](/blog/2025/05/backyard-bird-tracking-with-ai/#home-assistant-sensors), I'm using Home Assistant to surface data from YetAnother-WhosAtMyFeeder (YA-WAMF) and combine it with my existing BirdNET-Go sensors.

Luckily, I didn't have to write any custom `command_line` or `template` sensors in YAML for YA-WAMF. It ships with its own Home Assistant integration (in the [YetAnother-WhosAtMyFeeder repository](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder)) that exposes the entities my dashboard needs:

- `sensor.ya_wamf_visits_today`: Total feeder visits since midnight in Home Assistant's local time zone. Its `species` attribute holds today's species list (up to the 30 busiest), with each species' `name`, `scientific_name`, `visits`, `captures`, and `last_seen` timestamp.
- `sensor.ya_wamf_last_bird_detected`: The most recently identified species, along with its confidence `score` and camera name.
- `sensor.ya_wamf_last_detection_time`: Timestamp of the most recent feeder sighting.
- `sensor.ya_wamf_bird_count_24h`: Rolling 24-hour bird count.
- `camera.ya_wamf_latest_bird_snapshot`: Cropped snapshot of the latest feeder visitor.

##### Recorder Notes

In my BirdNET-Go post, I had to exclude the summary sensors from Home Assistant's `recorder` so the giant species list wouldn't bloat the database on every update, and add `persisted_data` template sensors so notifications wouldn't break across a reboot.

I didn't need any of that for YA-WAMF. The integration already marks the `species` attribute on `sensor.ya_wamf_visits_today` as unrecorded, so only the visit count gets written to the database while my dashboard cards can still read the full live list.

#### Home Assistant Cards

Now that both YA-WAMF and BirdNET-Go are feeding data into Home Assistant, I can display cards that cross-reference what's being _seen_ at the feeders with what's being _heard_ around the yard.

##### Card 1: Updated Sparklines

> Requires: The [native YA-WAMF integration](#home-assistant-sensors) (`sensor.ya_wamf_visits_today`) and [Sensor for Daily Species Summary (BirdNET-Go)](/blog/2025/05/backyard-bird-tracking-with-ai/#sensor-for-daily-species-summary)

![Home Assistant dashboard card showing cross-confirmed bird detections](/assets/img/2026/12/bird-cross-detections.webp)*Cross-confirmed detections and sightings between BirdNET-Go and Yet Another WhosAtMyFeeder (YA-WAMF)*

This is an updated version of the [Daily Species Summary With Sparklines](/blog/2025/05/backyard-bird-tracking-with-ai/#card-daily-species-summary-with-sparklines) markdown card from my BirdNET-Go post. It keeps the BirdNET-Go detections, eBird links, and frequency sparklines, and adds in feeder sightings from YA-WAMF.

Any species seen at the feeder today without a BirdNET-Go audio match gets called out above the table under `🔇 Seen at Feeder, Not Heard Today:` with its visit count and last-seen time. If every feeder visitor was also heard, it shows a quick confirmation line instead. Birds that were both heard and spotted at the feeder get a `📸` badge next to their name in the table, and the footer now tracks both total audio detections and feeder visits for the day.

<details markdown="block">

<summary>[Yaml] Home Assistant Card - Daily Summary with Sparklines (Cross-Referenced)</summary>

{% raw %}
```yaml
# version 1.0
type: markdown
content: |-
  {%- set has_birdnet = has_value('sensor.birdnet_daily_summary') -%}
  {%- set species_data = (state_attr('sensor.birdnet_daily_summary', 'species_list') or []) if has_birdnet else [] -%}
  {%- set feeder_data = (state_attr('sensor.ya_wamf_visits_today', 'species') or []) | rejectattr('name', 'eq', 'Unknown Bird') | list -%}
  {%- set seen_names = feeder_data | map(attribute='name') | map('lower') | list -%}
  {%- set heard_names = species_data | map(attribute='common_name') | map('lower') | list -%}
  {%- set ns = namespace(silent=[]) -%}
  {%- for f_bird in feeder_data -%}
    {%- if (f_bird.name | lower) not in heard_names -%}
      {%- set ns.silent = ns.silent + [f_bird] -%}
    {%- endif -%}
  {%- endfor -%}
  {%- if species_data | count > 0 or feeder_data | count > 0 -%}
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
  {%- if species_data | count > 0 -%}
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
      {%- set sparkline_str = "?" * 14 -%}
    {%- endif -%}
  {%- endif -%}
  {#--- End Sparkline Calculation ---#}

  {#- Output Row -#}
  {{ today_at(time) | as_timestamp | timestamp_custom('%H:%M', true) }} | {% if species_code | length >= 1 and species_code | length <= 7 %}[{{ name }}]({{ ebird_url }}){% else %}{{ name }}{% endif %}{{ badge }} | {{ count }} | {{ sparkline_str }}
  {% endfor %}

  ---
  {{ species_data | sum(attribute='count') | int }} Audio Detections ({{ species_data | count }} Species)
  {%- else -%}
  {{ 'No audio detections yet today.' if has_birdnet else 'BirdNET-Go API is not available.' }}

  ---
  {%- endif -%}
  {%- if feeder_data | count > 0 %}
  {{ feeder_data | sum(attribute='visits') | int }} Feeder Visits ({{ feeder_data | count }} Species 📸)
  {%- endif %}
  {%- elif has_birdnet -%}
  No bird species data available or list is empty.
  {%- else -%}
  BirdNET-Go API is not available.
  {%- endif -%}
```
{% endraw %}

</details>

##### Card 2: Latest Sightings

> Requires: The [native YA-WAMF integration](#home-assistant-sensors) and both [BirdNET-Go sensors](/blog/2025/05/backyard-bird-tracking-with-ai/#home-assistant-sensors) (`sensor.birdnet_daily_summary` and `sensor.birdnet_species_summary`)

![Home Assistant dashboard cards showing latest bird sightings from YA-WAMF](/assets/img/2026/12/bird-sightings.webp)*Bird sightings from Yet Another WhosAtMyFeeder (YA-WAMF)*

This sits right next to the sparkline card on my dashboard. I wanted a live look at the feeders alongside the most recent bird YA-WAMF caught, so I put my feeder camera (`camera.bird_cam_1`) next to YA-WAMF's cropped snapshot and a small markdown summary underneath.

That summary card links the species out to eBird (using BirdNET-Go's `species_code`), shows YA-WAMF's confidence score and daily visit count, and checks BirdNET-Go to see if the bird has been heard too:

- `🔊 Heard Today` with the detection count and last heard time
- `🔇 Silent Visitor Today` if BirdNET-Go has heard it before, just not today
- `🔇 Visual-Only Species` if BirdNET-Go has _never_ detected that species

In the morning before any birds visit, it falls back to `🌙 No feeder visits yet today.` with the previous day's last visitor. Below the cameras, I also tossed in a simple `entities` card for `Who's At My Feeder?` to show the rolling 24-hour count and last sighting time.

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

            {%- set seen_lower = seen_bird | lower -%}
            {%- set ns = namespace(daily=none, overall=none, feeder=none) -%}
            {%- for item in daily_list -%}
              {%- if (item.get('common_name', '') | lower) == seen_lower and ns.daily == none -%}
                {%- set ns.daily = item -%}
              {%- endif -%}
            {%- endfor -%}
            {%- for item in overall_list -%}
              {%- if (item.get('common_name', '') | lower) == seen_lower and ns.overall == none -%}
                {%- set ns.overall = item -%}
              {%- endif -%}
            {%- endfor -%}
            {%- for item in feeder_list -%}
              {%- if (item.get('name', '') | lower) == seen_lower and ns.feeder == none -%}
                {%- set ns.feeder = item -%}
              {%- endif -%}
            {%- endfor -%}

            {%- set code = (ns.overall.get('species_code', '') if ns.overall else '') or (ns.daily.get('species_code', '') if ns.daily else '') -%}
            {%- set title = '[' ~ seen_bird ~ '](https://ebird.org/species/' ~ code ~ ')' if (code | length >= 1 and code | length <= 7) else seen_bird -%}

            {%- set conf_num = seen_conf | float(0) -%}
            {%- set conf_pct = (conf_num * 100) | round(0) if conf_num <= 1.0 else conf_num | round(0) -%}

            {%- if seen_today -%}
              {%- set species_visits = ns.feeder.get('visits', 1) if ns.feeder else 1 -%}
              {%- if ns.daily != none -%}
                {%- set b = ns.daily -%}
                {%- set heard_t = today_at(b.latest_heard) if ':' in (b.latest_heard | string) and 'T' not in (b.latest_heard | string) else as_datetime(b.latest_heard, none) -%}
                {%- set audio_line = '🔊 **Heard Today:** ' ~ b.count ~ ' times (last heard at ' ~ (heard_t | as_timestamp | timestamp_custom('%H:%M', true) if heard_t != none else b.latest_heard) ~ ')' -%}
              {%- elif ns.overall != none -%}
                {%- set last_heard_dt = as_datetime(ns.overall.last_heard, none) -%}
                {%- set audio_line = '🔇 **Silent Visitor Today:** Not heard today on BirdNET-Go (last heard ' ~ (relative_time(last_heard_dt) ~ ' ago' if last_heard_dt != none else ns.overall.last_heard) ~ ')' -%}
              {%- else -%}
                {%- set audio_line = '🔇 **Visual-Only Species:** Seen at the feeder, but *never* detected by BirdNET-Go' -%}
              {%- endif -%}
          ### {{ title }}{% if conf_num > 0 %} ({{ conf_pct }}%){% endif %}
          📸 **Seen at Feeder:** {{ seen_str }} ({{ species_visits }} {{ 'visit' if species_visits == 1 else 'visits' }} today)<br>{{ audio_line }}
            {%- else -%}
              {%- if ns.daily != none -%}
                {%- set b = ns.daily -%}
                {%- set heard_t = today_at(b.latest_heard) if ':' in (b.latest_heard | string) and 'T' not in (b.latest_heard | string) else as_datetime(b.latest_heard, none) -%}
                {%- set audio_line = '🔊 **Heard Today:** ' ~ b.count ~ ' times (last heard at ' ~ (heard_t | as_timestamp | timestamp_custom('%H:%M', true) if heard_t != none else b.latest_heard) ~ ')' -%}
              {%- elif ns.overall != none -%}
                {%- set last_heard_dt = as_datetime(ns.overall.last_heard, none) -%}
                {%- set audio_line = '🔊 **Last Heard on BirdNET-Go:** ' ~ (relative_time(last_heard_dt) ~ ' ago' if last_heard_dt != none else ns.overall.last_heard) -%}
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

## Conclusion

Not every bird makes a call year-round. My new setup helps me catch the ones whose behavior caused them to go unnoticed before. With BirdNET-Go as my ears and YA-WAMF as my eyes, I can better understand my backyard birds. 🐦

![Collage of different bird species that my bird feeder camera has captured in the last few months. (Left to right) (Row 1) European Starling, American Robin, Northern House Wren, Carolina Wren, Song Sparrow, House Sparrow. (Row 2) Black-capped Chickadee, Northern Cardinal, Ruby-throated Hummingbird, Blue Jay, Dark-eyed Junco, Red-winged Blackbird. (Row 3) Baltimore Oriole, American Goldfinch, White-breasted Nuthatch, House Finch, Cooper's Hawk, White-crowned Sparrow. (Row 4) Mourning Dove, Tufted Titmouse, Downy Woodpecker, Hairy Woodpecker, Red-bellied Woodpecker, White-throated Sparrow.](/assets/img/2026/12/bird-feeder-collage.webp)*Collage of different bird species that my feeder camera has captured in the last few months*
