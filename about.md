---
layout: default
title: About the Project
permalink: /about/
---

<div class="container">
  <section class="page">

    <div class="eyebrow">THE VISION</div>
    <h1>About the <span class="highlight">Project.</span></h1>

    <p class="intro">
      This project explores the possibilities of movement
      and interaction in virtual reality through a parkour experience.
    </p>

    <h2>About Me</h2>

    <p>
      My name is <strong>Karina Antoniu</strong>. I am a student at the
      <strong>National University of Science and Technology Politehnica Bucharest</strong>,
      currently spending an exchange semester at the
      <strong>Technical University of Darmstadt (TU Darmstadt)</strong> in Germany.
      I am passionate about virtual and augmented reality, especially the way they
      change how we move, interact and perceive space. Alongside VR/AR, I am deeply
      interested in artificial intelligence in all its forms, from machine learning
      to large language models (LLMs), and in the places where AI and immersive
      technologies meet.
    </p>

    <p>
      I am building this VR parkour game to experience interaction in virtual reality
      first-hand: to explore how movement, touch and the player's own body can shape
      the way a virtual world is navigated and felt.
    </p>

    <h2>The Concept</h2>

    <p>
      The game is built on the VR locomotion parkour provided by the TU Darmstadt
      HCI Lab: a timed course along a winding road, where the player has to pass
      through banners, collect coins and solve small object interaction tasks along
      the way. The task is to design a new locomotion technique, a new way of moving
      through this world, and to see how fast and how accurately players can complete
      the course with it.
    </p>

    <p>
      My answer is <strong>origami locomotion</strong>. Instead of walking, flying or
      teleporting, the player folds the world itself like a sheet of paper. With the
      two controllers they place one pin on their own position and one on the place
      they want to reach; bringing the hands together folds the road like an accordion
      until the destination arrives at their feet. The player never moves, the world
      does, which keeps the experience grounded and comfortable.
    </p>

    <p>
      The origami theme continues in the coins. A coin is not collected by simply
      touching it: each coin becomes one fold of a paper figure, folded by hand with
      the controllers. When enough coins are gathered, the finished figure (a paper
      airplane, a fox face, a golden swan and more) comes to life and flies into the
      player's coin bag. The creative direction draws inspiration from
      <em>Alice in Wonderland</em> and the visual language of origami: a world that
      bends, folds and surprises.
    </p>

    <h2>The Goal</h2>

    <p>
      The goal is to create an engaging VR experience where movement, exploration
      and challenging gameplay come together, and to find out whether an unusual,
      hands-on way of moving can feel natural, precise and comfortable in a headset.
      In particular, the project aims to:
    </p>

    <ul style="color: var(--muted); padding-left: 25px; margin-bottom: 20px; max-width: 760px;">
      <li>design a locomotion technique that is fast enough for a timed parkour, yet avoids motion sickness by never moving the player's body;</li>
      <li>make every interaction physical and readable, with clear previews, guidance, sounds and haptic feedback;</li>
      <li>turn coin collection into a small reward of its own, without letting it slow down or distort the measured locomotion;</li>
      <li>keep the original course, its tasks and its time and data recording intact, so the technique can be compared fairly.</li>
    </ul>

    <h2>Technology</h2>

    <p>
      The project is developed in <strong>Unity 6</strong> with the
      <strong>Meta XR SDK</strong> and tested on a <strong>Meta Quest 3S</strong>.
      The world folding runs in custom shaders that bend the entire course on the GPU,
      while the paper figures are simulated as flat, foldable pieces that follow the
      player's hands in real time.
    </p>

    <h2>The Development Process</h2>

    <p>
      Every feature is first built and tested in a small sandbox scene, then brought
      into the real parkour course, and finally tested in the headset before it is
      accepted. Many ideas changed along the way: the first valley fold was replaced
      by the accordion fold after it felt strange in VR, and the coin figures evolved
      from one full swan per coin, to one figure per section, to a continuous chain
      of figures across the whole course.
    </p>

    <p>
      This journal documents the entire journey, including the design decisions,
      technical experiments, failed attempts and discoveries that shape the final
      experience. Follow it week by week in the
      <a href="{{ '/devlog/' | relative_url }}" class="highlight">weekly updates</a>.
    </p>

  </section>
</div>
