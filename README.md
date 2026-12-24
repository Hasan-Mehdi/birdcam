# Birds Are Free

**A solar-powered camera on a backyard feeder that names the birds as they land.**
Watch at **[birdsarefree.com](https://birdsarefree.com)**. It's live from 7 am to 5 pm New York time when the
camera is up; the rest of the time the page replays past visits.

[![Nine birds it has named at the feeder, each in a short clip: cardinal, blue jay, goldfinch, red-winged blackbird, red-bellied woodpecker, house finch, chickadee, nuthatch and tree sparrow](media/birds-nine.gif)](https://birdsarefree.com)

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

## How it works

![One real moment at the feeder, four steps: the Pi films it, the server finds each bird, a second model names it, and the page shows who is here](media/birds-how.gif)

<sub>One real moment. The boxes and names are what the two models said on these frames.</sub>

- **Three models, none of them on the Pi.** A Raspberry Pi 4 sends the video to a cloud server. There, a
  YOLO26n detector finds each bird, a small YOLO26n classifier names it live, and BioCLIP 2 names the saved clips.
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
