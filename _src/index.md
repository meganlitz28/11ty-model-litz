---
title: Ethical Web Design & Accessibility Standards
layout: base.njk
---

## Welcome to the Tech Issue Resource Guide

Most web design tutorials treat accessibility and ethical UX as a final compliance checklist—something you run through right before launch. This guide flips that script. Built for designers, developers, and everyday web users, it walks through **how interface choices either include or lock people out**, and why accessible, transparent design makes the web better for everyone.


<figure class="hero-figure">
<img src="img/News1.png" alt=" "> 
</figure>

### How to Use This Guide
Before you dive into the reading, try out the **"Experience this as"** bar at the top of the page. Switch between **Typical**, **Low vision**, **Red-green color blind**, and **Keyboard only** modes to feel firsthand how visual contrast, color cues, and focus states change the way a site works.

* **[Start the Guide →](/11ty-model-litz/guide/)** — Walk through the history of web accessibility standards, untangle common design myths (like whether accessibility limits creativity), and learn how to spot deceptive UI patterns.
* **[Explore the Gallery →](/11ty-model-litz/gallery/)** — See annotated, side-by-side examples of real-world interface issues alongside ethical, accessible fixes.
* **[Review AI Usage →](/11ty-model-litz/ai-usage/)** — Read a transparent breakdown of how AI tools assisted in drafting, coding, and testing this resource.

---

### Start With One Core Idea
> **Accessibility isn't an edge case.** Whether someone is navigating with a screen reader, browsing in bright sunlight on a phone, or tabbing through a form without a mouse, clear structure and honest design remove friction for every visitor.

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


