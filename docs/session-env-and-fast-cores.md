# Session defaults from a file, and a game's threads on the fast cores

Two opt-in pieces of `droiddeck-session` for phones the automatic choices do not fit. Both were
written for, and measured on, a TECNO LH7n (Helio G99: two Cortex-A76 and six Cortex-A55,
Mali-G57 MC2 through the Vulkan bridge, Android 14) whose picture goes to a 854x480 screen.

## `/root/.droiddeck-session.env`

`KEY=VALUE` lines in that file of the guest (on the phone:
`files/linuxfs/root/.droiddeck-session.env`) become defaults for the session:

- a line that is empty, starts with `#`, or whose key has anything but letters, digits and `_`
  is skipped;
- a variable the app already set wins: the file only fills what is unset;
- each one taken is logged as `== session.env: KEY=VALUE`;
- the file is read once, by the outer invocation (not when `DD_INSIDE` is set).

It is for settings the app has no switch for, on a phone where one cannot be typed at each
start. The file is not shipped: the app writes the session's scripts at each start but leaves
this one alone.

## `DD_FAST_CORES=1`

A helper started with the session (Python, in the script itself, since the app installs a fixed
list of files). Every two seconds it

- finds the processes Steam started for a game, by `SteamGameId=` in their environment (a full
  scan of `/proc` every third round);
- ranks their threads by CPU time and puts the busiest ones, as many as there are fast cores, on
  the cores with the highest `cpu_capacity` (a thread enters at 35 % of a core and stays down
  to 10 %);
- widens the affinity mask of a game thread that keeps it off the fast cores (checked every
  fifth round);
- keeps `$XDG_RUNTIME_DIR/fast-cores.game` while a game runs, so that whatever boosts the Steam
  UI from outside the session can stand back.

It logs `thread N on the fast cores` and `widened`. It costs about 1.7 % of a core.

Why: Brawlhalla (291550) gives its main thread cores 0-1,4, all slow ones on this phone. There
it ran 0.95 G instructions a second; on a fast core, 3.24 G. Its visible loading went from
about four minutes to about two. The whole start to its menu did not get shorter (about 4.8
minutes): the rest is one thread in FEX's translated code, already on a fast core.

## What the Steam UI needed on a Mali-G57

`cef_log.txt` had `EGL_BAD_CONFIG`: with the bridge and ANGLE on Vulkan, Chromium gets no EGL
surface and composites every frame on the CPU. ANGLE on GL is chosen automatically only from
Mali architecture 14; this GPU is 9, and it is steady there too (eight identical captures of an
idle Home, and eight with the side menu open).

Frames a second inside Steam Home's animations (intervals under 180 ms after a pad press):

| Session | fps |
| --- | --- |
| 1280x720, ANGLE on Vulkan (as shipped) | 3.7 |
| the same with the CPU's clock raised, or the helper on the fast cores | 3.7 |
| `DD_VKBRIDGE_CEF_VULKAN=1` | 6.5 |
| `DD_VKBRIDGE_CEF_ANGLE=gl`, 1280x720 | 12 |
| the same at 854x480 | 16.5 |
| with `DD_STEAM_UI_LITE=1` | 19.5 |
| with the GPU kept at 846 MHz and `uclamp.min` 50 for the app, from outside | 25 to 28 |

`gamescope_composite_force=0` made no difference. The last row is not the session's doing: on
this phone the GPU's governor stays at 390 MHz under the UI's load, and a root script raises its
floor while the app is in front. With a game running the `uclamp` floor costs frames (47-50 fps
against 52-57 in Brawlhalla's menu, small threads crowding the two fast cores), which is what
`fast-cores.game` is for. At 46 °C at the case the phone throttles and the UI is at 21-22 fps.

The file that gives these on this phone:

```
DD_VKBRIDGE_CEF_ANGLE=gl
DD_STEAM_UI_LITE=1
DD_FAST_CORES=1
```

Not tried: a match in a game, desktop mode, lowering the virtual Deck pad's 250 Hz reports
(`CSteamController`'s threads take about half a slow core at all times).
