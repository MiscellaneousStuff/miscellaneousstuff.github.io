---
layout: post
comments: true
title:  "Superhuman League of Legends AI by 2027 (Part 5 - Patch 26.19: Initial 5v5)"
excerpt: "Now we train 5v5 agents on patch 26.19"
date:   2026-12-13 00:00:00
tags: ["League of Legends", "Machine Learning", "Reinforcement Learning", "porting"]
---

## Table of Contents

* TOC
{:toc}

## Overview

It's been a month since [part 4](https://miscellaneousstuff.github.io/2026/11/13/superhuman-league-of-legends-part-4-brokenwings-5v5.html)
and we've now began implementing a simulator of the modern game (patch 26.19).

This part has been quite difficult compared to the previous ones due to the enormity of the game
and a good lesson in scoping.

The long and short of it is we ported over the Brokenwings server's existing behaviour
to work with the 26.19 game client using a intermediate translation layer, which surprisingly
just works?