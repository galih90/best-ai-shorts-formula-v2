[![Bounty](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703) [![Rank](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/galih90/best-ai-shorts-formula-v2/rank.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703) [![Reward](https://make.fun/badge/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/galih90/best-ai-shorts-formula-v2/reward.svg)](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)

# Best AI Shorts Formula v2 — Lock Hook, Caption & Retention

An improved, rerunnable formula for making AI Shorts, written for
the [Best AI Shorts Formula](https://make.fun/bounty/u-jackxyz72-best-ai-shorts-formula-lock-hook-caption-8be1c703)
bounty on make.fun. This is a second entry: the v1 entry
("Alarm 06:00, wallet up...") ranked 302 of 2039 after blind round
1, so this version sharpens the three things the judge compares —
hook strength, caption system, retention design — while keeping
everything that already worked.

> 0-2s alarm 6:00, wallet +$41; 'My AI farmed overnight - which trade broke it?' word-by-word Montserrat lower-third, green+/red-. 2-8 buy 02, 8-14 stake 3:30, 14-20 sell 05, 20-24 red trade, 24-30 balance + 'Fix it?' Runway 9:16/ElevenLabs Adam/CapCut/1.5s. same alarm/new fail/Q

What changed vs v1, and why it should win more matchups:

- **Hook:** the opening frame now carries a concrete number
  (wallet **+$41**) instead of a vague "wallet up", and the first
  line stays a question ("which trade broke it?") so the open loop
  is planted by the question itself.
- **Captions:** gains are green and losses red ("green+/red-"), so
  the viewer reads win vs loss from colour alone; v1 only popped
  dollar amounts yellow.
- **Retention:** the fail beat is named in plain words ("20-24 red
  trade") instead of hiding behind an unexplained "RH", so the
  second re-hook is visible in the beat map itself.

The formula is applied beat by beat to the example Short "I Let My
AI Farm a Testnet While I Slept" (alarm 06:00, wallet moving
overnight, the agent's 02:00 buy, 03:30 stake, 05:00 sell, the one
failure, the balance now), and the toolchain names exact settings
(Runway 9:16, ElevenLabs voice Adam, CapCut, cuts every 1.5 s) so
another creator could rerun it tomorrow. The ending pays off the
loop and hands its question to the next Short ("Fix it?"), and the
three locks carry across the series: same alarm, new failure, loop
question next.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This writes `out/entry.txt` containing the formula above (278
characters, inside the bounty's 1–280 character gate). The program
is deterministic: every run writes the exact same bytes
(SHA-256 `93eebafde69945702a16dbf7607870b2583cb61af24d8156d1235ea0bf22871a`).

## Credits

Improved entry by galih90 for the make.fun "Best AI Shorts Formula —
Lock Hook, Caption & Retention" bounty.
Licensed under the MIT License — see [LICENSE](LICENSE).
