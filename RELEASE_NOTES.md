# DialComm Terminal – Release Notes

DialComm is a BBS terminal for Windows, Mac, Linux and Android, published by **Dialsoft LLC** (Marc Frega, Wharton, NJ) and developed with Claude, the AI from Anthropic.
The Windows and Android versions share one terminal engine, so their version numbers run side by side (Windows 1.7.0 = Android 1.9.0).

---

## Windows, Mac and Linux 1.9.43 / Android 1.11.39 – January 1, 2027

**Zmodem uploads that the BBS can keep up with**
- Fixed: uploads to a Major BBS stopped after a few KB with "Unhandled header: ZRPOS". When the BBS misses something, DialComm now goes back to the place it asks for and sends on from there, as often as needed.
- DialComm no longer sends everything at once. It respects the buffer size the BBS gives, sends blocks of the standard 1 KB (before: 8 KB), starts gently, speeds up while all goes well and slows down when something gets lost.
- New in Setup → Data → Transfer Protocol: how fast to send Zmodem uploads (as fast as the BBS can take, careful, full speed), and how many times to try again at the same place.

**Dial-up with a real modem** (Windows, Mac and Linux)
- Quick Dial can dial a phone number: pick **Modem (phone number)** under Connect using. The Connection Directory's Data tab keeps your numbers.
- New: choose the **line speed**: automatic, 110, 300, 1200, 2400, 4800, 9600, 14400, 28800, 33600, or 56K (V.90 and V.92). DialComm knows the commands of Conexant/Rockwell-type, MultiTech and U.S. Robotics modems, and tells you if a modem can't be set.
- New: **Check** asks your modem what it is and which speeds it can do.
- A new dial-up entry starts with the right settings for a modem (115200, hardware flow control, ANSI).
- New under Advanced Options: outside line, call waiting off, speaker volume, and the port following the speed of the call for very old modems. Port speeds 110, 150, 600, 14400 and 28800 were added.
- The status line shows what the modems agreed on, and file transfers allow for the speed of the line.
- Tested with simulated modems only, not yet with a real modem on a phone line. Please tell us how yours does.

**Punter, for Commodore 64 and 128 boards**
- Upload and download with Punter (also called New Punter or C1). Tested between two copies of DialComm, also over bad lines, but not yet with a real Commodore board.

**Documentation**
- Help (F1) covers dial-up, Punter and the other new transfers, and there is a complete guide at dialsoft.com/dialcomm/manual.

---

## Windows, Mac and Linux 1.9.42 / Android 1.11.38 – January 1, 2027

**Every file transfer method on a Major BBS or Worldgroup menu**
- **Downloads that broke off go on where they stopped.** If the call drops or you cancel a Zmodem download, DialComm keeps what has arrived. Download the same file from the same BBS again (Z, or ZR "resume after abort") and it continues. The last 2 KB are checked first, so a file that has changed on the BBS is never mixed up with the old one.
- **Kermit and Super Kermit**, both directions, with long packets and sliding windows. Downloads start by themselves, like Zmodem's.
- **Ymodem-G**, the fast Ymodem for lines without errors, both directions.
- **Xmodem-Checksum** is a choice of its own now and starts at once instead of after 15 seconds.
- A file is called NAME.part until it is complete, so everything in your Download folder is a whole file.
- New in Setup → Data → Transfer Protocol: start Kermit downloads automatically, go on with downloads that broke off, and how many days to keep unfinished files.
- Fixed: a Zmodem upload failed if the BBS asked to go on with an earlier one.
- Fixed: a cancelled Zmodem transfer could be reported as complete.

---

## Windows, Mac and Linux 1.9.41 / Android 1.11.37 – December 29, 2026

**PRISM HD and other SyncTERM 2.0 door games**
- DialComm supports everything the door game ANetPRISM asks for in its best mode, **PRISM HD**: picture gems, 24-bit color, the mouse, sound effects and now its music.
- New: **MIDI music**. Door games written for SyncTERM 2.0 send their background music as MIDI files, and DialComm plays them with its own FM instruments (all 16 General MIDI instrument families and drums). Nothing has to be installed. Setup → **Sound & Music** has a switch and a volume for it.
- Games can fade their music, change its volume, and ask whether it is still playing.
- Games that keep their cached files in folders of their own can now list them, so they don't send them again on every call.

---

## Windows, Mac and Linux 1.9.40 / Android 1.11.36 – December 29, 2026

**RIPscrip or ANSI: the same on every call**
- DialComm now switches to its RIPscrip screen when a BBS really sends RIPscrip, not when it only asks whether you have it. Many boards (every Synchronet board, for one) ask everybody and then send plain ANSI, which ended up on the RIPscrip screen: 43 lines in small letters.
- Changing the emulation during a call now counts for that call only. Before, looking at a board in ANSI once kept it in ANSI for good. To keep a choice, click the emulation at the bottom and pick **Always ... for this BBS**. **Automatic** there puts a board back to normal.
- If a board can do RIPscrip but its Directory entry is set to another emulation, the status line says so.
- The answer to a board's RIPscrip question always goes out at once, also while text is slowed down by a modem speed or held by a sound. Boards wait only 2 or 3 seconds for it and otherwise send ANSI.
- RIPscrip that a board sends without asking first is recognized too.
- On the RIPscrip screen, DialComm answers a board that asks what kind of terminal it is (device attributes).

**Terminal type**
- SSH calls now report the terminal type of the emulation you use (for example xterm-256color with xterm). Before, they always said "ansi".

---

## Windows, Mac and Linux 1.9.39 / Android 1.11.35 – December 28, 2026

**PhoneBBS**
- PhoneBBS (phonebbs.com, port 4000) is in every Connection Directory and opens in RIPscrip. If it was missing it is added again, and an entry that had no emulation of its own gets RIPscrip. An emulation you picked for it yourself stays.

**Quick Dial**
- Type a BBS from your directory without its port, such as `phonebbs.com`, and DialComm fills in the right port and emulation.
- A new address no longer keeps the port and emulation of your last call.

**accessbbs.com**
- DialComm opens straight away, without a sign-in page. The button at the top right is for creating a free account or signing in.
- Tablets: tap the BBS screen to open the on-screen keyboard. A row of extra keys has Esc, Tab, Ctrl, the arrows, the function keys and Paste, and the BBS screen is enlarged above the keyboard while you type.

---

## Windows, Mac and Linux 1.9.38 / Android 1.11.34 – December 26, 2026

**A bigger BBS screen**
- The ribbon has a **Roll Up** button at its right end. It rolls the ribbon up to just its tabs, so the BBS screen gets bigger. Click a tab to use its buttons for a moment, or click **Show Ribbon** to bring them back. DialComm remembers your choice. Ctrl+F1 and double-clicking a tab still do the same.
- At accessbbs.com the account button covered that button, so it couldn't be seen. Fixed.

**Quick Dial**
- You can now pick the emulation. **Automatic** uses the one in Setup and switches to RIPscrip when the BBS offers it; any other choice stays put for the call.
- **Recent** lists the addresses you called before, with how you called them and when. Click one to fill in its settings, double-click it to call, or remove it with the ×. Setup → Window sets how many it keeps (15 to start with). Passwords are never kept in the list.
- If the address is in your Connection Directory, its emulation is picked for you.

---

## Windows, Mac and Linux 1.9.37 / Android 1.11.33 – December 26, 2026

**Downloads that stood still**
- Zmodem downloads stopped after the first 1 KB on BBSes that use the new version of the sz program (lrzsz 0.13, from fall 2026). Fixed, and tested against both the new and the old version.

**BBS Lists: over 2,000 more systems**
- The Telnet BBS Guide button is now **BBS Lists**, with two lists to pick from: the Telnet BBS Guide, and the IPTIA list of BBSes, MUDs and game servers from ipingthereforeiam.com. Search either one, call, or add a BBS to your directory.
- DialComm downloads each list from its own site and keeps a copy for when you're offline. The IPTIA list is refreshed every week.
- On the phone, both lists are at the bottom of the BBS list, and searching looks through them too.
- RLogin systems from a list are now called with RLogin. Before, they were called with plain telnet.

**PhoneBBS is the default BBS**
- phonebbs.com is now first in the directory and the BBS that Connect offers. If you last picked another BBS, Connect still calls that one.

**DialComm in your web browser**
- DialComm now also runs at https://accessbbs.com with nothing to install, on Windows, Mac, Linux and phones. A free account keeps your directory and settings on every computer you use.

---

## Windows, Mac and Linux 1.9.36 – December 26, 2026

**SSH logons with a two-factor code**
- When a BBS asks for a code after the password (DIALSSH with DIAL2FA does), DialComm now asks you for it. Before, it answered every question with the saved password.
- Take your time: the 20-second limit no longer runs while you type. A mistyped code can be typed again without a new call.
- If the saved password isn't accepted, DialComm asks for the right one instead of sending the same one again.
- A BBS's welcome message for SSH callers is shown, and a refused logon is explained in plain words.

---

## Windows, Mac and Linux 1.9.35 / Android 1.11.32 – December 25, 2026

**RIPscrip, dot for dot**
- DialComm's RIP drawing was compared with 409 RIP pictures from the 1990s art scene and with SyncTERM, whose RIP engine was matched to the original RIPterm. Of the 208 pictures compared with SyncTERM, 177 now match to 99.9% or better. In 1.9.34 it was 21.
- Fills behave like the original's, including its habit of giving up in very intricate places, which artists' work depended on.
- Circles, ovals, arcs, pie slices, polygons and lines that run off the screen now light the same dots.
- A filled shape drawn in color 0 no longer gets a black outline.
- Graphics text in the standard 8x8 font uses RIPterm's own letters (a zero without a dot, for one).
- Drawings saved with blank lines or odd line ends no longer scroll off the screen.
- A RIP command with a number missing is skipped, as RIPterm did.

**Real Amiga fonts**
- The Amiga's own fonts replace the imitation: Topaz (both the Amiga 500's and the 1200's, plain and "+"), P0T-NOoDLE, MicroKnight, MicroKnight+ and mO'sOul.
- Pick one in Setup or for a single BBS in the Connection Directory. An Amiga BBS then gets the Amiga's accented letters too. If you used "Amiga style", you now have Topaz.
- Art files and BBSes that ask for one of these fonts by name get the right one.

**The ANSI Art Viewer (Windows, Mac and Linux)**
- Opens RIP drawings (.RIP), and Play draws them stroke by stroke at modem speed. When a drawing's curves were made for another program and paint would spill out, the viewer notices and draws it the way that holds together.
- Choose the font yourself, for art that doesn't say which it needs: Amiga fonts, Russian and other code pages, or the 8x8 font of 80 x 50 screens.
- Modern UTF-8 art is recognized, and its block, triangle and Braille characters are drawn exactly, without gaps. BBSes that use them benefit as well, on phones too.
- Binary art without a label is recognized.
- Of 500 ANSI pictures from the 16colo.rs archive, 480 now match the archive's own pictures.

---

## Windows, Mac and Linux 1.9.34 / Android 1.11.31 – December 25, 2026

**A new Windows installer**
- The installer now looks like every other Dialsoft product's, with the animated Dialsoft logo, clear pages and progress with details.
- New installations are for everyone who uses the computer (Program Files), and Windows asks for permission once. Without an administrator's password you can still install it just for yourself.
- If you already have DialComm, it is updated where it is, with no permission needed, and keeps your settings and Connection Directory.
- The uninstaller asks whether to delete your settings too. It never removes a file Setup didn't install.

**Much closer to real terminals**
- Tested with esctest, the tests xterm's maintainer uses: the xterm emulation passes 523 of 640 tests (133 before), VT220 passes 144 of the 214 that apply to it (91 before).
- New: left and right margins (SyncTERM has them too), protected text that survives erasing, soft reset, xterm's reverse wrap, sideways scrolling inside a window, and complete answers when a program asks about modes, colors and attributes.
- Dim, italic, crossed-out and double-underlined text show in the VT and Unix emulations.
- Asking where the cursor is right after filling a line no longer changes where the next character goes.

**Sturdier**
- Damaged UTF-8 text could stop the screen from updating, and a code such as "scroll 99,999,999 lines" could freeze DialComm for many seconds. Both fixed. DialComm is now tested with thousands of rounds of random and damaged data in every emulation.

---

## Windows, Mac and Linux 1.9.33 / Android 1.11.30 – December 25, 2026

**ANSI music, done properly**
- **It's on.** ANSI music used to be off until you found the switch. It is now on for everyone, once; if you turn it off it stays off.
- **The right notes.** Tunes played two octaves too low, and tunes starting with MF or MB after ESC [ M got a wrong extra note in front. Pitch, dotted notes and lengths now follow BASIC and SyncTERM.
- **Tunes sent in pieces.** Tempo, octave and note length carry over from one piece to the next, as in BASIC and SyncTERM.
- **Every start code:** ESC [ M, ESC [ N and ESC [ |. BBSes can choose with CSI = n M, which no longer deletes a line. The sound codes of SMILE and TER play too, tunes can be up to 16,000 characters, and a missing Ctrl-N at the end is forgiven. The same goes for RIPscrip screens.
- **Foreground music** (MF) holds the text until the tune ends, as it was meant to. Any key lets the text go on.
- **Eight voices:** PC speaker, PC speaker in its case, AdLib-style piano, organ, brass and bells, home computer, and a soft flute, with volume and pitch. Setup has a new Sound & Music page.
- BBSes that ask when the music has ended (SyncTERM audio, channel 0) get a real answer.

**New: the Music Studio** (File → Music Studio…; Windows, Mac and Linux)
- Hear again the tunes BBSes sent, open music files, and see any tune as a piano roll.
- Write your own as text or on a small piano. Save as .ANS for a BBS to send, .WAV or text, or copy it as a line of C for a BBS module.

---

## Windows, Mac and Linux 1.9.32 / Android 1.11.29 – December 24, 2026

**RIPscrip: the world map of Worldgroup boards is built in**
- **No more missing icons on The Major BBS / Worldgroup.** The RIP main menu, e-mail, files, forums, polls and signup screens show a world map made of three icons (WORLD-1, WORLD-2 and WORLD-3) that the BBS expects every caller to have. DialComm now brings its own, newly drawn, so the map is there on the first call to any of these boards. Before, red boxes with the file names showed instead. Icons a BBS sends, or that you put in the Icons folder, still come first.

---

## Windows, Mac and Linux 1.9.31 / Android 1.11.28 – December 19, 2026

**RIPscrip: checked against the RIPscrip 1.54 reference and the original RIPterm's behavior**
- **Screens draw as they arrive.** Each RIPscrip command is now carried out the moment it is received, as RIPterm does. Before, nothing was drawn until the whole line had arrived, so a BBS that sent part of a line and paused showed nothing.
- **Long commands split over lines.** A command that ends in three (or any odd number of) backslashes now continues on the next line, as the specification says. Before, only a single backslash did.
- **XOR drawing applies only where RIPscrip says.** Single dots, circles, ovals, arcs and pie slices are now always drawn normally, never in XOR mode. Lines, rectangles, polygons, curves and text still use it.
- **8x8 text at the edge of a window.** A character that would cross the right or bottom edge of the drawing area is left out whole, as RIPterm does, instead of being cut in half.
- **Icons.** An icon that would cross the right or bottom edge is not drawn at all, as the specification requires. Old pictures made before version 1.54, whose icon commands have a shorter layout, now find their icons. Icon files DialComm saves are now exactly the size RIPterm's are.
- **Damaged commands are skipped.** A command with an impossible character in one of its numbers is now ignored, as RIPterm ignores it, instead of being drawn with a zero in its place.

---

## Windows, Mac and Linux 1.9.30 / Android 1.11.27 – December 19, 2026

**RIPscrip: closer to the original RIPterm**
- **Text blocks are spaced like RIPterm.** Paragraphs a BBS draws with RIPscrip text blocks now move down by the font's height plus 3 pixels a line, exactly as RIPterm 1.54 does. Before, the lines sat 3 pixels closer together, so a block looked tighter in DialComm than in RIPterm. Lines that would fall below the block are still left out.
- **New setting: Send the command of a pre-selected button (like RIPterm).** RIPterm sends the command of a radio button or checkbox the moment a BBS draws it already selected. DialComm only shows such a button pressed, and that stays the standard behavior. Tick the new box in Setup → Terminal → RIPscrip graphics only for a BBS that expects RIPterm's way. It is off unless you turn it on, because a BBS that redraws its screen after every command (RipscoutBBS before 2.38.5, for one) would redraw over and over.

---

## Windows, Mac and Linux 1.9.29 / Android 1.11.26 – December 18, 2026

**UtherDial: corrected address**
- The Ques DDial board added in 1.9.28 had the wrong address. It is now UtherDial at utherdial.cultoftheoldschool.com, port 2300. Entries already in your directory are corrected when you update, and renamed UtherDial unless you gave them your own name.

---

## Windows, Mac and Linux 1.9.28 / Android 1.11.25 – December 18, 2026

**Connection Directory: Statistics can be reached again**
- On Entry Info, the Statistics box and Call history were cut off at the bottom and couldn't be scrolled to, because the picture of the BBS's last screen made the page taller than the window. The page now scrolls when it doesn't fit, and Call history always keeps room for about six calls.

**New in the Connection Directory: UtherDial**
- UtherDial, a Ques DDial board (address corrected in 1.9.29), is now in the directory. Existing installs get it once when they update.

**Jungle STS12**
- Entries for junglebbs.com port 23 still named "Jungle" (from older versions) are now renamed "Jungle STS12" too. A name you typed yourself is left alone.

---

## Windows, Mac and Linux 1.9.27 / Android 1.11.24 – December 18, 2026

**New in the Connection Directory: PhoneBBS**
- PhoneBBS (phonebbs.com, port 4000), "the most powerful RIPscrip BBS software ever, for Android and Windows", is now in the directory. Its entry is set to RIPscrip, so it opens straight in RIPscrip graphics.
- Existing installs get it once when they update. If you already have an entry for that address and port, it is left as it is.
- "Jungle STS" is now called "Jungle STS12". Existing entries are renamed too, unless you already gave yours a different name.

---

## Windows, Mac and Linux 1.9.26 / Android 1.11.23 – December 18, 2026

**Android: the app starts properly again**
- Android 1.11.21 and 1.11.22 opened to an empty gray screen with a small black box and blank menus. The security changes in 1.11.21 changed how the window loads its program, and the phone version wasn't updated to match, so its program never started. Fixed, and the phone build now checks for this and refuses to publish a version that can't start.
- On a phone turned sideways, the welcome guide fits the screen, so its buttons aren't cut off.
- (Windows, Mac and Linux: no changes.)

---

## Windows, Mac and Linux 1.9.25 / Android 1.11.22 – December 13, 2026

**A BBS set to ANSI stays ANSI**
- When a board asked "can you do RIPscrip?" (as MajorBBS / Worldgroup boards like Jungle BBS do), DialComm answered yes and switched to RIPscrip even if that BBS's Directory entry was set to ANSI BBS. Now an emulation picked in the Directory entry always wins; only entries on "Use Setup default" (and Quick Dial calls) switch to RIPscrip when a board offers it.

---

## Windows, Mac and Linux 1.9.24 / Android 1.11.21 – December 11, 2026

**Security review and updates**
- **Electron 45.7.0**, the built-in Chrome engine DialComm runs on, with the latest Chrome security fixes; and newer versions of the tools DialComm is built with.
- **Scripts can't be slipped in.** DialComm's window now only runs its own program files: even if text from a BBS ever reached the window as HTML, it couldn't run as a script.
- **Links:** only web links and email addresses ever open outside DialComm (never files, programs or other apps' links), and DialComm's window can't be navigated away to another page.
- **Downloads (Windows):** files a BBS sends now carry the same "from the Internet" mark web browsers add, so SmartScreen checks a program before it runs and Office opens documents in Protected View. (Setup → Transfer Protocol, on by default.)
- **File names from a BBS** can't be Windows device names (CON, NUL, COM1...), end in dots or spaces, or be absurdly long; RIPscrip file requests can't reach the folder above DialComm's RIP and Icons folders.
- **Limits** so a BBS can't fill your disk or memory: each BBS's file cache (SyncTERM sounds and pictures) is capped at 100 MB (Setup → Terminal Display, **BBS file cache**), RIPscrip variables at 500, and pictures at a sensible size.

---

## Windows, Mac and Linux 1.9.23 / Android 1.11.20 – December 10, 2026

**Chinese, Japanese and Korean BBSes (the boards FQTerm and PCMan are used for)**
- New **Text encoding** for each BBS (Connection Directory → Terminal) and in Setup: PC (CP437, standard), UTF-8, **Chinese Simplified (GBK / GB18030)** for boards like SMTH (newsmth.net), **Chinese Traditional (Big5)** for boards like PTT (ptt.cc), **Japanese (Shift-JIS)** and **Korean (EUC-KR)**.
- Their characters take two columns, as those boards expect, and are drawn with your computer's own fonts. Box lines (─│┌ ═║╔ ━┃┏) and block shading (▁▂▃▄▅▆▇█) are drawn exactly, so menus and art join up, and "two-colour" characters in Chinese BBS art (a different colour on each half) show both colours.
- Type Chinese, Japanese or Korean with your computer's input method (Microsoft Pinyin, Bopomofo, Japanese IME...) or your phone's keyboard; DialComm sends it in the board's encoding.
- Copy, paste and text captures keep the characters.
- UTF-8 boards (and the xterm and Linux emulations) now show every language and emoji too, instead of "?" for anything outside the PC character set.

---

## Windows, Mac and Linux 1.9.22 / Android 1.11.19 – December 7, 2026

**Name a BBS when Quick Dial saves it**
- In Quick Dial, ticking **Save it in the Connection Directory** now shows a **Name** box, so the BBS is saved as, say, "Jungle BBS" instead of its address. Leave it blank to use the address, as before. You can still rename it later in the Connection Directory.

---

## Windows, Mac and Linux 1.9.21 / Android 1.11.18 – December 1, 2026

**Smooth game controls**
- When a BBS game asks for it, DialComm reports the arrow keys and Space going **down** and coming back **up**, instead of typing them with the keyboard's auto-repeat (which pauses before it starts, then stutters). Games then move smoothly for exactly as long as you hold a key: RipscoutBBS uses it for Sea Wolf, Cone Blaster, Spoke Breaker, Block Drop, Turbo Lap and Ripscout Realms.
- It's switched on and off by the game (ESC [ ? 7727 h / l), so typing everywhere else is unchanged. Switching to another window lets go of any held keys.

---

## Windows, Mac and Linux 1.9.20 / Android 1.11.17 – November 29, 2026

**Telnet calls start the way other BBS clients do**
- DialComm now lets the BBS speak first. It answers whatever the BBS asks, then offers its own options (terminal type, screen size, 8-bit) once the BBS has sent something, or after 3 seconds if the BBS says nothing, for boards that wait for the caller. Boards that hung up on a caller who spoke first, such as DigitalDial, now connect on the first try with no retry, while Synchronet, Mystic and the rest work as before.
- Per BBS in the Connection Directory (edit → Connection → **Telnet start**): "Let the BBS speak first" (standard, with **Offer after** _n_ seconds of silence, 3 as standard), "Offer options at once" (the old way) or "Never offer, only answer" (like Windows telnet). If a board still hangs up right after DialComm offers its options, DialComm calls again with "Never offer" by itself and sets it for that BBS when it works.
- **DigitalDial** (DigitalDial.homeunix.com, port 2300) is added to the Connection Directory.

---

## Windows, Mac and Linux 1.9.19 / Android 1.11.16 – November 29, 2026

**New versions are seen sooner**
- Right after a release, GitHub's download server could still hand out its old copy of the "what's newest" file for up to 5 minutes, so Check for Updates said you were up to date. DialComm now also asks GitHub directly, which is current at once, and believes whichever answer is newer.
- The automatic check no longer waits a whole day: it runs when DialComm starts and every few hours while it runs. Choose how often in Setup → System → Window → Updates, **Look every** 1, 4 (standard), 12 or 24 hours. It still only speaks up when there's a new version you haven't skipped.

---

## Windows, Mac and Linux 1.9.18 / Android 1.11.15 – November 29, 2026

**Boards that hang up on "Connection reset by host"**
- Some telnet boards (often old computers behind a modem-style network bridge) hang up at once if the caller says anything before they do. DialComm normally starts a telnet call by offering its options (terminal type, screen size), which Synchronet, Mystic and most BBSes expect, so those boards answered with "Connection reset by host" while Windows telnet, which stays quiet, got in.
- Now, if a telnet call is reset within a few seconds, before the BBS has sent anything, DialComm says so and calls once more, this time letting the BBS speak first. When that works it is remembered for that BBS, so the next call goes straight in.
- The choice is also in the Connection Directory: edit a BBS → Connection → **Telnet start**: "Offer options at once (standard)" or "Wait for the BBS to speak first".

---

## Windows, Mac and Linux 1.9.17 / Android 1.11.14 – November 29, 2026

**25 more BBSes in the Connection Directory**
- Holdfast, Bottomless Abyss, 20 For Beers, Danger Bay, Too Lazy, ANET, Hard Drive Cafe, Phantom BBS, Taco Pronto, Lunatics Unleashed, Upsidedown Magic, The Gate, 8 Bit Boys, Quantum Wormhole, Air And Wave, Federation Apocalypse, Morgs Place, Kernel Fortress, FutureLand, CCX BBS, The Penalty Box and HeXeD are added right after the featured BBSes at the top, each with its sysop's name in the notes.
- Land of the Lost, Jungle BBS and Vertrauen were already in the list; they keep your settings and call history and only get the sysop's name if their notes are empty.
- Existing directories get the new boards once, and nothing you already have is changed or duplicated. New installs start with all of them.

---

## Windows, Mac and Linux 1.9.16 / Android 1.11.13 – November 28, 2026

**Screen-size query in RIP mode** (requested by Skip Thompson)
- A BBS can ask how many text lines your screen has with `ESC P $ q t ESC \`. DialComm answers the way SyncTERM does, for example `ESC P 1 $ r 43 t ESC \` for 43 lines, so the board can suggest adjusting your display. This already worked in ANSI and the other text emulations; it now works in RIP mode too, where it used to get no answer and the `$qt` showed up on screen.
- RIP mode also answers the column count (`ESC P $ q $| ESC \`) and the VT420 form of the line count (`ESC P $ q *| ESC \`).
- Other `ESC P`, `ESC ]` and `ESC _` strings a board sends in RIP mode are now hidden instead of printed as stray characters.

---

## Windows, Mac and Linux 1.9.15 / Android 1.11.12 – November 28, 2026

**Drag and drop files with RipscoutBBS**
- **Upload by dropping:** drag files from Windows Explorer (or your desktop) onto a RipscoutBBS file library list. The list grays while they hover; let go and they upload into that library by Zmodem, with no file picker. Several files at once work too.
- **Download by dragging out:** drag a file's row out of the DialComm window and let go. The board sends it by Zmodem, and when it arrives its folder opens with the file selected.
- For BBS authors: two new commands in DialComm's RIP level-8 extension: `|8F` (a file drop zone) and `|8D` (a download source). Other RIP terminals skip level 8, as the RIPscrip spec requires.
- Dropping an art file anywhere else still opens it in the ANSI Art Viewer, as before.

---

## Windows, Mac and Linux 1.9.14 / Android 1.11.11 – November 27, 2026

**RipscoutBBS is on port 3425**
- The RipscoutBBS entry in the Dialing Directory (and Rapid Connect) now calls **ripscoutbbs.com port 3425**. Existing directories are updated once, automatically. If you had changed that entry's port yourself, it's left as you set it.

---

## Windows, Mac and Linux 1.9.13 / Android 1.11.10 – November 27, 2026

**RIPscrip in 25 lines, for boards laid out that way**
- A RIPscrip BBS can now be shown with **80 x 25** text lines (8x14 characters) instead of RIPscrip's standard 80 x 43 (8x8), as SyncTERM allows. Boards drawn for 25 lines, such as GBBS Pro boards on the Apple II, then put their text below their RIP title pictures instead of over them. While you're on a RIPscrip board, click the screen size on the Quick Select line and pick 80 x 25 or 80 x 43; DialComm remembers it for that BBS. A Directory entry set to 25 lines or fewer starts in 25 lines too, and the BBS is told the size you picked.
- Thanks to **Skip Thompson** for reporting this and testing; he is now in the credits (Help → About, and Copyright and credits on Android).

---

## Windows, Mac and Linux 1.9.12 / Android 1.11.9 – November 27, 2026

**Sixel animations with DEC macros, and VT340-accurate sixel pictures**
- **Sixel animations play.** Systems that animate the DEC VT340 way store each sixel picture in the terminal as a macro (DECDMAC) and then play the macros one after another (DECINVM). DialComm now shows every picture for at least one frame instead of letting them flash past, at the new **Sixel animation** speed in Setup → Terminal Display (5 to 60 frames a second, 20 as standard, or as fast as they arrive). A macro that holds several pictures plays them in turn too.
- **VT340 geometry in the VT-100 and VT-220 emulations.** A VT340's 800 x 480 picture area now fits the 80 x 24 text screen (10 x 20 sixel pixels per character cell), so pictures cover the same text lines as on the real terminal, whatever font DialComm uses. Checked against pictures taken on a real VT340 (hackerb9's vt340test): the cursor's row after a picture, scrolling at the bottom of the screen and inside margins, Sixel Display Mode (DECSDM), pixel aspect ratios from the first parameter and from raster attributes, background fill sizes, repeat counts, colour numbers taking the next free colour register, cut-short and interrupted pictures (CAN, SUB, ESC), and characters with no meaning inside a picture.
- **Open .SIX files.** View ANSI Art… (or dragging a file onto the window) now opens sixel pictures and animations too. They play on a terminal screen exactly as if a host had sent them, in a new tab if this one is connected.
- Programs that check for sixel support now find it: DialComm reports sixel graphics in its Device Attributes (xterm, Linux console and VT-220), and answers the colour register count, picture area and cell size questions (XTSMGRAPHICS, CSI 14/16/18 t).
- ESC c (full reset) puts the sixel colour registers back to the VT340's defaults.

---

## Windows, Mac and Linux 1.9.11 / Android 1.11.8 – November 27, 2026

**Copy and Paste work again**
- **Paste was doing nothing at all** on Windows, Mac and Linux: Ctrl+V, Ctrl+Shift+V, Shift+Insert, the right-click menu and the ribbon's Paste button. Copy, Copy Link Address, the Share dialog's copy buttons and scripts that use the clipboard were failing silently too. The cause: the newer Electron that DialComm is built on (version 45) moved the clipboard out of DialComm's window and changed how it works. DialComm now reaches the clipboard the new way.
- Tested by logging in to a RipScout BBS with the user name and password pasted with Ctrl+V, and by copying a RIP screen (its text and picture both land on the clipboard).
- Android was not affected; it uses the phone's own clipboard.

---

## Windows, Mac and Linux 1.9.10 / Android 1.11.7 – November 27, 2026

**A Directory entry's emulation is used from the first byte**
- When you call a BBS from the Connection Directory, Rapid Connect or the Connect button, the emulation set in that entry (RIPscrip, PETSCII, VT-100...) now takes effect as the call starts. Before, it only switched on after the next settings change, so a board like **RipscoutBBS** said your terminal "did not answer the RIPscrip check" and offered a text screen instead of its graphics. Now RipscoutBBS's graphical welcome screen comes up straight away.

---

## Windows, Mac and Linux 1.9.9 / Android 1.11.6 – November 27, 2026

**RipscoutBBS is DialComm's default BBS**
- **RipscoutBBS** (ripscoutbbs.com), Dialsoft's own all-RIPscrip board, is now at the top of the Connection Directory and is the BBS Rapid Connect offers when DialComm starts: click **Connect** and you're there, in RIPscrip, with point-and-click graphics menus, games, sound and drag and drop.
- **Existing installs get it too** when they update: it's added once at the top of your directory (on Windows, Mac, Linux and Android) and picked in Rapid Connect. Nothing else in your directory changes; if you already had it, your entry is kept and just moved to the top.
- Its entry is set to the RIPscrip emulation, so its graphics show straight away.

## Windows, Mac and Linux 1.9.8 / Android 1.11.5 – November 27, 2026

**Ctrl+V pastes on RIPscrip screens**
- On a RIP screen, plain **Ctrl+V** now pastes, like every other Windows program. Copy your user name or password from a password manager, and press Ctrl+V when the BBS's login screen asks for it. Before, only Ctrl+Shift+V, Shift+Insert, the right-click menu and the ribbon's Paste button pasted, and plain Ctrl+V was quietly sent to the BBS as a key that did nothing.
- In plain text (ANSI) mode Ctrl+V still goes to the BBS, because some BBS message editors use it.

---

## Windows, Mac and Linux 1.9.7 / Android 1.11.4 – November 27, 2026

**Copy text and pictures out of RIPscrip screens**
- **Copy from a RIP screen:** a RIP screen is a picture, but DialComm now remembers the text the BBS draws on it. **Copy** (Ctrl+Shift+C, the ribbon's Copy button or the right-click menu) puts the screen's text *and* a picture of it on the clipboard together. Paste into Notepad or an email and you get the text; paste into Paint or Word and you get the picture.
- **Copy just part:** hold **Shift** and drag over the screen to outline an area. Its text and picture are copied as soon as you let go.
- **Select Screen** on a RIP screen copies the whole thing.
- **Paste works as always:** Paste (Ctrl+Shift+V, Shift+Insert or right-click) types the clipboard to the BBS on RIP screens too, line by line, for example into a message you're writing.

## Windows, Mac and Linux 1.9.6 / Android 1.11.3 – November 27, 2026

**Animated drag and drop in RIP games**
- **Cards follow your mouse.** On boards that support it (RipScout's Solitaire, for one), pressing on a card and dragging shows a see-through copy of it, along with any cards on top of it, following the pointer.
- **Grayed drop targets:** the pile you're hovering over turns gray, so you can see where the card will land.
- **Same moves as before:** let go and the move happens exactly as before. Boards that don't support it just see ordinary clicks.
- For BBS authors: three new RIP level-8 commands (8S drag source, 8T drop target, 8K clear). Other RIP terminals skip level-8 commands, so boards can send them to everyone.

## Windows, Mac and Linux 1.9.5 / Android 1.11.2 – November 26, 2026

**Drag and drop in RIP games**
- **Dragging works on boards that use "click here, then click there".** Press on something, drag it and let go: DialComm counts that as a click where you pressed and a click where you let go. So in a RIP Solitaire you can drag a card onto a pile, like in Windows Solitaire. A plain click works exactly as before, and no new RIP commands are involved, so every board keeps working.

**RIPscrip sound effects**
- **Real RIPscrip sound effects:** the six sounds built into RIPscrip 1.54 ($BEEP$, $BLIP$, $ALARM$, $PHASER$, $REVPHASER$ and $MUSIC$) each make their own sound now, as they did in RIPterm. There's a beep, a tick, a two-tone alarm, a falling and a rising "phaser" zap, and a little tune. Before, every one of them rang the plain bell.
- They follow the **Bell** setting: Beep plays the effect, Flash the screen flashes instead, and Silent keeps quiet.
- Effects play at once and never wait behind ANSI music, so a BBS game can zap while its theme tune plays.
- Try them on RipscoutBBS: RIP Showcase, page 8 (Sound).

## Windows, Mac and Linux 1.9.4 / Android 1.11.1 – November 13, 2026

**ANSI accuracy: 99.6% pixel-perfect**
DialComm was re-tested against the entire 16colo.rs ANSI art archive (57,110 comparable files, 1990 to today), compared pixel by pixel with the reference picture of each file:

| | Before (1.9.3) | Now |
|---|---|---|
| ANSI Art Viewer: files pixel-perfect | 96.7% | **99.6%** |
| ANSI Art Viewer: characters identical | 99.79% | **99.84%** |
| Terminal screen: files pixel-perfect | 96.0% | **98.7%** |
| Art from 2010 on (viewer) | 76.7% | **98.5%** |

What changed:
- **9-dot art** (art drawn for the VGA's 720-pixel text mode) is shown with the same character shapes that PabloDraw, ansilove and 16colo.rs use, in a 9-dot cell with line drawings joined across the gap. DialComm used IBM's hardware-redrawn shapes for 47 characters (■, m, w, f and others), which art tools never showed. Both are in Setup's font list: "IBM VGA 9x16 (as ANSI art viewers show it)" and "IBM VGA 9x16 (true VGA text mode)".
- **PabloDraw 24-bit colors** (ESC[1;r;g;bt) now give way to bold and blink the way PabloDraw writes its files, so "now bright white" after a 24-bit color comes out right (BBSes and the art viewer).
- **ANSI Art Viewer:** carriage returns and line erases are ignored and NUL and backspace are drawn as characters, as art viewers do; ANSI music codes in art files show as text, as in art viewers.
- What's left is mostly art the reference viewer itself draws wrong (256-color art, the "bright" color codes 90-97 and the iCE-color switch ESC[?33h, which DialComm draws correctly), plus a handful of 1990 files with unusual cursor tricks.

## Windows, Mac and Linux 1.9.3 – November 8, 2026

**New: DialComm for Linux**
- Two downloads for 64-bit Linux PCs: an **AppImage** (one file that runs on any Linux: make it runnable and double-click it) and a **.deb package** for Ubuntu, Debian, Mint, Pop!_OS and the like, which installs DialComm into your applications menu.
- The same program as on Windows and Mac: ribbon, tabs, Connection Directory, every emulation, file transfers, scripts, the ANSI Art Viewer, Quick Dial and updates.
- **Check for Updates** on Linux: the AppImage downloads the new AppImage beside itself and starts it in its place; the .deb version downloads the new .deb and opens it in your software installer.
- Real modems and serial ports work as on Windows; Linux needs you in the *dialout* group once (`sudo usermod -aG dialout $USER`, then log out and back in).
- Tested on Ubuntu 24.04: the AppImage runs and the .deb installs and starts, as an ordinary (non-administrator) user.

**ANSI accuracy, now on every platform:** DialComm's ANSI drawing was tested against the entire 16colo.rs ANSI art archive (57,110 comparable files from 1990 to today): 96.0% are drawn pixel-for-pixel identical to the reference and 99.43% of all characters exactly right, 99.8% in the ANSI Art Viewer. Windows, Mac, Linux and Android all use the same drawing engine.

## Windows and Mac 1.9.2 – November 8, 2026

**New: DialComm for Mac**
- DialComm now runs on Macs: one download (DialComm-1.9.2-Mac.dmg) that runs natively on both Apple Silicon (M1 and later) and Intel Macs, macOS 12 or later. Everything the Windows version does, the Mac version does: the same ribbon, tabs, Connection Directory, emulations, file transfers, scripts, ANSI Art Viewer and updates.
- A proper Mac menu bar: DialComm → About / Hide / Quit (⌘Q); File → New Tab (⌘T), Close Tab (⌘W), Quick Dial (⇧⌘Q), Connection Directory (⇧⌘D); Edit → Copy (⌘C copies the text selected on the screen), Paste (⌘V types the clipboard to the BBS), Select All. In text boxes these work on the text as usual. Every Ctrl+Shift shortcut also works as ⌘+Shift; plain Ctrl+letter still goes to the BBS, as a terminal should.
- **Check for Updates** on a Mac downloads the new disk image to your Downloads folder and opens it: drag DialComm onto Applications and choose Replace.
- Serial ports for real modems show their Mac names (/dev/cu.usbserial…).
- **First start:** DialComm isn't signed by Apple yet (that needs a paid Apple Developer membership), so the first time, macOS says it can't check it. Click *Done*, then open **System Settings → Privacy & Security**, scroll down, click **Open Anyway** next to DialComm and confirm. Only once.
- Built and checked on a Mac by the publishing process: both processor types are in the app, its (ad-hoc) signature checks out, and it starts and shows its window.

## Windows 1.9.1 – November 4, 2026

**New: Quick Dial**
- A **Quick Dial** button next to Connect on the ribbon's Home tab (also File → Quick Dial…, the toolbar in the classic look, and Ctrl+Shift+Q). Type an address, with the port after a colon if you like (bbs.example.com:2323), pick **Telnet, Secure Telnet, SSH or RLogin**, and press Enter: DialComm calls it straight away, without adding it to the Connection Directory first.
- The port follows the connection type (23, 992, 22, 513) unless you type your own; SSH and RLogin show user name and password boxes.
- The last 15 addresses are remembered in the drop-down, with their port and connection type.
- Tick **Save it in the Connection Directory** to keep it (in a "Quick Dial" folder, with its call history). An address already in your Directory uses that entry, logon details and all.
- Paste on the ribbon's Home tab is now a small button, so the Home tab still fits a 1024-pixel-wide window.

## Windows 1.9.0 / Android 1.11.0 – November 4, 2026

**New: ANSI Art Viewer (Windows)**
- **File → View ANSI Art…** (also on the ribbon's Home tab, Capture group, or drag a file onto the window) shows art files from your PC: ANSI (.ANS, .ICE), text (.ASC, .NFO, .DIZ), Avatar (.AVT), PCBoard (.PCB) and the other BBS colour codes (PCBoard @X, Wildcat @@, WWIV heart codes and |00 pipe codes), Binary (.BIN), XBin (.XB, with its own palette and font), Artworx (.ADF), iCE Draw (.IDF) and TundraDraw (.TND, 24-bit colour). All seven of ansilove's test pictures, one per format, come out pixel-for-pixel the same as ansilove draws them.
- Shows the SAUCE details: title, artist, group, date, font and comments.
- **◀ ▶** step through every art file in the same folder, for looking through a whole art pack.
- **Play** draws the file at the speed of a modem you pick (300 to 115,200 baud), so ANSI animations move the way they were made. Space plays and pauses.
- Zoom (fit to window, 1x, 2x, 3x), 8 or 9 dots per character, iCE colours on or off, and **Save as Picture** (PNG).
- In art-file mode the bell, form feed and vertical tab characters show as their pictures and Unix line endings are understood, as art viewers do. On the whole 16colo.rs archive (57,110 comparable files) this draws **96.7%** of files exactly pixel-perfect and **99.79%** of all characters identical to the reference. (A live BBS still gets these characters treated as commands, as it should.)

**New: recording a session with timing**
- Setup → Transfer Protocol → **Capture as: Recording with timing (.ttyrec)**. The capture remembers when each piece of the BBS's output arrived, and the ANSI Art Viewer plays it back exactly as it happened. ttyrec is a standard format other players read too.

**New emulations**
- **xterm (Linux / Unix)** and **Linux console**, for shell accounts: UTF-8, 256 and 24-bit colour, the **alternate screen** (vim, nano, mc and htop give you your screen back when they exit), xterm's keys including Ctrl/Shift/Alt with the arrows and function keys, Alt as Meta, and mouse reporting.
- **SCO ANSI**, with SCO's colour codes and keys.
- **Wyse 50, Wyse 60, TeleVideo 925 and TeleVideo 950**, the "ASCII" terminals of old Unix, Xenix, PICK and accounting systems: their cursor, editing, attribute and line-graphics codes, and the keys they send.

**Improved: VT100 / VT220**
- Checked against **vttest**, the standard VT test program (cursor movement, screen features, double-size characters, terminal reports, VT52 mode, VT102 insert/delete), and fixed what it found:
  - real **underlining**; **double-width and double-height lines**; **reverse screen** (DECSCNM); **80/132 column switching** (DECCOLM) clears the screen as a real VT does and resizes the screen for that call
  - **VT52 mode** inside VT100 (ESC [ ? 2 l)
  - control characters inside an escape sequence are carried out, as on a real VT
  - cursor position reports in origin mode, new-line mode (Enter sends CR LF), the "terminal parameters" report (DECREQTPARM), and the number pad's application mode
  - the **printer port**: what the host prints (CSI 5 i ... CSI 4 i, print screen, print line) is saved to a text file in your Capture folder

**New: Secure Telnet (TelnetS)**
- Connection Directory → Advanced Options → Connect using → **Secure Telnet (TLS)**, usually port 992, on Windows and Android. BBSes nearly always make their own certificates, so DialComm remembers each BBS's certificate the first time and warns you if it ever changes (as with SSH keys). The status line says when a call is encrypted.

**New: Directory thumbnails (Windows)**
- Entry Info in the Connection Directory shows a small picture of the BBS's screen from the end of your last call, so you can recognise your BBSes at a glance. It's updated every call.

## Windows 1.8.4 / Android 1.10.2 – November 3, 2026

**New: address book folders and colour-coded hosts**
- **Folders.** The Connection Directory now has a Folders column. Make folders of your own (New, Rename, Delete, or right-click), and file BBSes in them by dragging them onto a folder, with the new Folder box in Entry Info, or from the right-click menu. Pick All entries, a folder, or Not in a folder to see just those BBSes; the numbers show how many are in each. Deleting a folder never deletes its BBSes. Find also searches folder names.
- **Colour labels.** Give any BBS one of ten colours (the swatches in Entry Info, or right-click). The colour shows as a dot in the Directory, in Rapid Connect, and as a bar along the top of the BBS's tab.
- **Rapid Connect follows your folders:** BBSes not in a folder first, then a heading for each folder, in the order you arranged them.
- BBSes added from the Telnet BBS Guide go into a *Telnet BBS Guide* folder.
- **Android:** the BBS list is grouped by folder (tap a folder's heading to fold it away) with a coloured stripe for each colour label; Edit BBS has Folder and Colour label, and ⋮ has Move to a folder and Colour label. Folders and colours are the same ones as on Windows.

**Fixed**
- Modem-speed pacing: text that arrives in the same block as a speed change (CSI Ps1 ; Ps2 * r) is now shown at the new speed straight away, instead of at the old one.

## Windows 1.8.3 / Android 1.10.1 – November 3, 2026

**Improved: ANSI art accuracy, tested against 500 real ANSIs from 16colo.rs**
- **How it was tested:** a new test bench draws 500 randomly chosen ANSI art files from every era with DialComm's own screen engine and compares every character with the reference pictures on 16colo.rs (drawn by ansilove, the art scene's standard). DialComm 1.8.2 drew 53.5% of them exactly right; this version draws **77.3%** exactly right, and **93.8%** of all characters match (99.6% for VGA 9-pixel art).
- **Column 80:** when a line fills the last column, the cursor now moves to the next line straight away, as DOS ANSI.SYS, the BBS terminals of the day and SyncTERM do (SyncTERM's own specification says so). Before, DialComm waited for the next character, as VT100 terminals do, which scrambled art that skips the line break after a full line. Setup → Terminal Options has a switch for the VT100 way, and BBSes can ask for it with SyncTERM's CSI = 4 h / CSI = 5 h.
- **Picture characters:** the bytes NUL, SO, SI, XON, XOFF and DEL now show their code page 437 pictures (blank, ♫, ☼, ◄, ‼, ⌂) instead of nothing, as DOS showed them, so art that uses them no longer drifts sideways. A NUL right after a carriage return (telnet's line-end padding) is still ignored.

## Windows 1.8.2 – November 3, 2026

**New**
- **Version on the status line.** Next to "Ready" at the bottom of the window, DialComm shows its version. When a newer one is out, the box turns yellow and says "Update available", and clicking it shows what's new and installs it. DialComm looks for a new version when it starts and every 6 hours (only when checking for updates is on in Setup → Window).

## Windows 1.8.1 – November 3, 2026

**Fixed**
- Rapid Connect alignment: the Rapid Connect box and the Telnet BBS Guide button under it now line up exactly, with the same width and height.

## Windows 1.8.0 / Android 1.10.0 – November 3, 2026

**New**
- **Telnet BBS Guide.** Over a thousand BBSes to call, from the monthly list published by The BBS Corner at telnetbbsguide.com. On Windows it's under Rapid Connect on the ribbon's Home tab (and File → Telnet BBS Guide). Search by name, BBS software or place, then Call one or Add it to your Connection Directory. On Android it's at the bottom of the BBS list, and its BBSes appear when you search. DialComm downloads the newest list from telnetbbsguide.com by itself each month and keeps a copy for offline use; the list is credited to The BBS Corner / The Telnet BBS Guide wherever it's shown.

## Windows 1.7.5 – November 3, 2026

**Changed**
- **Always opens on Home.** DialComm now starts on the ribbon's Home tab every time, where Rapid Connect and the Directory are, instead of the tab you used last.

## Windows 1.7.4 / Android 1.9.1 – November 3, 2026

**New**
- **Featured BBSes.** Jungle BBS (bbs.junglebbs.com), Jungle STS (junglebbs.com) and Land of the Lost (landofthelost.ca, port 2300) are now at the top of the Connection Directory and Rapid Connect, on Windows and Android. New installs start with them, and existing directories get them added once. Ones you already had keep their call history and logon details.

## Windows 1.7.3 – November 2, 2026

**New**
- **Clearer ribbon.** Each group of buttons is now its own panel with a label strip underneath, every button is a visible tile, and the tab you're on is marked in orange, so the options are easy to tell apart at a glance.

## Windows 1.7.2 – November 2, 2026

**New**
- **Skip Tour.** The welcome tour that opens when DialComm starts now has a clear Skip Tour button on every page. Tick "Don't show this at startup" too and it won't open by itself again (Help → Welcome Tour still shows it).

## Windows 1.7.1 – November 1, 2026

**New**
- **Fast-starting installer.** DialComm for Windows now comes as an installer, DialComm-1.7.1-Setup.exe. It installs into your own user folder (no administrator rights needed), adds Start menu and desktop shortcuts, and opens DialComm in a second or two instead of about 20 seconds. Check for Updates installs new versions the same way, all by itself.
- **Portable copy still offered.** DialComm-1.7.1-Portable.exe needs no installing and runs from anywhere, such as a USB stick. It still takes 15–20 seconds to open, because it unpacks the whole program each time it starts. A portable copy keeps updating itself as a portable copy.
- **Smaller.** Only the English language files of the built-in browser engine are included, which saves about 50 MB on disk.

**Fixed**
- Slow start: the old portable-only download unpacked about 360 MB to a temporary folder, and Windows Defender scanned it, every time DialComm opened.

## Windows 1.7.0 / Android 1.9.0 – November 1, 2026

**New**
- **Ribbon (Windows).** A modern ribbon replaces the menu bar and Action Bar: Home, Transfer, View, Scripts, Options and Help tabs with large, labelled buttons, plus a File button. Emulation, screen size and font can be changed straight from the View tab. Ctrl+F1 (or ▴) hides the buttons for more screen room, and Alt plus a tab's letter opens it.
- **Classic look kept.** Setup → Window → Look switches between the ribbon and the classic Procomm Plus menus and Action Bar. The change happens instantly.
- **Check for Updates.** Help → Check for Updates (Windows) or Settings → Check for updates (Android). On Windows it downloads the new version beside the old one and starts it, and your directory and settings carry over. On Android it downloads the new app to install. DialComm also checks by itself once a day (you can turn that off), and a version can be skipped.
- **Tell a Friend.** Sends someone a note with the download link. On Windows you can choose email, Gmail, Outlook.com, Facebook Messenger, a Facebook post, WhatsApp, Telegram, X, Reddit, Discord or a text message, and the message can be edited first. On Android it opens the phone's own share menu.
- **Release Notes** (this document) are now inside the app: Help → Release Notes.
- **Code documentation:** every source file was given full internal comments: a summary at the top of each file, the purpose of each section and function, and the reasons behind tricky code. About a quarter of all lines are now comments, up from about 7%. A check proved the program itself was not changed.

**Fixed**
- Rapid Connect's first BBS: choosing the first BBS in the list did nothing, because it was already showing. The box now starts on "Pick a BBS to call…", so every BBS calls.
- Tab clicks: the tab strip no longer rebuilds itself while a busy BBS is sending, so a click on a tab always lands.

## Windows 1.6.0 / Android 1.8.0 – November 1, 2026
- **Tabs: several BBSes at once.** Each BBS gets its own tab, like a web browser. Each tab keeps its own screen, scrollback, fonts, capture file, script and file transfers, and background tabs keep running.
- A bold tab means new text and ♪ means the BBS rang the bell. Middle-click or × closes a tab, and right-click gives more options.
- Keys: Ctrl+Tab and Ctrl+Shift+Tab move between tabs; Ctrl+Shift+T and Ctrl+Shift+W open and close them. A Zmodem download starting in a background tab brings that tab forward.
- Setup → Window → Tabs: open a new tab, ask, or hang up and reuse the tab.
- Android: tap the BBS name at the top to switch between the BBSes you're on.

## Windows 1.5.0 / Android 1.7.0 – October 31, 2026
SyncTERM-class terminal features:
- **Fonts:** 46 classic PC, Amiga and other fonts (from VileR's Oldschool PC Font Pack), BBS-selected font slots and fonts uploaded by the BBS, and character sets (CP437, CP850, CP866, KOI8-R, ISO-8859-1 and more).
- **Pictures** inside the text: sixel, PPM/PBM and JPEG XL. They scroll with the text and go into the scrollback.
- **Modem-speed playback** (300–115,200 baud) so ANSI animations play as they were made.
- **Mouse reporting** for BBSes that use the mouse, bracketed paste, rectangle operations, macros and a host status line.
- **More ways to connect:** RLogin automatic logon, WebSocket gateways, and IEMSI automatic logon.
- **More emulations:** BBC Micro Mode 7 and Atari ST (VT52).

## Windows 1.4.4 / Android 1.6.5 – October 29, 2026
- First-in, first-out scrollback of 1,000 screens by default, adjustable up to 10,000, with a page indicator while you scroll back.

## Windows 1.4.3 / Android 1.6.4 – October 28, 2026
- Web and e-mail links on the BBS screen are recognised and can be clicked (Ctrl+click when the BBS uses the mouse).

## Windows 1.4.2 / Android 1.6.3 – October 26, 2026
- Welcome tour at start-up, with a "Don't show this at startup" checkbox.

## Windows 1.4.0–1.4.1 / Android 1.6.0–1.6.2 – October 25, 2026
- 256-colour and true-colour ANSI, and SyncTERM-compatible BBS sound effects.
- Windows: full Dialsoft LLC copyright, version and credits in the program's file properties.
- Android: scripts page, floating buttons beside the screen, a Google Play (AAB) build, and the view no longer jumps during ANSI animations.

## Android 1.0–1.5 – October 25, 2026
- First Android version: touch interface with a searchable BBS list, telnet connections that stay up while the app is in the background, RIPscrip, pinch zoom, full screen when sideways, scrollback by dragging down, app icon, About and credits.

## Windows 1.0–1.3.1 – October 2026
- The first DialComm releases: a recreation of Procomm Plus for Windows 4.8 for BBS use.
- Telnet, SSH and modem connections; ANSI-BBS, VT100/VT220, Avatar, Doorway, PETSCII, ATASCII and Viewdata emulations; RIPscrip graphics.
- Zmodem, Ymodem and Xmodem transfers; Procomm Plus ASPECT scripts with a script editor; Meta Keys; and a Connection Directory pre-loaded with BBSes.

---

## How DialComm is made

### Development software

| Part | What it is built with |
|---|---|
| Programming languages | **JavaScript** (Node.js / ECMAScript 2022) for the terminal engine and screens; **HTML5** and **CSS3** for the windows and controls; **Java** for the Android parts that talk to the phone (network sockets, background service, sharing, downloads) |
| Windows program | **Electron 45** (the Chromium browser engine with Node.js), packaged by **electron-builder 26** as an installer (NSIS) and as a no-install portable .exe. **resedit** writes the Dialsoft LLC version, copyright and credit details into the .exe |
| Android app | **Capacitor 7** (runs the shared engine inside Android's WebView), the **Android SDK** (API level 35, works on Android 8.0 / API 26 and newer), **Gradle**, **Java 21**. **esbuild** bundles the shared engine for the phone |
| Shared engine | The same source files run on both: screen emulation, fonts, RIPscrip, file transfers, scripting, the directory and settings. Small "shims" stand in for Windows-only pieces on Android |
| Libraries | **ssh2** (SSH connections), **serialport** (real modems), **zmodem.js** (Zmodem protocol), **libjxl** compiled to WebAssembly (JPEG XL pictures), VileR's **Oldschool PC Font Pack** (fonts, CC BY-SA 4.0) |
| Source control and builds | **Git**, with a private **GitHub** repository (Dialsoft/dialcomm). **GitHub Actions** builds and signs the Android app (APK and Google Play AAB) automatically on every change. The Windows .exe is built with electron-builder |
| Testing | Automated walk-throughs that drive the real program with keyboard and mouse events and screenshots (Electron under a virtual display for Windows; **Playwright** with a simulated phone for Android). Local test BBS servers cover ANSI, CTerm, animation, links and RIPscrip |
| Development | Written with **Claude** (Anthropic's AI), directed and tested by Marc Frega / Dialsoft LLC. Thanks to **Skip Thompson** for his feedback and testing |

### Standards and protocols DialComm follows

**Terminal emulation**
- **ECMA-48 / ANSI X3.64** control sequences, as used by **ANSI-BBS** (the PC BBS dialect with CP437 line drawing, iCE colours and ANSI music)
- **CTerm / SyncTERM** extensions (SyncTERM's cterm specification): font slots and loadable fonts, speed emulation (DECSCS), status line, macros, rectangle operations, device attribute replies
- **DEC VT100 / VT220** and **VT52** (Atari ST)
- **xterm** colours (256-colour and 24-bit true colour), **mouse reporting** (modes 9, 1000, 1002, 1003, 1006 and 1016), **bracketed paste** (2004), **OSC 8** hyperlinks, OSC 4/10/11/104 palette changes and window titles
- **DEC Sixel** graphics; SyncTERM picture commands carrying **Netpbm** (PPM/PBM) and **JPEG XL** (ISO/IEC 18181) images
- **RIPscrip 1.54** vector graphics, buttons and mouse fields
- **Avatar (AVT/0)**, **Doorway** mode, **PETSCII** (Commodore 64), **ATASCII** (Atari 8-bit), **Viewdata / Prestel**, **BBC Micro Mode 7 (teletext)**
- Character sets: **IBM code pages** 437, 850, 865 and 866, **Windows-1251**, **KOI8-R / KOI8-U**, **ISO-8859** parts 1, 2, 4, 5, 7, 8, 9 and 15, and **UTF-8**

**Connections**
- **Telnet** (RFC 854) with option negotiation: binary transmission (RFC 856), echo (RFC 857), suppress go-ahead (RFC 858), terminal type (RFC 1091), and window size / NAWS (RFC 1073); linemode (RFC 1184) is politely declined, as BBSes expect character-at-a-time
- **SSH-2** (RFC 4251–4254), **RLogin** (RFC 1282), **WebSocket** (RFC 6455) gateways carrying telnet
- **RS-232 serial** modems with the **Hayes AT** command set
- **IEMSI** automatic logon (FidoNet FSC-0056)

**File transfers**
- **Zmodem** (Chuck Forsberg, 1988), **Ymodem** and Ymodem-batch, **Xmodem**, Xmodem-CRC and Xmodem-1K

**Scripting**
- Procomm Plus **ASPECT** script language (.WAS source), compatible with Procomm Plus for Windows scripts

### Coding standards
- **One engine, two platforms.** Windows and Android run the same terminal source, so a fix or feature reaches both.
- **Settings take effect immediately.** Nothing ever needs a restart or reload.
- **Plain-language help everywhere.** Every button, box and setting has a detailed tooltip, and messages say what to do next.
- **Safety.** Links from a BBS can only open web pages, never programs or files. Updates only download from the official DialComm download page. Passwords in the Connection Directory are encrypted with Windows' own data protection.
- **Comments in the code.** Each file starts with a summary of what it does. Each part is introduced by a comment explaining its purpose and how it fits with the rest, and tricky lines say *why*, not just *what*. Comment-only changes are checked automatically to prove the program itself did not change.
- **Strict JavaScript** (`'use strict'`) throughout, small single-purpose modules, and no hidden network activity: the only things DialComm contacts on its own are the BBSes you call and, once a day if allowed, the update check.
- **Tested before release** with the automated walk-throughs above on both platforms.

---

Copyright © 2026 Dialsoft LLC – Marc Frega, Wharton, NJ. All rights reserved.
