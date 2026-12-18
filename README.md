<p align="center">
  <a href="https://xznon.online">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="./assets/drive.png">
      <img src="./assets/drive.gif" width="100%" alt="XZNON · Shivalik Singh. A red coupe with a ’22 plate races toward a city at sunset.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://xznon.online"><strong>xznon.online</strong></a> &nbsp;·&nbsp;
  <a href="https://xznon.online/ideas.html">Notebook</a> &nbsp;·&nbsp;
  <a href="https://xznon.online/resume.html">Résumé</a> &nbsp;·&nbsp;
  <a href="mailto:shivaliksinghsolanki@gmail.com">Email</a>
</p>

**Hey, I’m Shivalik.** I’m an AI and software engineer in India. At Liradolf, I build computer vision systems for factory inspections. After hours, I like making things I can watch, play with, or take apart. Lately that’s meant [reconstructing images from fewer pixels](https://github.com/XZNON/z-sampling) and building a [steampunk shop where you crack open strange artifacts to pay the rent](https://youtu.be/MgZ19baW9QI).

The **22** on that plate is for 2022, the year I put [100 little cars on a JavaScript highway](https://github.com/XZNON/automaticCarJs). Each had five sensor rays and a tiny neural network. I’d save the brain of the car that got the furthest, hit refresh, and watch 99 slightly different versions of it try to beat it. That’s how I got into ML.

Near the end of college, I realised I was spending more time thinking about what I *could* build than building it. Here’s what happened when I started finishing things.

## Pick a cartridge

<p align="center">
  <a href="https://github.com/XZNON/RAG_based_youtube_bot"><img src="./assets/you-bot.png" width="32%" alt="01 · You-Bot"></a>
  <a href="https://github.com/XZNON/Fluid-dynamics"><img src="./assets/flow.png" width="32%" alt="02 · Fluid Dynamics"></a>
  <a href="https://github.com/XZNON/night-at-the-museum"><img src="./assets/curator.png" width="32%" alt="03 · The Last Curator"></a>
</p>

**[01　You-Bot](https://github.com/XZNON/RAG_based_youtube_bot)**　Ask a YouTube video a question without leaving the tab. The extension finds the relevant parts of the transcript before it answers. At its peak, **1,000 people** used it.

**[02　Fluid Dynamics](https://github.com/XZNON/Fluid-dynamics)**　Give it a picture of a shape, pick air or water, and watch the wake form. I built a 2D lattice Boltzmann solver in Python with NumPy and a Warp GPU backend.

**[03　The Last Curator](https://github.com/XZNON/night-at-the-museum)**　A pear is missing from a painting. Go inside and get it back. I built the first playable adventure with TypeScript, Three.js, and Howler.

## What I’m chasing

We sent **223 messages** about [Agent-X OS](https://github.com/Legend101Zz/Agent-X-OS). We got **zero buyers**. We’d worked out how a business could check an AI agent’s work. I wish we’d spent more time finding someone who wanted to hand that work over in the first place. We open-sourced the code and shut it down.

I want to build a company around something I’d miss if it disappeared. With **KnowScroll**, I’m starting with a habit I know embarrassingly well. I open my phone for five minutes and lose an evening. So I’m building a feed of short videos that teach me something, with sources I can follow when I get curious.

<details>
<summary><strong>Under the hood</strong> · My tools and contribution history</summary>

I use **Python, YOLO, and OpenCV** for inspection work. A lot of the job is figuring out why a perfectly good part got flagged.

For agents, I like working close to the tools. In [CHAMBER](https://github.com/XZNON/CHAMBER), I wired **LangGraph** and **Gemini** into a terminal through **MCP** so the agent could read files, run code, and correct itself.

For games, I use **TypeScript and Three.js** in the browser and **C# and Unity** for [XR](https://youtu.be/MgZ19baW9QI).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/XZNON/XZNON/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" alt="A snake traces my GitHub contribution history" src="https://raw.githubusercontent.com/XZNON/XZNON/output/github-contribution-grid-snake.svg">
</picture>

**Last 7 days on WakaTime**

<!--START_SECTION:waka-->

```txt
TypeScript   7 hrs 33 mins         ████████▓░░░░░░░░░░░░░░░░   35.16 %
Other        4 hrs 41 mins         █████▒░░░░░░░░░░░░░░░░░░░   21.77 %
Markdown     3 hrs 41 mins         ████▒░░░░░░░░░░░░░░░░░░░░   17.16 %
Text         1 hr 50 mins          ██░░░░░░░░░░░░░░░░░░░░░░░   08.56 %
YAML         1 hr 17 mins          █▒░░░░░░░░░░░░░░░░░░░░░░░   05.99 %
```

<!--END_SECTION:waka-->

</details>

<details>
<summary><strong>Bonus round</strong> · Drive car #101</summary>

You’re in the middle lane. Five rays fan out from your car. A reading of **0** means the ray reached its full length without hitting anything. The closer the obstacle, the closer the reading gets to **1**.

<img src="./assets/sensors.png" width="100%" alt="Sensor readings from left to right. L2 0.44, L1 0.22, center 0.72, R1 0.00, R2 0.15.">

The inner rays **L1**, **C**, and **R1** point into the three lanes. Which one has a clear path?

<details>
<summary>← Steer left</summary>

**Try again.** L1 picked up the corner of another car. You’d get 78% of the way down that ray before hitting it.

</details>

<details>
<summary>↑ Hold steady</summary>

**Try again.** That 0.72 is the strongest signal of the five. There’s a car just 42 pixels ahead.

</details>

<details>
<summary>→ Steer right</summary>

**You found the gap.** R1 went all 150 pixels without a hit. R2 saw the edge of the road. Enjoy the view.

<img src="./assets/after-hours.png" width="100%" alt="A driver and a cat sit on the roof of the red car, watching shooting stars over the city.">

The [sensor](https://github.com/XZNON/automaticCarJs/blob/main/sensor.js) measures the fraction of the ray travelled. The [car](https://github.com/XZNON/automaticCarJs/blob/main/car.js) subtracts it from one before passing it to the neural network.

</details>
</details>

---

<p align="center">
  <em>Immer vorwärts, niemals zurück.</em><br>
  <a href="https://www.linkedin.com/in/shivalik-solanki-2ab233207">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://x.com/XZNON_">X</a> &nbsp; · &nbsp;
  <a href="https://leetcode.com/u/XZNON/">LeetCode</a><br>
  <a href="mailto:shivaliksinghsolanki@gmail.com">shivaliksinghsolanki@gmail.com</a>
</p>
