---
title: Ethical Web Design & Accessibility Standards
layout: base.njk
---

## Welcome to the Tech Issue Resource Guide

I built this guide because most web design tutorials treat accessibility and ethical UX as a checklist to run through right before launch. I wanted to start there instead. Whether you design websites, build them, or just use them, I hope you'll see how interface choices **include some people and lock others out**, and why accessible, transparent design makes the web better for everyone.


<figure class="hero-figure">
<img src="img/News1.png" alt="Colorful illustration of a computer showing people with different abilities, including wheelchair users, surrounded by accessibility icons like an eye, a speaker, a keyboard, and a phone."> 
</figure>

### How to Use This Guide
Before you read on, use the "Experience this as" bar at the top of the page to view this site the way others might. Switch between **Typical, Low vision, Red-green color blind, and Keyboard only** to see how contrast, color cues, and focus states shape what a visitor can do.

* **[Start the Zotero Guide →](/11ty-model-litz/zotero.html)** — Explore the research behind this resource, drawn from my public Zotero library on ethical web design, accessibility standards, and the responsible use of AI in design. Use it to check my claims or keep reading on a topic that interests you.

* **[Review AI Usage →](/11ty-model-litz/ai-use.html)** — See how I used Claude and Gemini to build this site, what each tool helped with, and what I decided, wrote, and changed myself.

---

### Start With One Core Idea
> **Accessibility isn't an edge case.** Whether someone is navigating with a screen reader, browsing in bright sunlight on a phone, or tabbing through a form without a mouse, clear structure and honest design remove friction for every visitor.


<h3>Try a Small Interactive Demo</h3>
<p>This counter is a short vanilla JavaScript example. Select the button to add five to the count. It works with a mouse, touch, or the keyboard (Tab to the button, then press Enter or Space).</p>

<is-land on:visible>

  <div id="counter" v-scope="{ count: 0 }">
    <p>Count: <span v-text="count"></span></p>
    <button @click="count += 5">Add five</button>
  </div>

  <template data-island>
    <script type="module">
      import { createApp } from './js/petite-vue.js'
      createApp().mount('#counter')
    </script>
  </template>

</is-land>


