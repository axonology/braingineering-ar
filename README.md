# Braingineering AR – starter web app

A browser-based AR viewer for the Braingineering cards. Students open a link on their own phone (iPhone or Android), with nothing to install. The app recognises each card from its artwork and shows that card's 3D model sitting on the card. If they scan the cards of a set one after another, it unlocks a combined pathway model.

It is built on two free, open-source libraries:
- **MindAR** recognises and tracks the card images.
- **three.js** draws the 3D models.

## What's in the folder

```
index.html                  the whole app (camera, tracking, pathway unlock)
config/cards.json           one entry per card: its name, its target number and its model file
config/pathways.json        the pathways the app can unlock, cards listed in the direction of information flow
targets/card-images/        your 17 card images, numbered in the order they must be compiled
targets/targets.mind        (you make this, see step 2)
models/cards/*.glb          one model per card (you export these from Blender, see step 3)
models/pathways/*.glb       one combined model per pathway
```

If a model file is missing, the app shows a spinning placeholder with the card's name instead. That means you can test the tracking before any models exist.

## Step 1 – Put the project on the web (free, about 15 minutes)

Phones only allow camera access on pages served over **https**, so the simplest host is GitHub Pages:

1. Create a free account at github.com.
2. Make a new **public** repository called `braingineering-ar`.
3. Click **Add file → Upload files** and drag in everything from this folder, keeping the folder structure.
4. Go to **Settings → Pages**, set *Source* to `Deploy from a branch`, choose `main` and `/ (root)`, then save.
5. After a minute or so the app is live at `https://YOUR-USERNAME.github.io/braingineering-ar/`.

Turn that address into a QR code and print it on the rules sheet or the box. It's the one QR code the game needs.

## Step 2 – Make the image targets file

1. Open the MindAR image compiler: https://hiukim.github.io/mind-ar-js-doc/tools/compile
2. Drag in **all** the images from `targets/card-images/` **in numerical order** (01, 02, 03 …). The order matters: image 1 becomes target 0, image 2 becomes target 1, and so on, which must match `targetIndex` in `config/cards.json`.
3. Click **Start**. When it finishes, check the feature points shown on each image (see the tip below). Then click **Download** and save the file as `targets/targets.mind`.

**Adding a new card later:** add its image to the end of the list, add an entry at the end of `cards.json` with the next `targetIndex`, and recompile with all the images.

**Tip – cards that look alike.** Every cranial nerve card shares the same frame and the same brain schematic, so most of what tells them apart is the cartoon on the right. Test those cards in particular. If the app mixes two of them up, the cheapest fix is to make the part that differs more distinctive, for example by adding a unique coloured pattern or icon in one corner. Bright, high-contrast, detailed artwork tracks best. Large flat areas of the same colour track worst.

## Step 3 – Export models from Blender

For each card:

1. Put the model's centre at the world origin, with "up" facing +Z if you want it to stand up off the card.
2. Keep it light: aim for **under 50,000 triangles** and **under about 3 MB**. A Decimate modifier is fine for this.
3. Go to **File → Export → glTF 2.0**, choose the `.glb` format, tick **Apply Modifiers**, and under *Data → Compression* tick **Draco** (this makes files much smaller).
4. Save it as `models/cards/<id>.glb`, where `<id>` is the card's `id` in `cards.json` (e.g. `optic-nerve.glb`).

The app centres each model automatically and scales it to about the card's width. Change `scale` in `cards.json` if one looks too big or too small.

**Pathway models** work the same way, saved as `models/pathways/<id>.glb`. They're the place to tell a story: for example, show the eye, optic nerve, chiasm, LGN and visual cortex together, with a glowing pulse travelling along the route. The app plays any animation saved in the file, so you can keyframe the pulse in Blender and it will run on the card.

Please check the licence of Brain for Blender before you publish models made from it, and credit it as the licence asks.

## Step 4 – Test

- **On a laptop:** run `npx serve .` inside the folder and open `http://localhost:3000`. Browsers let `localhost` use the webcam without https.
- **On a phone:** open your GitHub Pages address, tap **Start camera**, and point the phone at a card from 20–40 cm away.
- Print test cards on **matte** stock. Gloss reflections are the most common reason tracking drops out.

## How the pathway unlock works

- Each newly recognised card is added to a scan sequence, which is shown as chips at the bottom of the screen.
- As soon as every card in the sequence belongs to one pathway and at least `minCards` cards (normally 3) have been scanned, a **Show … pathway** button appears. If more than one pathway fits, there's a button for each.
- Tapping it shows the combined model on whichever card from that pathway the camera is pointed at.
- If the cards were scanned in the same order as `pathways.json` lists them (the direction information flows), a banner says *in flow order*. You could tie a bonus point to this.
- The sequence clears after 60 seconds with no new card (`SEQUENCE_TIMEOUT_MS`), or when you tap **Clear sequence**.

The app only ever tracks one card at a time (`maxTrack: 1`). Tracking several cards at once is possible but drains phone batteries and is much less stable, and scanning cards one after another works better with the flow of the game.

## Where to go next (ask Claude for help with any of these)

- A **3D-viewer mode** for each card using a link like `?card=optic-nerve`, so the model can be spun with a finger without tracking. This is handy for revising away from the cards.
- Tap a part of the model to show its label.
- A simple lock so the full pathway model is only revealed after the group has agreed on the set, so the app checks the answer rather than giving it away.
- Anonymous usage logging (which cards get scanned, how often) for your evaluation study, if you have ethics approval.
