# Two Frames

Two frames of the same thing, one reading. The first photo gets the reading; the
**closer photo** the reading itself asks for revises it, with both frames sent in one
request. (The page used to be called Fieldglass — renamed because another submission in
the same quest already used that name. The repository slug stays `fieldglass` so the
live GitHub Pages URL keeps working.)

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge) [![Made with pollinations.ai](docs/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Made with [pollinations.ai](https://pollinations.ai/?ref=badge).

Point your camera at a rock, a leaf or a building. A Pollinations vision model tells
you what it is, three things you can confirm with your own eyes, and what a second
photo would settle — then reads it aloud so you can listen while you look.

Live: https://rekty.github.io/fieldglass/

## How it works

1. **Sign in with Pollinations.** The header carries the official `<polli-connect>`
   element (`@pollinations/ui`, `budget="5" expiry="7"`). Clicking it opens the
   `enter.pollinations.ai/authorize` consent screen for this origin, which issues a
   budget-scoped app key; the page reads that key from the element's `apiKey` property
   and keeps it in memory for the tab only. Nothing is pasted, nothing is stored, and
   the page holds no owner key of its own.
2. **Take a picture.** `getUserMedia` with `facingMode: environment`, the photo
   picker (`capture="environment"`) when there is no camera, or **Try a sample
   photo** (`docs/sample.jpg`) to see a reading without a camera at all. The frame is
   scaled to at most 1024 px and sent as a JPEG data URI. Nothing is uploaded before
   you take, choose or load a picture.
3. **Read it.** `POST https://gen.pollinations.ai/v1/chat/completions` with
   `openai/gpt-5.4-nano` — free (`paid_only: false`) and the model's
   `input_modalities` include `image`. The reply is a JSON object:
   `title`, `what`, `confidence`, `overview`, `noticing[3]`, `uncertain`.
   The prompt forbids guessing silently: `confidence` is `low` when the photo does
   not show the identifying features, and `uncertain` names what is missing.
4. **Ask more.** The same model with the same photo and one question, appended under
   the reading.
5. **Settle it with a closer photo.** Every reading ends by naming what a closer
   photo would settle. **Closer photo** starts the camera (or the picker) again;
   the second frame is sent together with the first in one request
   (`image_url` × 2, plus the earlier reading as text), and the reading is
   re-made rather than restarted: the card shows `Revision 2`, both photos side by
   side, and the sentence the model returns under `settled`. If a deployment
   rejects two images in one message, the page retries with the closer photo alone
   — the earlier reading is already in the prompt — so the revision still happens.
6. **Listen.** `POST https://gen.pollinations.ai/v1/audio/speech` with
   `openai/tts-1` reads the reading back.

**Measured in this tab, not by the model.** As soon as a photo is loaded the page draws it
onto a 120 px canvas and reports what it can see for itself: the four dominant colours with
the share of pixels each covers, the mean brightness, and an edge-detail score labelled
sharp / usable / soft. Nothing leaves the browser for this, and those numbers describe the
file rather than the thing in it.

**You confirm the model.** The three "what to notice" lines are checkboxes: ticking them
counts how many you can actually see, so the page closes with a claim that came from your
own eyes instead of from the model.

Every model call bills **your own** Pollinations balance.

## Models

| Role | Model | Why |
|---|---|---|
| Reads the photo | `openai/gpt-5.4-nano` | free, and accepts `image` input |
| Fallbacks in the dropdown | `openai/gpt-5.3-codex`, `openai/gpt-6.1-terra` | also free, also accept `image` input |
| Read aloud | `openai/tts-1` | free speech model |

The picker is built from the same three IDs in `index.html` (`MODELS`), so a reviewer
can see exactly which models the page can call. `minimax/minimax-m3.1-flash` was in the
list until 11 Dec 2026; it is `paid_only: true` in the catalog, so it was removed rather
than badge it, and the picker now holds only free models.

## Run it

No build, no dependency:

```bash
python3 -m http.server 8781
# open http://localhost:8781
```

A camera needs `https` or `localhost`. Without one, use **Choose a photo** or
**Try a sample photo**.

## Files

| Path | What |
|---|---|
| `index.html` | the whole app: UI, `<polli-connect>` sign-in, camera and photo handling, first reading, closer-photo revision, read-aloud |
| `docs/screenshot.png` | the app showing a reading |
| `docs/badge-made-with.svg` | the official “Made with pollinations.ai” badge, vendored so the page does not depend on another host |

MIT.
