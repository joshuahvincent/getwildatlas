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
  <p>Animal Alphabet is the newest game in the Wild Atlas Game Den. Your child hears each letter's name and its sound, matched with animals they know and love. Learn first, then three quiz levels. No timers, no lives, no score. English only for now.</p>
</div>

Before children read, they get to know letters: what each one is called, and what sound it makes. We built Animal Alphabet on a few findings from early-literacy research, to support a child's first steps toward reading:

- Knowing letters is a building block of learning to read (National Early Literacy Panel, 2008).
- Teaching a letter's sound alongside its name works better than either alone (Piasta & Wagner, 2010).
- Children tend to know the letters in their own name first (Treiman & Broderick, 1998).

So in Animal Alphabet, every letter shows up big and little, together, with an animal your child will love. Tap the big letter to hear its name. Tap the little letter to hear its sound.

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

## Learn

Learn walks through the alphabet one letter at a time: the big and little letter, a real animal, and a tray of friends whose names start with the same sound. Press Play and it moves along on its own; any tap pauses it. If a letter is in your child's own name, it gets a star.

<div class="screenshot-row">
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-young.jpg" alt="The Learn screen for the letter D, with the lead animal, a tray of friend animals and a strip of letters.">
    <figcaption>Learn, for ages 5 and up.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-tiny.jpg" alt="The simpler Learn screen for a Tiny Explorer: one letter, a lead animal, two friends and a guide hand.">
    <figcaption>A simpler screen for under 5.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-name-star.jpg" alt="The Learn screen showing a letter that appears in the child's own name, marked with a star.">
    <figcaption>A letter from your child's name gets a star.</figcaption>
  </figure>
</div>

## Easy, Medium, Hard

Easy asks your child to pick the animal for a letter, or the letter for an animal, from two choices. Medium adds a third choice and matching little letters to big ones. Hard has four choices, in lowercase. Learn and Easy are always open; Medium and Hard open together once your child has finished a round.

<div class="screenshot-row">
  <figure>
    <img src="/assets/blog/animal-alphabet/quiz-easy.jpg" alt="Easy level: two answer choices, one animal to match to its letter.">
    <figcaption>Easy: two choices.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/quiz-medium.jpg" alt="Medium level: three answer choices, matching a little letter to the big letter.">
    <figcaption>Medium: three choices.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/finish.jpg" alt="The results screen at the end of a round, with a choice of level and Play Again.">
    <figcaption>Every round ends here.</figcaption>
  </figure>
</div>

There is no timer and no score. A wrong answer gets a gentle "Not quite. Try again!", and after a few tries the right answer lights up. Every child finishes every round.

## How we built it

**Matched by sound, not spelling.** Animals are paired by the sound their name starts with, so a cheetah doesn't go with C and a giraffe doesn't go with G. Most are living animals, and a few are from long ago, like the dinosaurs Utahraptor and Velociraptor. X is the one exception: no animal name begins with the X sound, so we use a name that ends in it, the red fox.

**Calm on purpose.** A miss is "try again," not a loss, so the game isn't built to sort children into fast and slow.

**Made for a grown-up to join.** Many children's apps work better with a grown-up alongside, so Play and the read-aloud voice are made to be used together on a lap, not handed off. That is a design choice, not a research finding.

## Who it's for

Wild Atlas has two age bands: Tiny Explorer (under 5) and Young Explorer (5 and up). The Tiny Learn screen is simpler, with one letter, one lead animal and two friends. Young Explorers get the full tray and a strip of letters. Which fits your child is your call, and we did not design the game to measure, diagnose or predict anything about an individual child. It plays in English whatever language the rest of the app is set to.

None of this is a promise that Animal Alphabet will get any one child reading sooner, or at all. Letter learning happens at very different paces, and no app controls for everything that shapes it. What the design does is put a letter's name and sound together, leave room for a grown-up to sit in, and give a child a reason to look closely at the alphabet that has nothing to do with a worksheet.

<p class="citation">National Early Literacy Panel. (2008). <em>Developing Early Literacy: Report of the National Early Literacy Panel.</em> National Institute for Literacy.<br>Piasta, S. B., & Wagner, R. K. (2010). Developing early literacy skills: A meta-analysis of alphabet learning and instruction. <em>Reading Research Quarterly, 45</em>(1), 8–38.<br>Treiman, R., & Broderick, V. (1998). What's in a name: Children's knowledge about the letters in their own names. <em>Journal of Experimental Child Psychology, 70</em>(2), 97–116.</p>

---

Animal Alphabet is live now in Wild Atlas 2.2.

<div class="cta-block">
  <h3>Download Wild Atlas</h3>
  <p>Free to download. Animal Alphabet is waiting in the Game Den.</p>
  <a class="cta-btn" href="https://apps.apple.com/us/app/wild-atlas/id6761081031">Download on the App Store</a>
</div>
