---
name: planet-de-girls-promo-reel
description: Make a promo reel (vertical video for Instagram Reels, Facebook Reels or TikTok) for Planet De Girls (planetdegirls.pk) with an Urdu voiceover from ElevenLabs and motion graphics from HyperFrames. Use whenever the owner asks for a reel, promo video, intro video, product video, sale or offer video, story video or any short video ad for the store, even if they only say "video" or "reel" without naming the tools. Depends on the planet-de-girls-brand skill.
---

# Planet De Girls promo reel

This skill turns an idea (a store intro, a product, an offer) into a finished vertical MP4 with a Pakistani Urdu voiceover. The flow is fixed because the owner set it: **idea → script (owner approves) → one voiceover → video → render.** Each step waits on the one before it, so the owner never pays for a voiceover of a script they have not approved, and never gets a video built on a voice they did not like.

## Status: version 1, still being improved

The owner has said the first reel made with this flow (the store intro, December 2026) **is not good enough yet**, and that improvements will come soon. So:

- Treat everything here, and the example in `references/example-reel/`, as a working starting point, not a finished standard. Do not copy the example's layouts scene for scene; make each reel better and more creative than the last.
- Before building, ask the owner whether they have new feedback on the last reel, and fold any correction into this skill (see "Corrections" below).
- Weak spots seen in version 1, worth improving (Claude's observations, not yet the owner's words): scenes change with hard cuts and no transitions; the motion is mostly simple fade-and-slide; the lower part of the frame (below the safe zone) is plain colour; there is no music or sound design; product photos sit still instead of moving with the voice.

## Before anything: load the brand skill

Load the `planet-de-girls-brand` skill first and follow it for logo, colours, fonts, voice, light mode, and the owner's corrections for posts, ads and reels. This skill only adds what is specific to reels. If the two ever disagree, the brand skill wins, and say so to the owner.

Also needed: the HyperFrames skills (`hyperframes`, `hyperframes-cli`, `media-use`), the ElevenLabs connector for text to speech, and the Shopify connector for products, prices and photos. If one is missing, tell the owner which one and ask before installing anything.

## Step 1: Idea and facts

- Get the idea from the owner: store intro, one product, a pack, a sale, a new arrival. Ask only what you cannot work out.
- Take every fact from the store, not memory: prices, compare-at prices, sizes, pack sizes, discounts, free-shipping threshold. Use the Shopify connector (`productByIdentifier(identifier: {handle: ...})`, the `media` field for all photos) and the live site.
- Pull all product photos and prefer single-product shots over the collage that is usually the first image.
- Contact: phone and WhatsApp **0317 4342701**, website **planetdegirls.pk**.
- Ask the owner: **"Background music under the voiceover, yes or no?"** The owner wants to be asked each time.

## Step 2: Script, then wait for approval

Aim for **20 to 35 seconds**: about 5 to 7 short lines, plus the end screen. Show the script and wait for a clear yes. Do not generate audio before that.

- **Everyday Pakistani Urdu**, not formal or bookish Urdu. Keep the English words people actually say (comfortable, soft cotton, packs, discount, order, delivery).
- Tone: helpful first, with a light sales push, like a friend giving good advice. Never pushy, never suggestive.
- Write the script in **Roman Urdu**. Urdu script made the voice say English words wrongly ("packs" came out as "pecks"); the Roman Urdu take was approved.
- **Numbers:** the voiceover spells them as Urdu words (chaar, chhe, tees se pachaas, pachaas percent, teen hazaar). On-screen captions always use digits ("4 aur 6", "30 se 50", "50%", "Rs. 3,000"). Show the owner both versions of each line: the caption text with digits and the voiceover text with words.
- The website is spoken as "planetdegirls dot P K".
- Open with a greeting or hook and close with a call to action ("Aaj hi order karein").

Example: the approved store intro voiceover:

```
Assalam-o-Alaikum! Planet De Girls mein khush aamdeed.
Rozana ke liye comfortable bras, panties aur accessories, sab ek hi jagah.
Soft cotton, stretchy malai jersey aur khoobsurat lace... size tees se pachaas tak.
Chaar aur chhe ke packs, munasib qeemat par, aur pachaas percent tak discount.
Aap ka order aata hai bilkul discreet packing mein, seedha aap ke darwaze tak. Teen hazaar se ooper ke order par shipping free.
Kyun ke aap ki privacy, hamari zimmedari.
Aaj hi order karein, planetdegirls dot P K.
```

## Step 3: One voiceover

- ElevenLabs connector, model `eleven_v3`, voice **Saira** (`hA0RyxVmITMttngSpcOF`) unless the owner names another voice.
- Make **one** voiceover. Make another only if the owner asks, or if a word is clearly mispronounced; then fix the spelling in Roman Urdu and say what you changed.
- Save it as `assets/voiceover.mp3` in the project. Find where each line starts and ends (FFmpeg `silencedetect`) and time the scenes to those points.

## Step 4: Build the video with HyperFrames

Follow the `hyperframes` skill's contract and work loop. Reel specifics:

- **1080 x 1920**, 30 fps. Keep all text and key content between **y 288 and y 1248** (check with `--safe-zone reels`), because Instagram and Facebook cover the top and bottom with their own buttons. Fill the area outside with brand colour or shapes, not content that matters.
- **One scene per voiceover line**, each its own sub-composition in `compositions/`, timed to the line it illustrates.
- **Brand look:** light backgrounds only (white, blush `#FDE6F1`, mist `#F6F1F3`), Playfair Display 500 for headlines (pink `#E82888` italic accents on key words), Plus Jakarta Sans for everything else (bundle `assets/fonts/PlusJakartaSans.ttf` with `@font-face`), deep rose `#B5126A` for buttons and stickers with white text. Text no smaller than 28 px.
- **Real product photos** in every product scene, several per reel, no two scenes with the same layout.
- **Icons where they help:** simple line icons in deep rose next to benefits: box (discreet packing), truck (delivery), lock (privacy), ruler (sizes), tag (price), heart, chat bubble (WhatsApp).
- **Captions:** short on-screen text for each line, numbers as digits.
- **End screen, always:** logo, "Aaj hi order karein", a few round product thumbnails, `planetdegirls.pk`, a deep rose "Shop now →" button, "WhatsApp / Call 0317 4342701" with a chat icon, and a short trust line ("Discreet packing · Ghar tak delivery"). Keep it on screen at least 2 seconds after the voice ends.
- **Music** only if the owner said yes in Step 1: soft, quiet under the voice (see the `media-use` skill).

Technical notes for this computer (Windows), and the errors already hit and fixed, are in `references/hyperframes-notes.md`. Read it before running the CLI.

## Step 5: Check, look, preview, render

1. `check --json --safe-zone reels` and fix every finding.
2. `snapshot` at a moment in every scene, and **look at each frame** before going on: empty bands, overlapping text, cut-off photos.
3. `preview --background` and give the owner the link, plus the HyperFrames desktop app (Framey) link if printed.
4. Render to `planet-de-girls-<topic>-reel.mp4` and confirm 1080 x 1920 and the right length with `ffprobe`. Rendering takes a few minutes; if the computer is low on memory, ask the owner to close other apps first.
5. Send the file to the owner and list what is in each scene.

## Corrections

Whenever the owner corrects anything about a reel, add it to this skill (or to the brand skill if it is about the brand in general), bump the plugin version, push to `fahadmughal66600/planetdegirls-skills`, then update the plugin on this computer (`claude plugin marketplace update planetdegirls-skills` and `claude plugin update planetdegirls@planetdegirls-skills`).

## Checklist before delivering

1. Brand skill loaded and followed; light mode; logo unchanged.
2. Script approved before the voiceover; one voiceover; Roman Urdu; numbers as words in the voice, digits on screen.
3. 20 to 35 seconds; scenes timed to the voice.
4. Text inside the reels safe zone, at least 28 px, no empty or broken frames in the snapshots.
5. Real product photos, icons on benefits, end screen with logo, website, Shop now and 0317 4342701.
6. Music only if the owner said yes this time.
7. Rendered MP4 checked and sent; any new correction saved to the skill.
