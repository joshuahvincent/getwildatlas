---
layout: layouts/post.njk
title: "Animal Alphabet: A New Letters Game in Wild Atlas"
status: draft
date: 2026-12-04
author: Wild Atlas
excerpt: "Animal Alphabet is a new Game Den game: every letter from A to Z, big and little, with an animal for each. Learn the letters, then play quiz rounds."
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

Animal Alphabet is a new game in the Wild Atlas Game Den. It has every letter from A to Z, shown big and little, with an animal for each letter. Your child learns the letters, then plays quiz rounds at three levels. It plays in English, whatever language the rest of the app is set to.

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

Learn goes through the alphabet one letter at a time. Tap the big letter to hear its name, and the little letter to hear its sound. Each letter comes with an animal, like A for Alligator, and a few more animals whose names start with the same sound. A letter that is in your child's name gets a star.

<div class="screenshot-row">
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-young.jpg" alt="The Learn screen for the letter D, with a Dalmatian, a tray of other animals and a strip of letters.">
    <figcaption>Learn: D is for Dalmatian.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/learn-name-star.jpg" alt="The Learn screen showing a letter that appears in the child's own name, marked with a star.">
    <figcaption>A letter from your child's name gets a star.</figcaption>
  </figure>
</div>

## Easy, Medium and Hard

In the quiz, your child picks the animal for a letter, or the letter for an animal. Easy has two choices, Medium has three and also matches little letters to big ones, and Hard has four. Learn and Easy are always open. Medium and Hard open once your child has finished a round.

<div class="screenshot-row">
  <figure>
    <img src="/assets/blog/animal-alphabet/quiz-easy.jpg" alt="Easy level: two answer choices, one animal to match to its letter.">
    <figcaption>Easy: two choices.</figcaption>
  </figure>
  <figure>
    <img src="/assets/blog/animal-alphabet/quiz-medium.jpg" alt="Medium level: three answer choices, matching a little letter to the big letter.">
    <figcaption>Medium: three choices.</figcaption>
  </figure>
</div>

There is no timer and no score. If an answer is wrong, the game says "Not quite. Try again!"

<div class="cta-block">
  <h3>Download Wild Atlas</h3>
  <p>Animal Alphabet is in the Game Den.</p>
  <a class="cta-btn" href="https://apps.apple.com/us/app/wild-atlas/id6761081031">Download on the App Store</a>
</div>
