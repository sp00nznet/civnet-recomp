# Bringing up CivNet: every wall so far

The layout is Space Bucks': `ne_link` lifts CIVNET.EXE with SMEDSNET.DLL (the
network layer it imports) and TIMERDLL.DLL (which it loads, for its timer
callback) into one tree, with pcrecomp's own code map (an IDA one until
`ne_codemap.py` matched it). The nine data DLLs
(CIVDATA0-6, CIVENG0-1) only carry resources and are loaded as they are.
Nearly all of this went into pcrecomp's Win16 host (PRs #179 and up).

1. **Names and purges.** Wine's 16-bit `.spec` files name the imports
   (`work/win16_imports.json`, built at lift time by pcrecomp's
   `wine_spec_to_json.py` and never committed; it began as IDA's `.idt` files,
   which agree on every ordinal CivNet imports); 36 more purges came from the Windows 3.1
   prototypes (comm ports, carets, ToolHelp, a few GDI/USER).
2. **WinG by GetProcAddress.** The game loads WING.DLL itself; the host's WinG
   shims are handed out as host thunks (`runtime/civnet.c`).
3. **The multimedia timer.** `timeSetEvent` was missing (ERR_TIMERSETFAILED),
   and the movie player waits for its callback without pumping messages, as an
   interrupt would allow. Callbacks are delivered from `recomp_tick`
   (RECOMP_IRQ: lifted function entries and loop back-edges).
4. **Resource tags.** Like PF Magic's games, the data asks for resources by a
   4-letter tag ("STRG", "SPRT") that records map to numeric types. CivNet's
   records are in DLLs it LoadLibrary's, and each DLL numbers its types from
   0x7F01, so tags resolve per module. The host also ran out of resource
   handles at 512.
5. **Windows.** Real child and pop-up windows with their own geometry
   (`real_windows`): the movie was drawn at 0,0 and over the menu bar.
   `WM_DESTROY` reaches the game (`destroy_message`), which unlinks a window
   from its parent there; without it a parent's child list became a loop.
   `GetClassWord(GCW_CBWNDEXTRA)` answered 0, and a subclassed control called
   itself until the host stack ran out.
6. **32-bit offsets.** The movie blit writes `es:[edi]` past 64 KB of its WinG
   surface; the 16-bit memory accessors cut the offset to 16 bits, and only the
   top 128 rows showed. The lifter marks those accesses (ADDR32).
7. **Text.** `EnumFontFamilies` (the game looks for its font, CIVFONTS.FON),
   `GetTextExtentPoint` (unanswered, a dialog came out 8,619 pixels wide),
   `ExtTextOut`, `GetTextAlign`; and `GetFreeSystemResources`, whose 0 brought
   up a "low memory" warning at every start.
8. **The map.** It opened black: every terrain and unit sprite is cut from one
   sheet, CvPc 2001 in CIVDATA4, and the host served CIVDATA0's #137 instead.
   An integer resource id came with an empty name string, which sent the
   lookup into the DLL's "name table" (really its tag records). The records
   themselves are [00 00][0C 00][type][id][tag], type and id before the tag
   (`resource_tags = 2`). Found by following the tile renderer (seg021 DBF6)
   to the sprite objects, whose data pointers the sheet cutter left NULL.
9. **Leader name and autosave.** DefWindowProc got 16:16 pointers as flat ones
   (a crash in the leader-name box); OpenFile ignored OF_CREATE, so the
   autosave failed and its error box blocked the first turn.

10. **Windows off the frame.** The game screen came up black: `MapWindowPoints`
    went through the real desktop, not the guest's 640x480 screen.
11. **Its own controls.** CivNet builds its text boxes, statics and scroll bars
    on Windows' own classes, so the host now gives it real ones.
12. **Pop-ups.** They are children of the frame here, and Windows doesn't
    activate children: the city-name box sat under the map with no keyboard.
    The host stacks and activates them itself. The game also disables its frame
    behind a dialog, which took the mouse from the dialog; the frame now turns
    input away without being disabled.
13. **Saves.** `_hwrite` was a stub. Then files came out at 19 MB: the
    compressor divides selectors by 8 to subtract huge pointers, as Windows
    spaces them. Hence `--selector-step 8` and `.selector_step = 8`.
14. **Minutes in.** Window handles, WinG surfaces and DCs were never given
    back, and a reused memory block took a new selector each time. The 65th
    surface or the 256th window ended the game. All are recycled now.
15. **Stray lines** across the reports: the pen position of a WinG DC was
    never kept, so every line started at 0,0.
16. **Sound.** Nothing was missing for the effects (`sndPlaySound` on 13 WAVs);
    every test run had been muted and logged nothing. The music is MCI
    `cdaudio`, TMSF, one `PLAY FROM track TO track+1 NOTIFY` at a time;
    pcrecomp's `win16/cdaudio` answers it from a CUE. At a track's end the
    game only forgets what was playing, so silence until its next cue is right.

## Next

- Play on: wars, wonders, the later ages.
