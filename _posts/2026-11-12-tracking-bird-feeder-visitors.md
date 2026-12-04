---
layout: post
title: 'Tracking Birds at My Feeders'
date: '2026-11-12 22:52'
#updated: '2026-11-12 22:52'
comments: true
image:
  path: /assets/img/2026/11/bird-feeder-camera-setup.jpg
  height: 602
  width: 800
alt: Security camera pointed directly at two bird feeders in front of a wooded background at sunset
published: true
tag: "medium project"
description: "How I'm tracking birds at my bird feeders"

---

Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.


<!-- ## Table of Contents -->

{% include toc.html %}

<!-- If an HTML tag has an attribute markdown="block", then the content of the tag is parsed as block level elements. -->
<!-- https://kramdown.gettalong.org/syntax.html#html-blocks -->
<details markdown="block">

<summary>Changelog</summary>

> - 2026-07-13: Changelog Entry #1
> - 2026-07-14: Changelog Entry #2
> - 2026-07-15: Changelog Entry #3

</details>

## TODO

- Add some kind of link with Home Assistant. Automations/camera/tracking? What does the API provide.
- include favorite feeder posts. raccoons, downy/hairy, busy feeder record (and note this)



## Example Post

I always hear stories about how developers eventually hit a point in their career where they decide to run their own homestead, turn their garage into a woodworking shop, or rebuild an engine. It seems to be about doing something with your hands. My arc has me completely aligned me with birding.

For me it's about noticing and appreciating the abundance and diversity of the things around you. This can apply plants or bugs, but for me it was birds. Each species has its own specific traits, variations in plumage, season behavioral changes, songs, and more. At the time of writing, I have had the privilege to observe and photograph 190 species! 

- </birds/>

To become more tuned into these observations, I keyed into the part of sound last year when I learned about BirdNET-Go. Simply put, that project takes the audio from my security cameras and runs realtime species detections. These detections are recorded and saved, which sometimes alert me of certain species.

- </blog/2025/05/backyard-bird-tracking-with-ai/>

Smart bird feeders can cover another one of these tracking aspects; visual identification. They've been around for a few years but I never seemed satisfied with their implementation. Most were locked behind a monthly subscription, used a fish-eye lens, or were battery operated.

## Setting Up My Camera

I wanted to capture a wider view of multiple feeders

I was hopeful and tried a wireless camera. I had issues with wireless connectivity. When it did work, I was limited by the framerate or bitrate of the stream and often couldn't configure it to work well with my hardware. 

- Lacked framerate control.

Switched to PoE camera. Specifically the `EmpireTech IPC-T58IR-ZE-S3 1/1.8" CMOS 8MP IR 2.7mm–12mm Vari-focal Turret Network Camera`. I chose this because it had a vari-focal lens (didn't need the full PTZ) so I could properly frame my feeder setup without moving the camera.

- Framerate settings on camera

I mounted it on a pole and started tracking in Frigate.

> Shout out to [chasem12345](https://github.com/chasem12345) and their [AWESOME implementation of an idea](https://github.com/chasem12345/BackyardBirding). They use one camera to detect where a bird has landed on their post of feeders, and command a second PTZ camera to zoom in on that spot to produce a _super high quality_ image for their AI detection. I didn't go this route, but I really want other people to know about it.

## Trying Other Tools

I knew Frigate had _some_ bird identification support. It wasn't _great_. It did detect birds. But because the camera was so far away from the birds, I think its default model had trouble identifying most of them.

I knew about the original [mmcc-xx/WhosAtMyFeeder](https://github.com/mmcc-xx/WhosAtMyFeeder), but it hadn't been updated in years.

This past summer, I learned of `Yet Another WhosAtMyFeeder`. It was relatively new, but had a promising foundation.


## YA-WAMF

[Jellman86/YetAnother-WhosAtMyFeeder](https://github.com/Jellman86/YetAnother-WhosAtMyFeeder), or YA-WAMF, has a self fulfilling name. It's another "Who's at my feeder" project.

First, what does this do? It decides what species a bird is from bird events detected by Frigate.

Why did I choose _this_ project?

1. Detection Models are easily swapped out to accommodate different hardware. (This overhead can be a drawback on weaker hardware)
2. Supports using CPU, Intel GPU/NPU (OpenVINO), and NVIDIA GPU (CUDA) on compatible detector models.
3. It runs its analysis over multiple frames from the video clips and can detect multiple birds from each clip.
4. Ingests BirdNET-Go data into the same timeline to help cross-correlate detections.
5. Just like BirdNET-Go, starred detections get saved.
6. Native alert system.
7. Actively developed by someone who seems very passionate about this.

- Docs overview: https://github.com/Jellman86/YetAnother-WhosAtMyFeeder/blob/main/docs/index.md


I use the `EVA-02-Large` model for its increased accuracy between specific birds like the Downy woodpecker and Hairy woodpeckers.

- <> insert downy/hairy crop

My old hardware had trouble keeping up with it (along with all of my other video streams and BirdNET-Go detections), so I did eventually use this as an excuse to update my old 8th Intel Nuc to a 14th gen. I'm certain if your camera is closer to the bird, you can get away with a different model.

> Note that YA-WAMF can "learn from my corrections". Which they say will "use your manual corrections to re-rank future predictions for the same camera and model." if you keep correcting its hairy woodpecker as a downy woodpecker, it will learn from those choices and do better in the future. 

- Insert graph showing improvement between models on the new hardware.


- Discuss how many labels and retraining on Frigate I did to set realistic expectations.
- include the improvements on model inference after I finally upgraded my 8 year old nuc. 
- Be honest about how many times it makes a mistake based on my current settings (like Downy/Hairy, Tufted Titmouse/Dark-eyed Junco)



Tracking my bird feeders in Home Assistant. 

1. Tracking when to bring feeders in
2. Tracking what birds visit my feeders. not all birds that visit make sound. Especially those out of season.

When it's nonbreeding season, some birds don't make many sounds. Examples I've tracked include:

- Song sparrow
- Carolina wren
- Northern house wren
- Baltimore oriole

## Callout

> Example callout

[This is a link](https://example.com)

## Image

![BirdNET-Go main dashboard](/assets/img/2026/11/bird-feeder-camera-setup.jpg)*My security camera pointed directly at two of my bird feeders*

![Home Assistant dashboard cards showing bird detections and sightings](/assets/img/2026/11/bird-detections-and-sightings.png)*Cross-confirmed detections and sightings between BirdNET-Go and Yet Another WhosAtMyFeeder (YA-WAMF)*

![Collage of 20 different birds recorded by my bird feeder camera](/assets/img/2026/11/bird-feeder-collage.png)*Collage of bird species that my feeder camera has captured in the last few months*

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

The native YA-WAMF integration already brings a few useful entities into Home Assistant. You get the last bird detected, the last detection time, a 24-hour count, and the latest bird snapshot. Those work fine if you only care about the most recent visitor. But they don't give Home Assistant a full list of every species that has visited the feeder today.

To get that data, I created a `command_line` sensor that pulls directly from the YA-WAMF API. Since it queries YA-WAMF's database directly, the daily list stays in sync even if I delete or reclassify a false positive in the YA-WAMF web UI.

Unlike my BirdNET-Go setup, I didn't need a matching `persisted_data` template sensor this time around. In my BirdNET-Go post, that extra template sensor was needed because my notification automations compared `from_state` and `to_state` to detect new or returning birds. If the API returned `unknown` or `unavailable` during a reboot, the next update would break that comparison. Here, I'm letting YA-WAMF handle bird notifications on its own, so no automations are watching `from_state` and `to_state` on this sensor. My dashboard cards only care about the current live data, and on a reboot the `command_line` sensor simply fetches today's summary fresh from YA-WAMF.

### Sensor for YA-WAMF Daily Summary

This `command_line` sensor fetches today's feeder summary from YA-WAMF using the `/api/stats/daily-summary?window=today` endpoint.

YA-WAMF already groups bursts of captures into individual visits and aggregates everything by species on the server side (sorted by visit count, with captures as a tiebreaker). That means the `jq` filter stays pretty simple. It just checks the payload, filters out any `"Unknown Bird"` rows, and trims the response down to the fields Home Assistant actually uses.

The sensor's state is the total number of feeder visits today. It also stores `capture_count`, `species_count`, and the `top_species` list as attributes. Each entry in `top_species` includes the common name, scientific name, visit count, capture count, and `last_seen` timestamp.

If the YA-WAMF API is down or returns something unexpected, the command falls back to an `error: true` JSON payload. Combined with the `availability` template, that lets the sensor show up as `unavailable` instead of throwing template errors.

Make sure to replace `YOUR_YA_WAMF_ENDPOINT` with the URL or IP of your own YA-WAMF instance.

<details markdown="block">

<summary>[Yaml] Home Assistant Sensor - YA-WAMF Daily Summary</summary>

{% raw %}
```yaml
# configuration.yaml
command_line: !include command_line.yaml
```
{% endraw %}

{% raw %}
```yaml
# command_line.yaml
# version 1.0
- sensor:
    name: YA-WAMF Daily Summary
    unique_id: ya_wamf_daily_summary
    command: >
      (curl -fsS --connect-timeout 5 --max-time 10 --retry 1 --retry-delay 2
      "https://YOUR_YA_WAMF_ENDPOINT/api/stats/daily-summary?window=today" |
      jq -ce '
        if type == "object" and (.top_species | type == "array") then
          {
            error: false,
            visit_count: (.visit_count // 0),
            capture_count: (.capture_count // 0),
            species_count: (.species_count // 0),
            top_species: [
              .top_species[]
              | select(.species != "Unknown Bird")
              | {
                  common_name: (.common_name // .species),
                  scientific_name: .scientific_name,
                  visit_count: (.visit_count // 0),
                  capture_count: (.count // 0),
                  last_seen: .last_seen
                }
            ]
          }
        else
          error("unexpected payload")
        end
      ') || echo '{"error":true,"visit_count":0,"capture_count":0,"species_count":0,"top_species":[]}'
    availability: "{{ value_json is defined and not value_json.get('error', true) }}"
    value_template: "{{ value_json.visit_count if value_json is defined else 0 }}"
    unit_of_measurement: "visits"
    json_attributes:
      - capture_count
      - species_count
      - top_species
    scan_interval: 120
```
{% endraw %}

</details>

### Notes

Here are a few additional notes and tips regarding the sensor and its configuration.

#### Recorder

Just like the `sensor.birdnet_*` entities from my previous post, `sensor.ya_wamf_daily_summary` stores a `top_species` list in its attributes that updates on every new feeder visit. If you leave it in the Home Assistant recorder, it writes a fresh copy of that attribute payload into your database on every change.

Since YA-WAMF already keeps the full history in its own database, I exclude `sensor.ya_wamf_daily_summary` from the recorder in `configuration.yaml`:

```yaml
# configuration.yaml
# version 1.0
recorder:
  exclude:
    entities:
      - sensor.ya_wamf_daily_summary
```

In my BirdNET-Go post, I paired excluded sensors with extra `persisted_data` template sensors so my automations wouldn't lose track of `from_state` and `to_state` across a reboot. I don't need that here because nothing is running `from_state` / `to_state` automations on `sensor.ya_wamf_daily_summary`. When Home Assistant starts back up, the `command_line` sensor simply polls YA-WAMF again and loads today's data right back.

#### Faster Responsiveness

The `command_line` sensor polls every 120 seconds by default. To get updates faster, I added a simple automation that forces a refresh whenever a new bird lands. It's the same idea as my [BirdNET-Go MQTT refresh automation](/blog/2025/05/backyard-bird-tracking-with-ai/#faster-responsiveness), just triggered by a YA-WAMF entity instead.

Instead of watching `sensor.ya_wamf_last_bird_detected`, this automation watches `sensor.ya_wamf_last_detection_event`. That's because `sensor.ya_wamf_last_bird_detected` doesn't change state if two birds of the _same_ species visit back-to-back. `sensor.ya_wamf_last_detection_event` updates its event ID on _every_ visit, so it's a much more reliable trigger.

> Note: The `Last Detection Event` entity (`sensor.ya_wamf_last_detection_event`) is **disabled by default** in the YA-WAMF integration. To enable it, go to `Settings > Devices & services > YA-WAMF`, open the device, and find **Last Detection Event** under the disabled entities. Click the gear icon, toggle **Enabled** on, and hit **Update**.

Below is the automation that forces `sensor.ya_wamf_daily_summary` to update each time a new detection event comes in.

<details markdown="block">

<summary>[Yaml] Home Assistant Automation - YA-WAMF Command Line Sensor Manual Updates</summary>

<a href="https://my.home-assistant.io/redirect/automations/" target="_blank" rel="noreferrer noopener"><img src="https://my.home-assistant.io/badges/automations.svg" alt="Open your Home Assistant instance and show your automations." style="margin-left: unset"/></a> <!-- https://my.home-assistant.io/create-link/ -->

{% raw %}
```yaml
# Automation
# version 1.0
alias: Trigger YA-WAMF API fetch
description: Forces sensor.ya_wamf_daily_summary to update immediately when a bird lands
triggers:
  - trigger: state
    entity_id:
      - sensor.ya_wamf_last_detection_event
    not_to:
      - unknown
      - unavailable
conditions: []
actions:
  - action: homeassistant.update_entity
    target:
      entity_id: sensor.ya_wamf_daily_summary
mode: queued
max: 5
```
{% endraw %}

</details>

## Home Assistant Cards

![Home Assistant dashboard cards showing bird detections and sightings](/assets/img/2026/11/bird-detections-and-sightings.png)*Cross-confirmed detections and sightings between BirdNET-Go and Yet Another WhosAtMyFeeder (YA-WAMF)*

Now that both YA-WAMF and BirdNET-Go are feeding data into Home Assistant, I updated my bird dashboard to cross-reference what's being _seen_ at the feeders with what's being _heard_ around the yard.

On the left is an updated version of my BirdNET-Go daily sparkline card. On the right is a "Latest Sightings" section with my feeder camera, the latest YA-WAMF snapshot and cross-referenced info, and a few basic YA-WAMF entities underneath.

### Card: Daily Species Summary With Sparklines (Cross-Referenced)

> Requires: [Sensor for YA-WAMF Daily Summary](#sensor-for-ya-wamf-daily-summary) and [Sensor for Daily Species Summary (BirdNET-Go)](/blog/2025/05/backyard-bird-tracking-with-ai/#sensor-for-daily-species-summary)

This is an updated version of the [Daily Species Summary With Sparklines](/blog/2025/05/backyard-bird-tracking-with-ai/#card-daily-species-summary-with-sparklines) markdown card from my BirdNET-Go post. It still shows today's BirdNET-Go detections, eBird links, and the 14-bar sparklines from 6AM-6PM. The difference is that it now pulls in `sensor.ya_wamf_daily_summary` to mix in the feeder sightings.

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
  {%- set feeder_data = state_attr('sensor.ya_wamf_daily_summary', 'top_species') or [] -%}
  {%- set seen_names = feeder_data | map(attribute='common_name') | map('lower') | list -%}
  {% if species_data and species_data | count > 0 %}
  {%- set heard_names = species_data | map(attribute='common_name') | map('lower') | list -%}
  {%- set ns = namespace(silent=[]) -%}
  {%- for f_bird in feeder_data -%}
    {%- if (f_bird.common_name | lower) not in heard_names -%}
      {%- set ns.silent = ns.silent + [f_bird] -%}
    {%- endif -%}
  {%- endfor -%}
  {%- if ns.silent | count > 0 -%}
  **🔇 Seen at Feeder, Not Heard Today:**
  {% for b in ns.silent %}
  - {{ b.common_name }} ({{ b.visit_count }} {{ 'visit' if b.visit_count == 1 else 'visits' }}, last seen {{ as_datetime(b.last_seen) | as_local | as_timestamp | timestamp_custom('%H:%M', true) if as_datetime(b.last_seen) != none else b.last_seen }})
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
  {{ feeder_data | sum(attribute='visit_count') | int }} Feeder Visits ({{ feeder_data | count }} Species 📸)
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

> Requires: [Sensor for YA-WAMF Daily Summary](#sensor-for-ya-wamf-daily-summary), the native YA-WAMF integration entities, and both [BirdNET-Go sensors](/blog/2025/05/backyard-bird-tracking-with-ai/#home-assistant-sensors) (`sensor.birdnet_daily_summary` and `sensor.birdnet_species_summary`)

Next to the sparkline card, I have a "Latest Sightings" section on my dashboard that puts all of the feeder cards together in one spot. It's built as a `grid` section in Home Assistant's Sections view and includes a few pieces.

First, on the left half under the **Latest Sightings** heading is a `picture-entity` card for `camera.bird_cam_1`. This gives me a quick live look at the feeders right next to the most recent sighting. You'll want to swap `camera.bird_cam_1` out for your own camera entity (or remove that card altogether if you only want the snapshot stack).

Next to it on the right half is a `vertical-stack` that pairs YA-WAMF's cropped bird snapshot (`camera.ya_wamf_latest_bird_snapshot`) with a markdown card underneath. Tapping the snapshot opens the standard `more-info` dialog if I want a closer look.

The markdown card grabs the species and timestamp from `sensor.ya_wamf_last_bird_detected` and `sensor.ya_wamf_last_detection_time`. It then checks that species against both BirdNET-Go sensors. If it finds a matching `species_code` in `sensor.birdnet_species_summary`, it turns the bird's name into an eBird link. It also shows YA-WAMF's confidence score, how long ago the bird visited, and how many times that species has visited today.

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
            {%- set seen_dt = as_datetime(seen_time) -%}
            {%- set seen_str = relative_time(seen_dt) ~ ' ago' if seen_dt != none else seen_time -%}
            {%- set seen_today = seen_dt != none and (seen_dt | as_local).date() == now().date() -%}

            {%- set daily_list = state_attr('sensor.birdnet_daily_summary', 'species_list') or [] -%}
            {%- set overall_list = state_attr('sensor.birdnet_species_summary', 'species_list') or [] -%}
            {%- set feeder_list = state_attr('sensor.ya_wamf_daily_summary', 'top_species') or [] -%}

            {%- set daily_match = daily_list | selectattr('common_name', 'match', '(?i)^' ~ seen_bird ~ '$') | list -%}
            {%- set overall_match = overall_list | selectattr('common_name', 'match', '(?i)^' ~ seen_bird ~ '$') | list -%}
            {%- set feeder_match = feeder_list | selectattr('common_name', 'match', '(?i)^' ~ seen_bird ~ '$') | list -%}

            {%- set code = overall_match[0].get('species_code', '') if overall_match else '' -%}
            {%- set title = '[' ~ seen_bird ~ '](https://ebird.org/species/' ~ code ~ ')' if (code | length >= 1 and code | length <= 7) else seen_bird -%}

            {%- set conf_num = seen_conf | float(0) -%}
            {%- set conf_pct = (conf_num * 100) | round(0) if conf_num <= 1.0 else conf_num | round(0) -%}

            {%- if seen_today -%}
              {%- set species_visits = feeder_match[0].get('visit_count', 1) if feeder_match else 1 -%}
              {%- if daily_match | count > 0 -%}
                {%- set b = daily_match[0] -%}
                {%- set heard_t = today_at(b.latest_heard) if ':' in (b.latest_heard | string) and 'T' not in (b.latest_heard | string) else as_datetime(b.latest_heard) -%}
                {%- set audio_line = '🔊 **Heard Today:** ' ~ b.count ~ ' times (last heard at ' ~ (heard_t | as_timestamp | timestamp_custom('%H:%M', true) if heard_t != none else b.latest_heard) ~ ')' -%}
              {%- elif overall_match | count > 0 -%}
                {%- set last_heard_dt = as_datetime(overall_match[0].last_heard) -%}
                {%- set audio_line = '🔇 **Silent Visitor Today:** Not heard today on BirdNET-Go (last heard ' ~ (relative_time(last_heard_dt) if last_heard_dt != none else overall_match[0].last_heard) ~ ' ago)' -%}
              {%- else -%}
                {%- set audio_line = '🔇 **Visual-Only Species:** Seen at the feeder, but *never* detected by BirdNET-Go' -%}
              {%- endif -%}
          ### {{ title }}{% if conf_num > 0 %} ({{ conf_pct }}%){% endif %}
          📸 **Seen at Feeder:** {{ seen_str }} ({{ species_visits }} {{ 'visit' if species_visits == 1 else 'visits' }} today)<br>{{ audio_line }}
            {%- else -%}
              {%- if daily_match | count > 0 -%}
                {%- set b = daily_match[0] -%}
                {%- set heard_t = today_at(b.latest_heard) if ':' in (b.latest_heard | string) and 'T' not in (b.latest_heard | string) else as_datetime(b.latest_heard) -%}
                {%- set audio_line = '🔊 **Heard Today:** ' ~ b.count ~ ' times (last heard at ' ~ (heard_t | as_timestamp | timestamp_custom('%H:%M', true) if heard_t != none else b.latest_heard) ~ ')' -%}
              {%- elif overall_match | count > 0 -%}
                {%- set last_heard_dt = as_datetime(overall_match[0].last_heard) -%}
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

Unlike my [BirdNET-Go post](/blog/2025/05/backyard-bird-tracking-with-ai/#notifications), I didn't end up writing any Home Assistant automations for bird detection notifications this time around. YA-WAMF already handles notifications well on its own. It has built-in species filtering, confidence thresholds, and snapshots, so I didn't see much reason to rebuild that in Home Assistant. Aside from the [API refresh automation](#faster-responsiveness) above, YA-WAMF takes care of all my bird alerts.

I _do_ have one bird feeder automation in Home Assistant though. It's all about keeping raccoons away.

### Notify When the Bird Feeder Is Missing or Left Out

If we leave our bird feeder outside overnight, raccoons will find it and make a mess of things. Because of that, we bring the feeder inside at night and hang it back out in the morning. The problem is that it's _really_ easy to forget to bring it in after dark, or forget to put it back out the next morning.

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
