<!--
  hi, source-code reader. you found the backstage.
  the header is an SVG drawn the same way my video-to-ascii shader draws frames.
  the card trick below works the way most card tricks do: you weren't watching the right thing.
-->

<p align="center">
  <img src="./header.svg" alt="LEO LI rendered in ASCII glyphs — Computer Engineering @ UWaterloo" width="100%">
</p>

<p align="center">
  <a href="https://leoli.dev"><img src="https://img.shields.io/badge/leoli.dev-take_a_leap-0d1117?style=for-the-badge&labelColor=79c0ff&logo=vercel&logoColor=0d1117" alt="portfolio"></a>
  <a href="https://www.linkedin.com/in/leojhli"><img src="https://img.shields.io/badge/linkedin-leojhli-0d1117?style=for-the-badge&labelColor=a5f3d0&logo=linkedin&logoColor=0d1117" alt="linkedin"></a>
  <img src="https://img.shields.io/badge/status-open_to_co--op-0d1117?style=for-the-badge&labelColor=f0b37e" alt="open to co-op">
</p>

<p align="center">
  <img src="https://media.tenor.com/zduaefgRHq4AAAAj/claude-claude-code.gif" width="48" alt="Claw'd">
  <br>
  <sub><i>First-year CompE at Waterloo. Ex-national-level swimmer, so I'm used to staring at a clock and shaving milliseconds.<br>
  I write C++ that goes fast, shaders that draw in text, and tools that make learning less painful.</i></sub>
</p>

---

### ⚫ the board

<table>
<tr>
<td>

```text
    A B C D E F G H J
 9  · · · · · · · · ·  9
 8  · · · · · · · · ·  8
 7  · · ● · ○ · ● · ·  7
 6  · · · · · · · · ·  6
 5  · ○ · · ● · · ○ ·  5
 4  · · · · · · · · ·  4
 3  · · ● · ○ · ● · ·  3
 2  · · · · · · · · ·  2
 1  · · · · · · · · ·  1
    A B C D E F G H J

 ● placed   ○ still reading the board
```

</td>
<td>

| move | project | the short version |
|:--:|---|---|
| **E5** ● | **BetaGo** | C++20 9×9 Go engine: MCTS, policy/value CNN, self-play. It gets tengen because it taught me the most. |
| **C7** ● | **Video → ASCII** | WebGL2/GLSL renderer: two-pass shaders, 6-region glyph matching, 500-column grids at 30 fps |
| **G7** ● | **leoli.dev** | React + Three.js portfolio you parkour through. Yes, there's a leap of faith. |
| **C3** ● | **CodeProof** | Hack the North: local AI programming tutor in a VS Code extension |
| **G3** ● | **CodingInUnity** | Unity/C# YouTube channel I've been running since 2020 |
| **E7** ○ | **Fast Multipole Attention** | undergrad research on efficient Transformer attention |
| **B5** ○ | **FirstRung** | internship finder for first-years (React, Workers, D1) |
| **H5** ○ | **Did You Even Listen** | Obsidian plugin: records the lecture, compares it with your notes, then asks you questions about them |
| **E3** ○ | **Taskbar Folders** | iOS-style app folders for the Windows 11 taskbar |

</td>
</tr>
</table>

<sub>Every ● sits on a star point. You can probably guess what I think a finished project is worth.</sub>

---

### ⏱️ `git log --perf`

```diff
  betago :: five 64-sim MCTS searches
- 312 ms
+ 115 ms      # 2.70× (liberty checks + board copies, rewritten)

  betago :: 32-move self-play
- 1.75 s
+ 0.91 s      # 1.94×

  swimming :: 20+ hrs/week in the pool, national level
+ turns out profiling is the same sport, just drier
```

---

### 🧰 `#include <leo.h>`

```cpp
namespace leo {
    using languages  = std::tuple<Cpp, Python, TypeScript, Java, CSharp, SQL>;
    using graphics   = std::tuple<WebGL2, GLSL, ThreeJS, Unity>;
    using ml         = std::tuple<PyTorch, MCTS, EfficientAttention>;
    using web        = std::tuple<React, Node, CloudflareWorkers>;

    constexpr auto obsessions = {"low-level perf", "ML systems", "GPU tricks",
                                 "how humans learn (and how models could)"};

    // currently in orbit around:
    //   UW Reality Labs · WATcloud · Waterloo Rocketry
}
```

---

### 🃏 pick a card

Look at the six cards below and pick one. **Don't click anything yet.** Say it out loud so you're committed.

```text
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│K    │ │Q    │ │J    │ │K    │ │Q    │ │J    │
│  ♠  │ │  ♥  │ │  ♣  │ │  ♦  │ │  ♠  │ │  ♥  │
│    K│ │    Q│ │    J│ │    K│ │    Q│ │    J│
└─────┘ └─────┘ └─────┘ └─────┘ └─────┘ └─────┘
```

<details>
<summary><b>🎩 got it? click and I'll take it away.</b></summary>
<br>

```text
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│K    │ │Q    │ │J    │ │K    │ │Q    │
│  ♣  │ │  ♦  │ │  ♠  │ │  ♥  │ │  ♣  │
│    K│ │    Q│ │    J│ │    K│ │    Q│
└─────┘ └─────┘ └─────┘ └─────┘ └─────┘
```

**Your card is gone.** ✨

<details>
<summary><sub>okay, but how?</sub></summary>
<br>
<sub>Look again. <b>Every</b> card changed. You only memorized yours, so you didn't notice the other five were swapped too.
That's misdirection: the hard part isn't the method, it's deciding what the audience looks at.
I think about UI and teaching the same way.</sub>
</details>
</details>

---

<p align="center">
  <code>.-.. . --- / .-.. ..</code>
  <br>
  <sub>a leftover from the Hack the North CTF. decode it, or just say hi.</sub>
</p>
