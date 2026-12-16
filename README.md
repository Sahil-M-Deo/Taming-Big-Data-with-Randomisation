# What's Trending? Taming Big Data with Randomisation

**WiDS 6.0** · Mentor: Sahil Deo · Co-mentor: Parth Vartak

Suppose you want to know, right now, which hashtags are trending on a social network. Storing everything and counting exactly works for a few minutes of data, then runs out of memory.

This project builds a live trending-hashtags engine using **randomised data structures**. They give slightly wrong answers in exchange for using a tiny, fixed amount of memory, and probability tells us exactly how wrong. By the end you will have your own dashboard showing what is trending as it happens.

## Schedule

One week is released at a time. Each week has a **theory sheet** (PDF) and a **notebook** that runs in Google Colab.

| Week | Topic | Theory sheet | Notebook |
|---|---|---|---|
| 0 | Python, NumPy and probability | [Released](week0/Week0_Theory_Python_NumPy_Probability.pdf) | [Open in Colab](https://colab.research.google.com/github/Sahil-M-Deo/Taming-Big-Data-with-Randomisation/blob/main/week0/Week0_Python_NumPy_Probability.ipynb) |
| 1 | Streams and reservoir sampling | Coming soon | Coming soon |
| 2 | Bloom filters | Coming soon | Coming soon |
| 3 | Count-Min sketch and Misra–Gries | Coming soon | Coming soon |
| 4 | Flajolet–Martin and HyperLogLog | Coming soon | Coming soon |
| 5 | Going live: sliding windows and the trending dashboard | Coming soon | Coming soon |

Expect about 5–6 hours a week, plus 2–3 optional hours for those who want to go deeper.

## How to work through a week

1. Read the week's **theory sheet** first, all of it (sections marked optional can wait).
2. Open the week's **notebook** in Colab with its *Open in Colab* button, then `File → Save a copy in Drive` so you have your own editable copy.
3. Keep the default **CPU** runtime. Nothing in this course needs a GPU.
4. Run the setup cell, then work through the drills in order.
5. Post your weekly check in the group. If you are stuck, or spot anything unusual in the data, ask there too.

## Week 0

| File | What it is |
|---|---|
| [Theory sheet](week0/Week0_Theory_Python_NumPy_Probability.pdf) | Python for C++ programmers, NumPy, memory, and the probability the rest of the course relies on |
| [Notebook (open in Colab)](https://colab.research.google.com/github/Sahil-M-Deo/Taming-Big-Data-with-Randomisation/blob/main/week0/Week0_Python_NumPy_Probability.ipynb) | The drills: real Bluesky data, NumPy, and simulations of the probability in the theory sheet |
| [Setting up your own machine](setup/Week0_Setup_Your_Machine.pdf) | Optional but recommended: WSL, Python, VS Code and git on your laptop |

## Getting updates

New weeks appear in this repository. If you cloned it (see the setup guide), fetch them with:

```bash
cd Taming-Big-Data-with-Randomisation
git pull
```
