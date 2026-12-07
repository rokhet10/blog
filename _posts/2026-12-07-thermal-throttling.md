---
layout: post
title: "Why Your Gaming Laptop Needs a Break"
date: 2026-12-07
excerpt: "Ever wondered why your computer gets laggy if you've been playing a game for a long time? Or your phone slows down when you have too many apps open? This is due to thermal throttling. Here's how it works, why it's a big deal for edge AI, and how my research is trying to get ahead of it."
image: /assets/images/thermal/thermal1.jpg
image_alt: "A gamer on a hot laptop whose frame rate drops from 144 to 48 FPS after it heats up"
author: "Rohan Khetan"
---

Have you ever wondered why your computer gets laggy if you've been playing a game for a long time? Or your phone slows down when you have too many apps open? 

Your computer or phone isn't necessarily broken. It might actually be protecting itself.

This is called **thermal throttling**. It sounds like a bad thing, but it's really a safety feature. It keeps the chip and everything around it from getting damaged by too much heat.

## How does thermal throttling work?

You're playing a graphics-heavy video game, or running AI models. Your CPU and GPU are doing billions of operations every second. These operations use electricity, and a lot of that energy ends up as heat.

Normally, devices have cooling mechanisms to offset this heat, but sometimes, the heat is produced faster than the cooling system can remove it. 

Once it hits a certain threshold, the device steps in and lowers its **clock frequency**, which is how many cycles the processor runs per second. Fewer cycles means less power and less heat. It also means less work gets done.

That's the tradeoff. The device cools down, but your game gets laggy and apps run slower. 

## Why this matters for edge AI

In my [last post]({{ site.baseurl }}/2026/10/05/living-on-the-edge/), I talked about edge AI, which means running AI models directly on a device instead of sending everything to a remote server. Think autonomous robots, smart cameras, and drones.

So when you run multiple AI models on an edge device simultaneously, heat builds up. This may cause the device to throttle and lower the processing speed. 

For a game, that's annoying. For a rescue robot trying to find people in a collapsed building, it's a real problem. They need to respond quickly and *consistently*. We cannot count on a robot that suddenly slows down in the field.

## What if we didn't wait for it to overheat?

Right now, throttling is reactive. The device waits until it's too hot, then slows itself down, often pretty sharply.

But what if we could see it coming?

That's what I'm working on: a **thermal-aware scheduler** that keeps an eye on how hot the device is getting and adjusts the AI workload *before* throttling kicks in by adjusting its workload such as reducing the number of frames the AI models are asked to process. We cold also switch to a smaller model in addition to reducing the frame rate. 

![An overheating NVIDIA Jetson board next to a laptop comparing a device that runs until it throttles with a thermal-aware scheduler that adapts early](/assets/images/thermal/thermal2.jpg)

Once the device cools off, it can ramp back up.

I'm testing different scheduling approaches to see which one does the best job balancing temperature, model accuracy, and sustained performance. There's no single obvious answer. Every adjustment costs something, and the question is which costs are worth paying and when.

<span style="font-weight: 600;">Sometimes, the fastest way to finish the race is to not sprint the whole time.</span>
