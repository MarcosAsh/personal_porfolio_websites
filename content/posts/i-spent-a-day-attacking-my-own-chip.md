---
title: "I spent a day attacking my own chip with AI. Every serious bug was in code I had only tested."
subtitle: "76 confirmed problems, 44 false alarms, and a check that passed 1,000 random trials with eight holes in it."
date: 2026-12-02
originally: "https://marcosashton.substack.com/p/i-spent-a-day-attacking-my-own-chip"
---
![the hardened die, each cell coloured by its RTL module](/chronicle/img/i-spent-a-day-attacking-my-own-chip-1.png)

A month ago I wrote that coding is not a solved problem, and far more people read it than I expected. Most of the questions were about one paragraph near the end, where I said I had turned AI agents against my own claims and that every serious problem they found was in code I had only tested. That paragraph was short on detail, so here are the numbers.

**What “proved” and “tested” mean here**

The chip is my entry for Jane Street’s protocol emulator competition. It bit-bangs protocols like UART and I2C from firmware, and a small kernel on the chip refuses any program whose timing it cannot certify.

Some of the design is proved. A solver has shown that a claim holds for every input on every cycle, for all time. The main one is that if the kernel accepts a program, that program never misses a deadline.

The rest is tested. I ran it many times with random inputs and it passed. Going into this I thought the tested half was in decent shape.

**The setup**

On 30 September I ran ten rounds of attacks in one day. Each agent had the same job: find something I claim about this chip that is false.

There were two rules. A finding only counted if it came with a reproducer, a test that fails on my code. And anything rated high or medium severity then went to two more agents whose only job was to refute it.

**What came back**

120 findings arrived with a reproducer. The refuters threw out 44 of them. That left 76 confirmed, of which 9 were high severity and 18 were medium. I count per finding as filed, so one bug can appear twice.

All 27 of the high and medium ones were in code that was only tested. There were none in the code that was proved.

The one that stung was the self-check. It is a piece of firmware that watches the edges on a pin and raises an interrupt when the timing is off. It had passed 1,000 randomised trials, and I trusted it. It had eight holes. In one of them, a pulse that arrived just after a check went unseen.

I think I know why the random trials missed them. A random test spreads its effort evenly, and these holes sat in narrow windows of timing. An attacker reads the code and aims for the window. After a redesign the self-check went through 724,000 independent fuzz cases with nothing found, and part of it is now proved.

**The proofs were not innocent either**

This is the part I left out last time, and it is less flattering.

Before I added the refuters, earlier rounds found 37 places where my proof work claimed more than it had proved. The kind of thing I mean: a first version of the per-firmware proof passed with every one of its cover points unreached. I had held the start signal high when it should have been a single pulse, so the solver never reached any of the states the proof made claims about. A proof about states that never happen passes every time.

The fix is a second proof that is supposed to fail. Each lemma now has a weakened copy with one false claim added, and CI checks that the solver finds the counterexample. If the broken copy passes too, the original was proving nothing.

So a proof protects exactly what the theorem says, and I had been careless about saying it. The documentation now lists each claim next to what it assumes, and that list is long.

**The agents were wrong a lot**

44 of 120 is more than a third. Without the refuters I would have spent the day fixing bugs that did not exist.

The checkers were not safe either. An agent wrote the tool that found a real timing bug in Raspberry Pi’s example I2C code, which I filed upstream. That same tool had three high severity soundness bugs, in each of two review rounds, before it was right.

**What I do differently now**

I use agents to attack far more than I use them to build. A wrong attack costs me one refuter run. A right one arrives with a failing test attached, which is the most useful form a bug report can take.

For anything that has to be correct, I ask what would catch it if it were wrong. If the answer is “a random test I wrote myself”, I now assume there are holes I have not found.

Most software cannot be proved the way a small chip can. The cheap half of this still carries over. Ask for a reproducer with every finding, and give a second agent the single job of proving the first one wrong. In my case that second step removed 44 false alarms in a day.

The self-check still bothers me a little. I had looked at that code, it had a thousand green runs behind it, and I would have shipped it.
