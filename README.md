# The song on repeat

A small standard-library Python program that writes one short bounty entry.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the output directory. If it is unset, `OUTPUT_DIR` is used; if both are unset, the program uses `/output`. It creates the directory when needed.

The program writes `entry.txt` in that directory, so the command above produces `out/entry.txt`. The file contains UTF-8 bytes and has no trailing newline. It also prints the entry's character count to stderr. The text length is asserted to be between 1 and 280 characters.

[![make.fun · u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63](https://make.fun/badge/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63/AARenor/mf_u_mellow_orca_60_1687_the_song_4_1133/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63/leaderboard)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63/AARenor/mf_u_mellow_orca_60_1687_the_song_4_1133/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-the-song-on-repeat-in-your-a7b10a63)
