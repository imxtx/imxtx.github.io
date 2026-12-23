---
layout: page
title: Projects
permalink: /projects/
nav: true
nav_order: 3
projects:
  - title: PhyAVBench
    url: https://imxtx.github.io/PhyAVBench/
    image: /assets/img/projects/phyavbench.webp
    description: Does boiling water sound different when a kettle is 10% full or 80% full? Compare real and generated videos to hear how well models capture the physics of sound.
    link_text: Explore the benchmark
  - title: Awesome Controllable Speech Synthesis
    url: https://imxtx.github.io/awesome-controllable-speech-synthesis/
    image: /assets/img/projects/speech-library.png
    description: Search curated papers and daily arXiv additions on controllable text-to-speech. Filter by year or topic, from prosody to emotion and voice cloning.
    link_text: Browse the paper library
---

<div class="projects row">
  {% for project in page.projects %}
    <div class="col-12 col-md-6 mb-4">
      <a class="card project-card h-100" href="{{ project.url }}">
        <img class="card-img-top" src="{{ project.image | relative_url }}" alt="">
        <div class="card-body d-flex flex-column">
          <h2 class="card-title">{{ project.title }}</h2>
          <p class="card-text">{{ project.description }}</p>
          <span class="mt-auto">{{ project.link_text }} <i class="fa-solid fa-arrow-up-right-from-square ml-1" aria-hidden="true"></i></span>
        </div>
      </a>
    </div>
  {% endfor %}
</div>
