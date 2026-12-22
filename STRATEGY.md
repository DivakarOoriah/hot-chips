# Hot Chips: my design strategy

How I came up with Hot Chips, and why I made each choice.

**The one idea the game teaches:** no chip is best at everything. Speed, power, accuracy and cost pull against each other, so the fastest chip isn't always the best pick.

[Play the game](https://divakarooriah.github.io/hot-chips/) · [See the slides](Hot_Chips_Deck.pdf)

---

## The problem

I built this for a game design case. The client makes low-power AI chips that run on the device, with no cloud. Their buyers are engineering and product leaders at companies that make security cameras, machine vision systems and warehouse robots.

Most buyers don't buy right away. They buy months later. So the game's job is to make the chip brand the one they remember, by teaching them something true about chips in a few minutes.

```mermaid
flowchart LR
    A[Sees a post] --> B[Plays for 4 minutes]
    B --> C[Shares the score]
    C --> D[Months later, remembers the brand]
```

### What the game had to do

| Priority | The game needs to | How Hot Chips does it |
|---|---|---|
| Must | Take 3 to 6 minutes | 5 rounds × 48 seconds ≈ 4 minutes |
| Must | Teach one idea | No chip is best at everything |
| Must | Show speed, power, accuracy and cost | Miss −$25 · fragile break −$45 · overheat $50 or 7s · chip price |
| Must | Be learnable in under 30 seconds | Tutorial hand, and a Bloons style people already know |
| Must | Run in a web browser | It's one HTML file |
| Should | Teach by playing, not by a test | You place chips and see what happens |
| Should | Be worth playing on its own | Tap blast, rush waves, a best score to beat |
| Could | Let players build their own chip | Not built yet |
| Won't | Make the brand one of the chips | The brand is only the logo, so it teaches, not sells |

---

## The 5 steps I followed

```mermaid
flowchart LR
    S1[1. Idea] --> S2[2. Refine] --> S3[3. Storyboard] --> S4[4. Design doc] --> S5[5. Design, build, test]
    S5 -->|repeat| S5
```

I cut a full game development process down to what fits a prototype. I dropped the parts that are only for selling a real game, like app stores and beta launches. Steps 4 and 5 ended up merged: design, test, change, repeat.

---

## 1. Idea: how it changed

| Version | Idea | Why I changed it |
|---|---|---|
| V1 | Car race | It wasn't representative of the problems buyers actually face |
| V2 to 3 | Warehouse robots | Buyers see their own kind of problem |
| V4 to 5 | Tower defense lanes | Replayable, with no single right answer |
| V6 to 8 | Winding belt | Chips have to work together, not alone |

I learned from two games. **Plants vs Zombies** for pacing: an easy start, then tougher, then a big wave. **Bloons Tower Defense** for the map: a winding path with spots to place your defenders. Both are simple and easy to pick up in a few minutes.

---

## 2. Refine: my key choices

| Choice | Why (my words) |
|---|---|
| Warehouse robots, not race cars | "If they're a robot-making company, they'll be more inclined to play a game that's robot related, not racing." |
| Money is the only score | "Money incorporates all the misses." Speed, accuracy, power and cost all end up as money. |
| A missed box costs money, not the game | "I want it to be playable in the three to six minutes." If one miss ended the game, people would restart again and again. |
| The brand is the logo, not the winner | "We don't want it to be like an advertisement. We want them to get a lesson to take away from this." |
| Random events like a rush order | "I want it to be replayable, and to allow people to compete and get different scores, so there's not one set solution." |
| Power shows up as overheating | Fewer things to track in a short game, and a chip that runs too hot really does slow down or shut off. |
| Overheating costs money or time | "If the robot broke down, then you would have to pay someone to come and fix it." It has to hurt, or players just buy the strongest chip and keep fixing it. |

---

## 3. Storyboard: three rounds of sketches

| Storyboard | What it showed | What I learned |
|---|---|---|
| 1 | Pick robots at the start, then watch | Felt passive, so it needed something to do |
| 2 to 4 | Three ways to play: live switch, plan then watch, match the box | Tried different ways to make it interactive |
| 5 | Lanes, then a winding belt with 4 chip spots | Added a demo of how the chips aim, and a better end page |

---

## The core loop

```mermaid
flowchart LR
    P[Pick chips within your budget] --> Pl[Place them on the belt]
    Pl --> B[Boxes come in, some fragile]
    B --> Sc[Scan to earn, miss or break to lose]
    Sc --> Sw[Swap chips, next round is harder]
    Sw --> P
```

Repeat for 5 rounds. The goal is the most profit.

---

## 4 and 5. Design, build, test

I designed and tested 9 parts: map, chips, spawn, power, economy, pacing, onboarding, screen design and playtests.

### Map

One winding belt with 4 chip spots, each reaching two parts of the belt. Players have to think about which chip goes where, and it's easy to pick up at a booth.

### Chips

| Chip | Price | How it works | Its catch |
|---|---|---|---|
| Low (green) | $100 | Aims itself, hits 3 boxes for 1 damage and slows them | Breaks fragile boxes |
| Mid (blue) | $180 | Aims itself, steady 2 damage, safe on fragile boxes | Gets close to overheating |
| High (red) | $400 | You tap for a big blast, safe on fragile boxes | Slow reload and overheats fast |

### Boxes

Regular boxes have 2, 4 or 6 HP. Fragile boxes break if the cheap chip hits them (−$45). Without fragile boxes, the cheap chip would win every time. They're what tests accuracy: cheap and wide vs expensive and careful.

Box type and the gap between boxes are random. Rounds, belt speed and rush timing are fixed, so it starts easy and gets tougher.

### Economy: profit is the one score

```mermaid
flowchart TB
    Profit --- Scan["Scan a box: +$16 (revenue)"]
    Profit --- Miss["Miss a box: −$25 (speed)"]
    Profit --- Break["Break a fragile box: −$45 (accuracy)"]
    Profit --- Heat["Overheat: $50 or 7s wait (power)"]
    Profit --- Buy["Buy a chip: $100 / $180 / $400 (cost)"]
```

| Number | Why |
|---|---|
| $420 to start | Just enough for one red, so you see its trade-off fast |
| Trade-in gives back half | Your first pick matters, like a real chip buyer |
| Money carries over | Like a company, no fresh budget each quarter |
| Miss −$25 vs scan +$16 | One miss wipes out more than one good scan |

### Pacing and onboarding

- 5 rounds × 48 seconds ≈ 4 minutes. Each round has a faster belt, more boxes and tougher cargo, and the rushes get bigger.
- The goal shows at the start: scan each box to make money.
- A tutorial hand shows what to do, and players learn by placing chips.
- In my 4 playtests, players linked it to Bloons right away.

---

## Playtests: what I found, what I changed

| What I found | What I changed | Status |
|---|---|---|
| Red was too strong, players only picked red later on | Red overheats faster, long reload, $50 to repair, smaller range | Fixed |
| Once players learned the game, they picked green less (aiming was a lot of work) | Green aims itself, hits 3 boxes and slows them | Fixed |
| Blue's repair made it not worth buying | Blue gets close to overheating, but never breaks | Fixed |
| Cost and accuracy stayed hidden | Low chip visibly misses some boxes | Next |
| Players weren't sure how to make money | Goal line at the start, a demo, chip demos in the info button | Next |

What players said after playing:

- **What is the game teaching you?** "Combination of all of them and use them at places where they can shine."
- **With unlimited coins, would you buy four red chips?** "No, I wouldn't get all four."
- **Which chip was your MVP?** "Probably the red one because it hits all the boxes but it overheats faster."

---

## My major limitation

Green never makes the best mix. In my profit tests, 3 blue + 1 red missed 0 boxes, and swapping in green saved $80 but missed 9 boxes and cost about 370 coins. All blues on their own missed 20 to 24 boxes, so red is needed. The best mix only uses 2 of the 3 chips.

**My proposed fix:**

1. Add a rush of weak boxes that green handles best, cheaply.
2. Think about switching green back to rapid fire.
3. Playtest again, then set star scores so the top score needs all three chips.

### Also on my list

- A short video demo for each chip in the info section
- A tutorial that waits until you do each step
- Make it harder to remove a chip by accident
- Rethink trade-ins: should a bad pick cost you?
- Fix: moving a red chip sets off a blast
- A better end screen
- Let players build their own chip

---

## How I built it

I built the game with Gemini and used Claude to help plan the design and write prompts.

| Problem I hit | How I fixed it |
|---|---|
| Gemini kept overwriting my code | Saved and downloaded the code after each big change |
| Claude's art was too plain and changed too much at once | Used Claude to write the prompts and Gemini to build |
| Chip range and effects didn't scale with the screen | Set a fixed pixel size |
