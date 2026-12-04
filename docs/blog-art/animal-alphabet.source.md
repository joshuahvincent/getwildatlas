# animal-alphabet and wild-atlas-2-2 thumbnails, covers and screens: source

- Made 2026-12-04 by the 2.2 blog session (Claude), no image generation.
- Inputs: real screenshots from a Debug build of Wild Atlas 2.2 (build 68, commit 8f51b09da) on an iPhone simulator (1170x2532), seeded demo profiles "Mia" (Young Explorer) and "Leon" (Tiny Explorer). No real child data.
- Post screens: `assets/blog/animal-alphabet/*.jpg` and `assets/blog/wild-atlas-2-2/*.jpg`, resized to 640 px wide, JPEG q86.
- Thumbnails (720x480, `assets/blog/thumbs/`) and covers (1200x630): Pillow composite of three tilted rounded phone cards with soft shadows on the blog's peach gradient (same house style as kid-insights). Alphabet uses learn-young, learn-d, quiz-easy-correct; release uses home-labels, landing, kid-insights-games.
- The composite script was a one-off and is not kept in this repo; the layout is described here so it can be rebuilt. Replace the screens with App Store build captures if a later build changes the UI.
- Cost: none.
