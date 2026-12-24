# Bird Cam

**A solar-powered camera on a backyard feeder that names the birds as they land.**
Watch at **[birdsarefree.com](https://birdsarefree.com)** (live from 7 am to 5 pm New York time;
when the camera is off, it replays past visits).

[![The live page: a cardinal, a finch and a sparrow at the feeder, each named in the corner](media/page.png)](https://birdsarefree.com)

## How well it names birds

I retrained the detector and the species model on labels written by LLM judges, then tested on feeder
visits held out of training.

| held-out test | before | after |
|---|---:|---:|
| Species named correctly (763 birds) | 85% | **96%** |
| Birds the detector finds | 89% | **99%** |
| False boxes (472 frames) | 92 | **21** |

- **The labels:** every visit became a photo sheet. One judge named each bird without seeing the model's
  answer, and a second judge settled the disagreements. That gave 3,864 labelled birds.
- **The limit:** the test birds came to the same feeder and camera, so this says nothing about other yards.

![A day at the feeder: 37 mourning doves, 37 titmice, 34 chickadees and six more species](media/birds.png)

## How it works

```mermaid
flowchart LR
    S(["solar panel<br/>+ battery"]) --> P["<b>Raspberry Pi 4</b><br/>camera, mic,<br/>1080p stream"]
    P --> R["<b>Cloud server</b><br/>relays the video,<br/>keeps the last 3 hours"]
    R --> D["<b>Detector + species model</b><br/>live labels"]
    R --> C["<b>Clipper</b><br/>one clip per visit,<br/>named with BioCLIP 2"]
    D --> W(["birdsarefree.com"])
    C --> W
    C --> X(["Discord"])
```

- **Power is the hard part.** The Pi sleeps at night, a timer board wakes it at 7 am, and it logs its
  battery and temperature every minute. The page shows the readings live.
- **One viewer or fifty costs the Pi the same.** It sends one stream, and the server handles everyone else.
- **It lives in Discord too.** Friends watch together in a voice channel, and each day ends with a
  picture card of who visited.

## What's in this repo

The Discord Activity: the small page Discord opens so a voice channel can watch together. It plays the live
video, and shows a sleeping feeder when the camera is off. The rest of the project isn't public.

| file | what it is |
|---|---|
| `index.html` | the whole page: player, reconnects, night screen |
| `sdk.js`, `hls.min.js` | Discord's Embedded App SDK and hls.js ([licences](THIRD-PARTY-NOTICES.txt)) |
| `sleep.png` | the night screen's pixel art |
