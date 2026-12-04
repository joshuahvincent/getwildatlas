---
layout: layouts/post.njk
title: "Animal Alphabet: Letters and Real Animals, Built to Be Calm"
status: draft
date: 2026-12-04
author: Wild Atlas
excerpt: "Animal Alphabet is the newest game in the Game Den: letter names and sounds, taught together, one real animal at a time, with no timer and no score."
permalink: /blog/animal-alphabet/
coverImage: /assets/blog/animal-alphabet-cover.jpg
thumbImage: /assets/blog/thumbs/animal-alphabet.jpg
tags: [product, games]
---

<style>
  .tldr {
    background: rgba(194, 90, 44, 0.07);
    border-left: 3px solid var(--accent);
    border-radius: 0 8px 8px 0;
    padding: 1rem 1.25rem;
    margin: 1.5rem 0 2rem;
  }
  .tldr-label {
    font-family: "Fredoka", system-ui, sans-serif;
    font-weight: 700;
    font-size: 0.85rem;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--accent);
    margin-bottom: 0.3rem;
  }
  .tldr p { margin: 0; font-size: 0.95rem; }

  .screenshot-row {
    display: flex;
    gap: 1rem;
    margin: 2rem 0;
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    scroll-snap-type: x mandatory;
    padding-bottom: 0.5rem;
  }
  .screenshot-row figure {
    flex: 0 0 auto;
    width: 220px;
    margin: 0;
    scroll-snap-align: start;
  }
  .screenshot-row figure img {
    width: 100%;
    border-radius: 16px;
    box-shadow: 0 4px 24px rgba(42, 33, 24, 0.15);
  }
  .screenshot-row figcaption {
    margin-top: 0.5rem;
    font-size: 0.8rem;
    color: var(--muted);
    font-style: italic;
    text-align: center;
  }

  .screenshot-single {
    margin: 2rem auto;
    max-width: 280px;
  }
  .screenshot-single img {
    width: 100%;
    border-radius: 20px;
    box-shadow: 0 6px 32px rgba(42, 33, 24, 0.18);
    display: block;
  }
  .screenshot-single figcaption {
    text-align: center;
    margin-top: 0.6rem;
    font-size: 0.85rem;
    color: var(--muted);
    font-style: italic;
  }

  .video-container {
    margin: 2rem auto;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 6px 32px rgba(42, 33, 24, 0.18);
    background: #1a1a1a;
    max-width: 300px;
    aspect-ratio: 9/16;
  }
  .video-container video {
    width: 100%;
    height: 100%;
    display: block;
    object-fit: cover;
  }
  .video-placeholder {
    max-width: 300px;
    margin: 2rem auto;
    background: #E9DCC2;
    border-radius: 20px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--muted);
    font-style: italic;
    font-size: 0.9rem;
    text-align: center;
    padding: 3rem 2rem;
    aspect-ratio: 9/16;
  }

  .infographic {
    margin: 2.5rem 0;
  }
  .infographic img {
    width: 100%;
    border-radius: 12px;
    display: block;
    box-shadow: 0 2px 16px rgba(42, 33, 24, 0.1);
  }
  .infographic figcaption {
    text-align: center;
    margin-top: 0.6rem;
    font-size: 0.85rem;
    color: var(--muted);
    font-style: italic;
  }

  .float-left-image {
    float: left;
    width: 220px;
    margin: 0.25rem 1.5rem 1rem 0;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 2px 16px rgba(42, 33, 24, 0.12);
  }
  .float-left-image img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 12px;
  }
  .clearfix::after {
    content: "";
    display: table;
    clear: both;
  }
  @media (max-width: 500px) {
    .float-left-image {
      float: none;
      width: 100%;
      margin: 0 0 1.25rem;
    }
  }

  .hook-callout {
    background: var(--ink);
    color: #fff;
    border-radius: 14px;
    padding: 1.5rem 1.75rem;
    margin: 2rem 0;
    text-align: center;
  }
  .hook-callout p {
    margin: 0;
    font-size: 1.1rem;
    line-height: 1.55;
    color: rgba(255,255,255,0.92);
  }
  .hook-callout strong {
    display: block;
    font-family: "Fredoka", system-ui, sans-serif;
    font-size: 1.35rem;
    color: #fff;
    margin-bottom: 0.5rem;
    line-height: 1.25;
  }

  .citation {
    font-size: 0.8rem;
    color: var(--muted);
    margin-top: -0.75rem;
    margin-bottom: 1.25rem;
  }

  .counting-steps {
    background: #fff;
    border: 1px solid var(--rule);
    border-radius: 12px;
    padding: 1.25rem 1.5rem;
    margin: 1.5rem 0 2rem;
  }
  .counting-steps ol {
    margin: 0;
    padding-left: 1.5rem;
  }
  .counting-steps li {
    margin-bottom: 0.6rem;
    font-size: 0.97rem;
  }
  .counting-steps li strong {
    color: var(--accent);
  }
  .counting-steps li:last-child { margin-bottom: 0; }

  .cta-block {
    background: linear-gradient(135deg, #C25A2C 0%, #E8834A 100%);
    border-radius: 16px;
    padding: 2rem 1.5rem;
    text-align: center;
    margin: 2.5rem 0 1rem;
    color: #fff;
  }
  .cta-block h3 {
    color: #fff;
    margin: 0 0 0.5rem;
    font-size: 1.4rem;
    font-family: "Fredoka", system-ui, sans-serif;
  }
  .cta-block p { color: rgba(255,255,255,0.85); margin: 0 0 1.25rem; font-size: 0.95rem; }
  .cta-btn {
    display: inline-block;
    background: #fff;
    color: #C25A2C;
    font-family: "Fredoka", system-ui, sans-serif;
    font-weight: 700;
    font-size: 1rem;
    padding: 0.75rem 2rem;
    border-radius: 50px;
    text-decoration: none;
  }
  .cta-btn:hover { background: #FFF5E1; text-decoration: none; }
</style>

<div class="tldr">
  <div class="tldr-label">TL;DR</div>
  <p>Animal Alphabet is the newest game in the Wild Atlas Game Den. It pairs letter names and sounds together, one at a time, each matched with a real animal. Start with Learn, then try Easy; Medium and Hard open up as your child plays. No timers, no lives, no score. English only for now.</p>
</div>

There is a particular kind of pointing that happens before a child can read: a finger on a cereal box, on a street sign, on the first letter of their own name, asking what it says and whether it is the same letter as theirs. That pointing is the whole idea behind Animal Alphabet. We built a game around it instead of waiting for it to happen on its own.

## What It Is

Animal Alphabet sits second in the Game Den, right where your child would reach for it after the game they already know.

<div class="screenshot-row">
  <figure>
    <img src="/assets/blog/animal-alphabet/game-den.jpg" alt="The Wild Atlas Game Den with Animal Alphabet as the second game card.">
    <figcaption>Animal Alphabet in the Game Den.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/landing.jpg" alt="Animal Alphabet's landing screen, showing Learn, Easy, Medium, and Hard.">
    <figcaption>Learn, then three levels.</figcaption>
  </figure>
</div>

Like the other games in the Den, it opens on a simple choice: Learn, or one of three levels. Every letter and every animal is open from the start, with nothing to buy. Learn and Easy are always open; Medium and Hard open together once your child has finished a round at any level.

## Learn

In Learn, your child moves through the alphabet one letter at a time. The big letter and the little letter sit side by side. Tap the big letter and you hear its name; tap the little letter and you hear the sound it makes. Under the letter is a real animal to go with it, and a tray of other animal friends whose names start with that same sound (X is the one letter where the name ends with it instead).

<div class="screenshot-row">
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-young.jpg" alt="The Learn screen for a Young Explorer: the big and little letter, a lead animal, a full tray of friend animals, and a strip of letters along the bottom.">
    <figcaption>Learn, for a Young Explorer (5 and up).</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-tiny.jpg" alt="The Learn screen for a Tiny Explorer: a single letter tile, a lead animal, two friend animals, and a guide hand pointing to what to tap next.">
    <figcaption>Learn, for a Tiny Explorer (under 5).</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-name-star.jpg" alt="The Learn screen showing a letter that appears in the child's own name, marked with a star.">
    <figcaption>A letter from your child's own name gets a star.</figcaption>
  </figure>
</div>

Press Play and the app walks the whole alphabet on its own, one letter after another, and any tap pauses it so your child can linger. If a letter happens to be in your child's own name, it gets a small star on screen. Children tend to know the letters in their own name before any others, so we built the game to notice when one shows up.

## Easy, Medium, Hard

From Learn, the three quiz levels follow. Easy asks your child to pick the animal, or the letter, with two choices on screen. Medium raises that to three choices and adds matching the little letter to the big one. Hard goes to four choices, in lowercase, and adds matching the big letter to the little one.

<div class="screenshot-row">
  <figure>
    <img src="/assets/blog/animal-alphabet/quiz-easy.jpg" alt="Easy level: two answer choices, one animal to match to its letter.">
    <figcaption>Easy: two choices.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/quiz-medium.jpg" alt="Medium level: three answer choices, including a question matching the little letter to the big letter.">
    <figcaption>Medium: three choices.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/finish.jpg" alt="The results screen at the end of a round, with an option to change level or play again.">
    <figcaption>Every round ends here, whatever the score.</figcaption>
  </figure>
</div>

There is no timer and no score. A wrong answer gets a gentle "Not quite, try again," and after a few tries the right answer lights up on its own. A right answer gets a cheer. Every child finishes every round, which is the point: Animal Alphabet is not built to sort children into fast and slow.

## Why We Built It This Way

A few choices sit underneath the game, and we think they are worth saying out loud.

**Letter name and sound, together.** A letter has a name and a sound, and both come up in the game. We put the name on the big letter and the sound on the little one, so a child meets both together rather than one at a time.

**A real animal, matched by sound, not spelling.** Animals are paired by the sound a name starts with, not how it's spelled, which meant leaving a few favorites out of their usual letter (a cheetah doesn't belong with C, a giraffe doesn't belong with G, once you're going by sound). Most are living animals, and a few are from long ago, like the dinosaurs Utahraptor and Velociraptor. X is the one honest exception: no animal name begins with the X sound, so we use a name that ends in it, the red fox.

**Your child's own name comes first.** Children tend to learn the letters in their own name before any others, which is part of why we built the star.

**Calm on purpose.** No timers, no lives, no score. A miss is "try again," not a loss.

**Built to be used with a grown-up.** Many children's apps work better with a grown-up alongside, so Play and the read-aloud voice are made to be used together on a lap, not handed off.

To be plain about the one claim we're willing to make here: knowing letters is a building block of learning to read. Nothing more specific than that.

## Who It's For

Wild Atlas groups children into two bands: Tiny Explorer, under 5, and Young Explorer, 5 and up. Animal Alphabet's Learn screen follows that same split. A Tiny Explorer gets a simpler screen: one letter, one lead animal, two friends, and a guide hand pointing to what comes next. A Young Explorer gets the full screen: the whole tray of friends and the complete strip of letters across the bottom, with Easy showing two choices either way.

Which band fits your child on a given day is your call, not ours. We made two Learn screens so the younger one has fewer things on it at once; we did not design Animal Alphabet to measure, diagnose or predict anything about an individual child. It plays in English whatever language the rest of the app is set to.

## A Note on the Research

Letter knowledge in early childhood is one of the more studied corners of literacy research, and it's where our one claim comes from: a 2008 report from the National Early Literacy Panel found that knowing letters is one of the early skills linked to how a child goes on to read. A meta-analysis by Piasta and Wagner (2010) found that teaching a letter's sound alongside its name works better than either alone, which is the whole shape of our Learn screen. Treiman and Broderick's 1998 study on what children know about the letters in their own name is why ours get a star. Play and the narration are also built for a grown-up and a child together rather than a child alone, which is a design choice, not a research finding.

<p class="citation">National Early Literacy Panel. (2008). <em>Developing Early Literacy: Report of the National Early Literacy Panel.</em> National Institute for Literacy.<br>Piasta, S. B., & Wagner, R. K. (2010). Developing early literacy skills: A meta-analysis of alphabet learning and instruction. <em>Reading Research Quarterly, 45</em>(1), 8–38.<br>Treiman, R., & Broderick, V. (1998). What's in a name: Children's knowledge about the letters in their own names. <em>Journal of Experimental Child Psychology, 70</em>(2), 97–116.</p>

None of this is a promise that Animal Alphabet will get any one child reading sooner, or at all. Letter learning happens at very different paces for different kids, and no app controls for the many things that shape that. What the design does do is put letter name and sound together instead of apart, make room for a grown-up to sit in, and give a reason to look closely at the alphabet that has nothing to do with a worksheet.

---

Animal Alphabet is live now in Wild Atlas 2.2.

<div class="cta-block">
  <h3>Download Wild Atlas</h3>
  <p>Free to download. Animal Alphabet is waiting in the Game Den.</p>
  <a class="cta-btn" href="https://apps.apple.com/us/app/wild-atlas/id6761081031">Download on the App Store</a>
</div>
