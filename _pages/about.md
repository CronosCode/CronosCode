---
layout: lab
title: CronosCode — Daniel Branysh
permalink: /
description: Daniel Branysh runs large AI models on one desk-sized box in Austin and writes down what works. Recipes, measurements, and notes from a software engineer learning in public.
---

<nav class="chapters shell" aria-label="On this page">
  <a href="#top">start</a><a href="#numbers">numbers</a><a href="#research">research</a><a href="#recipes">recipes</a><a href="#lately">lately</a><a href="#work">day job</a><a href="#about">about</a><a href="#begin">say hello</a>
</nav>

<section class="hero shell" id="top" aria-labelledby="hero-title">
  <p class="eyebrow">Daniel Branysh · Austin, TX</p>
  <span class="badge"><span class="dot" aria-hidden="true"></span>1× ASUS Ascent GX10 · 128 GB unified memory</span>
  <h1 id="hero-title">Big models on a desk.<br>One box, <em>honest</em> notes.</h1>
  <p class="intro">I'm a software engineer and data science grad student. At home I run open models on a single GB10 machine, wire small agents around them, and write down what worked, what didn't, and how fast it went.</p>
  <div class="actions">
    <a class="button" href="#recipes">Read the recipes <span aria-hidden="true">→</span></a>
    <a class="button ghost" href="#lately">What's new</a>
    <a class="text-link" href="https://github.com/CronosCode">GitHub <span aria-hidden="true">↗</span></a>
  </div>
</section>

<section class="section shell" id="numbers" aria-labelledby="numbers-title">
  <p class="eyebrow"><span class="num">01</span>The setup, in numbers</p>
  <h2 id="numbers-title">Small lab. <em>Real</em> models.</h2>
  <p class="lede">No rack, no cluster. One quiet box on a desk is enough to serve a 120-billion-parameter model to my family and still have room to experiment.</p>
  <div class="stats">
    <div class="stat"><b>1</b><span>ASUS Ascent GX10 with an NVIDIA GB10 chip</span></div>
    <div class="stat"><b>128<small>GB</small></b><span>unified memory shared by CPU and GPU</span></div>
    <div class="stat"><b>120<small>B</small></b><span>parameters in the largest model I serve locally</span></div>
    <div class="stat"><b>0</b><span>cloud GPUs rented to run it</span></div>
  </div>
  <p class="box-note">// Speeds below are marked "measuring" until I've run a fair benchmark. I'd rather post no number than a flattering one.</p>
</section>

<section class="section shell" id="research" aria-labelledby="research-title">
  <p class="eyebrow"><span class="num">02</span>Research &amp; study</p>
  <h2 id="research-title">Where the <em>why</em> comes from.</h2>
  <p class="lede">Before the home lab, there was research and a lot of math. These are the threads I keep pulling on.</p>
  <div class="research-grid">
    <article class="paper">
      <div class="meta"><span>IEEE · UT Permian Basin</span><span>Undergraduate research</span></div>
      <h3>Lightweight intrusion detection for ad-hoc vehicle networks</h3>
      <p>Machine learning that spots attacks, including Sybil attacks, on networks of moving vehicles and edge devices, while staying cheap enough to run on the device itself. Recognized by faculty at UTPB for the research.</p>
      <ul class="tags"><li>NSL-KDD</li><li>anomaly detection</li><li>edge ML</li><li>security</li></ul>
      <!-- TODO(Daniel): add the paper's DOI or IEEE Xplore link here as <a class="read" href="...">Read the paper ↗</a> -->
    </article>
    <div class="stack">
      <article class="paper">
        <div class="meta"><span>Writing · Medium</span><span>Jul 2024</span></div>
        <h3>Multi-head self-attention, and why you need the math</h3>
        <p>A walk through the linear algebra behind attention, the piece every modern language model is built on.</p>
        <a class="read" href="https://medium.com/@danielbranysh/multi-head-self-attention-and-why-you-need-the-math-a622b036e80f">Read on Medium ↗</a>
      </article>
      <article class="paper">
        <div class="meta"><span>CU Boulder · MS Data Science</span><span>Graduating May 2027</span></div>
        <h3>Graduate study</h3>
        <p>Bayesian statistics, computer vision, and large language models, with a data mining project on sensor data for safer hiking and camping calls.</p>
      </article>
    </div>
  </div>
</section>

<section class="section shell" id="recipes" aria-labelledby="recipes-title">
  <p class="eyebrow"><span class="num">03</span>Recipes</p>
  <h2 id="recipes-title">Things I set up, <em>step by step.</em></h2>
  <p class="lede">Each recipe is something I actually ran on my own hardware: what it runs on, the stack, how it performed, and when. Write-ups are being added one at a time.</p>
  <ol class="recipes">
    <li class="recipe">
      <span class="idx">01</span>
      <div>
        <h3>Serving gpt-oss-120b to the family from one GX10</h3>
        <p>A private chat for the people in my house, running entirely on local hardware behind a sign-in.</p>
        <span class="spec">GX10 · GB10 · 128 GB · Ollama · Open WebUI · Cloudflare</span>
      </div>
      <span class="measure"><b>measuring</b>tokens / sec</span>
      <span class="when">Dec 2026<br><span class="status live">live</span></span>
    </li>
    <li class="recipe">
      <span class="idx">02</span>
      <div>
        <h3>Shipping a static site on Cloudflare Workers</h3>
        <p>How <a href="https://humann.ai">humann.ai</a> went from a 404 to live: deploy the files, not just the Worker, then add a newsletter signup.</p>
        <span class="spec">Cloudflare Workers · static assets · Buttondown</span>
      </div>
      <span class="measure"><b>$0</b>hosting per month</span>
      <span class="when">Nov 2026<br><span class="status live">live</span></span>
    </li>
    <li class="recipe">
      <span class="idx">03</span>
      <div>
        <h3>A one-file dashboard for local agents</h3>
        <p>Agents post their status to a tiny web page, so I can see at a glance what ran, what found something, and what's gone quiet.</p>
        <span class="spec">Python standard library · SQLite · systemd · Tailscale</span>
      </div>
      <span class="measure"><b>0</b>dependencies</span>
      <span class="when">Dec 2026<br><span class="status live">live</span></span>
    </li>
    <li class="recipe">
      <span class="idx">04</span>
      <div>
        <h3>Picking local models for everyday agent work</h3>
        <p>Trying smaller, faster models for agents and keeping the big one for conversation. Notes on fit, speed, and quality as they come in.</p>
        <span class="spec">Qwen · gpt-oss-120b · Gemma · Ollama</span>
      </div>
      <span class="measure"><b>measuring</b>side by side</span>
      <span class="when">Dec 2026<br><span class="status wip">in progress</span></span>
    </li>
    <li class="recipe">
      <span class="idx">05</span>
      <div>
        <h3>First fine-tune: teaching a small model something new</h3>
        <p>Learning how training really changes a model's weights, starting with a parameter-efficient fine-tune on a small open model.</p>
        <span class="spec">PyTorch · Hugging Face · LoRA · GX10</span>
      </div>
      <span class="measure"><b>planned</b>first run</span>
      <span class="when">Up next<br><span class="status next">next</span></span>
    </li>
  </ol>
</section>

<section class="section shell" id="lately" aria-labelledby="lately-title">
  <p class="eyebrow"><span class="num">04</span>Lately</p>
  <h2 id="lately-title">What changed <em>recently.</em></h2>
  <ul class="lately">
    <li><time datetime="2026-12">Dec 2026</time><div><b>Started learning fine-tuning</b><span>Moving from running models to changing them: training loops, adapters, and what actually happens to the weights.</span></div></li>
    <li><time datetime="2026-12-03">Dec 3, 2026</time><div><b>Agent dashboard is up on the GX10</b><span>One page where every local agent reports in. The groundwork for more always-on helpers.</span></div></li>
    <li><time datetime="2026-12-01">Dec 1, 2026</time><div><b>humann.ai links to the family chat</b><span>One easy address to share instead of explaining ports and IPs.</span></div></li>
    <li><time datetime="2026-11-30">Nov 30, 2026</time><div><b>humann.ai is live</b><span>Static site on Cloudflare Workers with a newsletter signup.</span></div></li>
    <li><time datetime="2026-11">Nov 2026</time><div><b>The GX10 arrives</b><span>A desk-sized Grace Blackwell machine with 128 GB of unified memory. The home lab begins.</span></div></li>
    <li><time datetime="2025-08">Aug 2025</time><div><b>Started the MS in Data Science at CU Boulder</b><span>Bayesian methods, vision, and language models, finishing May 2027.</span></div></li>
  </ul>
</section>

<section class="section shell" id="work" aria-labelledby="work-title">
  <p class="eyebrow"><span class="num">05</span>Day job</p>
  <h2 id="work-title">Systems that <em>hold up.</em></h2>
  <p class="lede">The home lab is the night shift. By day I build and run production software.</p>
  <div class="job-grid">
    <article class="job">
      <div class="meta">Now · Austin</div>
      <h3>Senior Software Engineer, H-E-B</h3>
      <p>Building and running production software for one of Texas's best-loved grocers.</p>
      <ul class="tags"><li>Python</li><li>Kubernetes</li><li>GitOps</li></ul>
    </article>
    <article class="job">
      <div class="meta">Before · Dallas–Fort Worth</div>
      <h3>American Airlines</h3>
      <p>Modernized ticketing systems, built event-driven services, and improved cloud observability.</p>
      <ul class="tags"><li>Java</li><li>Spring Boot</li><li>Kafka</li></ul>
    </article>
    <article class="job">
      <div class="meta">Always</div>
      <h3>Mentoring &amp; tutoring</h3>
      <p>Academic tutoring and helping other developers get unstuck. Explaining a thing is the best test of knowing it.</p>
      <ul class="tags"><li>Python</li><li>algorithms</li><li>math</li></ul>
    </article>
  </div>
  <a class="more-link" href="https://www.linkedin.com/in/daniel-branysh-software-engineer/">Full experience on LinkedIn ↗</a>
</section>

<section class="section shell" id="about" aria-labelledby="about-title">
  <div class="about-grid">
    <figure class="portrait">
      <img src="{{ '/assets/img/State_fair_serfie.jpg' | relative_url }}" alt="Daniel Branysh smiling at the state fair" width="993" height="2223" loading="lazy" decoding="async">
      <figcaption>Engineer by trade. Curious by default.</figcaption>
    </figure>
    <div class="about-copy">
      <p class="eyebrow"><span class="num">06</span>About</p>
      <h2 id="about-title">Hi, I'm Daniel<span class="accent">.</span></h2>
      <p>I live in Austin, Texas, with a background in computer science, software engineering, and data science. I like the space where solid engineering meets a good question.</p>
      <p>CronosCode is where I keep the work and the notes. The goal is simple: get good at running, measuring, and eventually training models on hardware I own, and show the work along the way.</p>
      <p>Away from the keyboard you'll find me in the gym, on a trail, or planning the next mountain.</p>
      <div class="facts">
        <span><small>Home base</small>Austin, Texas</span>
        <span><small>Studying</small>MS Data Science, CU Boulder</span>
        <span><small>Rule</small>Stay curious. Keep building.</span>
      </div>
    </div>
  </div>
</section>

<section class="begin shell" id="begin" aria-labelledby="begin-title">
  <h2 id="begin-title">Running models at <em>home</em> too?</h2>
  <p>Start with recipe 01, or just say hello. I'm always glad to compare notes on hardware, models, and what's worth the effort.</p>
  <div class="actions">
    <a class="button" href="#recipes">Start with recipe 01 <span aria-hidden="true">→</span></a>
    <a class="button ghost" href="mailto:danielbranysh@gmail.com">Email me</a>
    <a class="text-link" href="https://www.linkedin.com/in/daniel-branysh-software-engineer/">LinkedIn <span aria-hidden="true">↗</span></a>
  </div>
</section>
