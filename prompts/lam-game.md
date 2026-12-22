# Prompt làm game «The Last Tape»

> 🛑 **File này lộ hết cốt truyện và mọi chỗ giật mình. Các bạn chơi game xong rồi hãy đọc.**

Đây là tám prompt đầu tiên của game, từ 18:18 tới 19:45 ngày 22/12/2026, giờ Việt Nam. Người nhận là Claude Opus 5.6 chạy trong Claude Code, trên máy có Unreal Engine 5.9.

- Mình đưa ý tưởng và góp ý. Một phiên Claude khác viết thành prompt bằng tiếng Anh, rồi giao cho phiên Claude dựng game. Vì vậy chữ «I» trong prompt là phiên Claude giao việc, không phải mình.
- Nội dung đã được lược bớt: bỏ đường dẫn trên máy, tin nhắn riêng, vài dòng nội bộ và các tin chỉ hỏi tiến độ. Vài câu được viết lại cho gọn sau khi bỏ những phần đó.
- Các lượt sửa lỗi sau đó không có ở đây. Tóm tắt từng lượt nằm trong [QUY-TRINH.md](../QUY-TRINH.md).
- Đây là kế hoạch lúc đó. Bản game cuối có thay đổi vài chỗ so với prompt.

## 1. 18:18, dựng căn phòng

```text
Build a short playable first-person horror test in Unreal Engine 5.9 on this PC (RTX 3070 Ti 8 GB). New project folder. The whole test is capped at 300 Higgsfield credits.

WHY: the bar is picture quality that looks impressive in a YouTube video. The first milestone is a real in-game still, early. Spirit: slow-dread horror in one ordinary place at night, human threat, no ghosts, no monsters, no gore. The story, place, names and design must be our own; do not copy scenes, characters, UI or names from any other game.

SCENE «Cuộn băng cuối cùng» (working title). Year about 1999, no named country. You work alone at night in a small shop that copies customers' old video tapes. One room about 4.8 x 6 m, ceiling 2.65 m: a workbench against the wall with a CRT television, two tape decks with glowing clocks, a warm desk lamp, a mug, a phone; shelves packed with hundreds of labelled tapes; wood panelling and tired wall paint; one rainy window with cold blue street light and a little red neon; a store-room door on the side wall, slightly open and dark inside; an office chair; one weak ceiling tube at the back.
Beats, about 90 seconds in total:
1. You sit at the bench. A tape with no customer name, only a label «FOR YOU». You put it in the deck.
2. The CRT shows this shop at night, filmed from across the street.
3. Cut on the tape: inside the shop, from behind. It shows YOU, doing exactly what you did a moment ago. This is the core trick and must be real code: record the player's transform, view and actions during play, then replay them on a body seen by a hidden camera, rendered to the CRT.
4. On the tape, the store-room door behind you opens a little more. You turn round: the real door is now open too.
5. You work out where the camera must be from the angle, walk to the back shelf and find a camcorder still recording. Its small flip screen shows the bench. Somebody is sitting in your chair. Cut to black, title.

STEP 1, THE ONLY GOAL FOR NOW (aim for about 60 minutes): the room looking as good as you can make it, no gameplay beyond a placed camera. Then stop and report.
- Put the effort into light, materials, wear, clutter and correct real-world scale. Lumen, strong contrast, warm lamp against cold window, visible but soft shadows, film-like exposure. An old-camcorder look is welcome but must not be used to hide a poor room; also deliver the same stills without it.
- Props: build them yourself, or use Higgsfield MCP image to 3D for a few hero props (CRT, camcorder, tape deck). Check the price before each generation. Hard limit for step 1: 40 credits. Log every charge. Only CC0 textures and models from the publisher's own site (for example Poly Haven), and list what you used. No Fab or marketplace items that need a licence accepted, no new accounts, no installs. If something needs a sign-in, a purchase or a permission, stop and tell me.
- Keep VRAM within 8 GB and note the real frame rate at 1080p.
- Somebody may be using the PC, so avoid taking over mouse and keyboard; work through code, command line and Unreal MCP.
- Take four 1920x1080 stills rendered by the game itself: (a) player's view of the bench and CRT, (b) close view of the CRT and decks, (c) view back into the room with the half-open door, (d) the camcorder on the back shelf with the bench beyond it.
- Judge your own stills hard before reporting: fix the weakest thing first, at least two passes.

REPORT BACK after step 1, and earlier if blocked: the four stills, honest view of what still looks weak, frame rate, minutes used, credits used. Do not go on to gameplay, Muse Video 2 or more spending until I reply. Stop only programs you started yourself.
```

## 2. 18:52, sửa hình rồi làm phần chơi được 90 giây

```text
The two draft stills are strong. Finish the second look pass, then go on to step 2 without waiting. This stays inside the 300 credits for the whole test; step 2 cap: 60 more credits (88.5 total). No Muse Video 2 yet.

Finish the look (about 20 minutes, no more):
- CRT: replace the placeholder with the real live view, and lower screen brightness so the picture is readable and not blown out.
- Lift the chair, the floor in front of the desk and the store-room corner just enough to read their shapes; keep the darkness and contrast.
- «FOR YOU» on the tape is stretched on both label and spine; fix proportions. The shelf bracket covers the prices on the TAPE COPIES sheet in the seated view; move one of them. Fix the mirrored notes by the store-room door.
- Keep the wall clock, tape-deck clock and on-tape timestamp consistent with each other. The upper deck blinking 12:00 is fine if it is clearly an unset clock.
- Then send the four stills: seated view, close CRT and decks, half-open door, camcorder on the back shelf.

STEP 2, the playable 90 seconds, C++ where it matters:
1. Sit at the desk; look around freely; pick up the FOR YOU tape; put it in the deck.
2. CRT: the shop from across the street (render this from the game itself with a hidden camera for now), about 8 s, with tape noise and tracking lines.
3. Cut to the hidden camera behind the player. Record the player's real position, view and actions from the first second, and replay them on a seated body on the CRT, about 20 to 40 s behind. It must be truly the player's own movements, not a fixed animation. Body: use the engine's bundled mannequin with simple dark clothing or a hoodie; no recognisable person.
4. On the tape the store-room door opens slowly. The real door stays still while the player looks at it, and has moved when they look back.
5. The player can stand, walk, find the camcorder on the back shelf by matching the angle. Its flip screen shows the desk live, with somebody sitting in the chair. When the player turns round, cut to black and show the title «CUỘN BĂNG CUỐI CÙNG».
Threat is human: no ghosts, monsters or gore. No loud cheap jump scare; let rain, tube hum, tape hiss, chair creak and silence do the work. Sounds: CC0 or generated within the cap, log each source.
- Keep at least 45 fps at 1080p in the worst view; the CRT and flip-screen captures can run at low resolution and 15 to 24 fps, which suits the look.
- Test the whole run yourself with an automatic player from start to title, three times, and check the replay really differs between runs. Record one run at real speed.
- Save working versions so any step can be rolled back.

REPORT: the four stills as soon as the look pass is done; then a short progress note with one picture about every 20 minutes; then the recorded run, what works, what is weak, fps, minutes and credits. Stop after that and wait.
```

## 3. 19:35, thêm hai cú giật mình

```text
New request: the game must be creepy AND have real jump scares. This replaces the earlier «no cheap jump scare» rule. Still no ghosts, monsters or gore: the threat is a human.

First finish and send the full-run video you are exporting now, as the baseline. Then build this version, keeping the baseline in its own copy:
1. Dread that builds: fluorescent hum that drops out, a floorboard or breath behind the player, the desk lamp dipping once, longer quiet before each scare.
2. Scare 1, middle (beat 4): on the tape the store-room door opens slowly, a long silence, then the REAL door slams behind the player with a hard sound and the room light cuts for a moment.
3. On the tape, the figure behind the player's chair is one step closer each time the picture glitches. The player is alone when they look round.
4. Scare 2, the end (beat 5): the camcorder screen shows someone in the player's chair; the picture glitches and the chair is EMPTY; when the player turns round, the hooded person is right in front of the camera, lunges, loud hit, cut to black, title. It must read clearly in about half a second: face mostly in shadow, natural human proportions, no comic look.
Sound carries this: quiet bed, sharp attack, no clipping. Avoid rapid strobing light. The extra beats should bring the run to about 90 s or more.

Credits: stay within the existing step cap (88.5 total so far); a better figure or mask model is allowed inside it. No accounts, no licence acceptance, no Muse Video 2 yet. Check both scares in three automatic runs with different look directions so the player cannot miss them, and keep at least 45 fps. Reply with your time estimate, then a still of the final scare as soon as it reads well.
```

## 4. 19:35, một phân cảnh chơi trọn

```text
New request: it need not be a full game, but there must be at least one scene that can be played through completely. So the target after the baseline video is ONE complete scene, about 3 to 4 minutes for a human player, same room, no new locations:
1. Simple title screen (New game, Quit), short text intro on black (night shift, Nov 17 1999, alone in the shop).
2. Ordinary work first, so the player settles: take a labelled customer tape from the tray, put it in the deck, press record, put the finished tape on the shelf. Then the phone rings once and nobody speaks. Then the unlabelled FOR YOU tape is in the tray.
3. The existing five beats, with the two jump scares and the building dread from my previous message.
4. Clear ending with the title, then back to the title screen; it can be replayed.
The player must always know what to do: one short objective line and an interact prompt, in English, no wall of text. Nothing may be skippable by accident or leave the player stuck: handle a player who wanders, looks away, waits or does things out of order. Mouse and keyboard, Esc pauses.
Order: baseline video, jump scares, then the opening work and title screen. At the end make a packaged Windows build that starts with a double click, and test the package itself, including out-of-order play. Same credit cap (88.5 total so far). Tell me your time estimate for the jump-scare version and for the complete scene.
```

## 5. 19:36, kịch bản cả tập và âm thanh

```text
The target is a full episode at the quality of a horror game sold on Steam, with startles like knocking at the door or opening a cabinet, and SOUND that is frightening in itself. Your plan and times are fine; keep the order (baseline video, then the scares). This is the full script the scenes must fit. It replaces my shorter list of the opening work. Same single room, about 6 minutes for a human player. Nothing supernatural: a man has been living in the store room and films every night clerk.

0:00 Title, two lines of text. Ordinary work: copy one customer tape, shelve it.
1:15 STARTLE 1, phone: rings hard in the quiet. Pick up: only breathing, and behind it the SAME hum and clock tick as this room (the call comes from inside).
1:50 Three slow knocks at the FRONT door. Nobody in the street. STARTLE 2: as the player leans to the glass, the mail slot bangs and the FOR YOU tape drops at their feet.
2:45 Play it: the shop from across the street, then the player from behind, 20 s late. The player presses eject, the tape comes out, and the picture KEEPS RUNNING, now live with no delay. It was never the tape.
4:10 Scratching in the supply cabinet. STARTLE 3: open it and boxes and tapes crash out. Then the quiet discovery behind them: a sleeping bag, food, a row of tapes with one date each, the last one tonight.
4:50 The same three knocks, now from the STORE-ROOM door, inside. On the TV that door opens slowly, long silence. STARTLE 4: the real door slams, dark for almost a second.
5:20 Each glitch on the TV puts the man one step closer to the player's chair; when they look round, nobody.
5:50 The camcorder: a man in the player's chair, glitch, empty chair. STARTLE 5: turn round, he is there, lunge, black.
6:15 Black: a tape is ejected, a pen writes a label. One new tape on the row with tonight's date. Title.

SOUND, as important as the picture:
- Bed: fluorescent hum, deck motor, wall clock, distant wind. Fear comes from taking layers AWAY: before every startle remove them one by one until 1.5 to 2 s of near silence.
- Everything has a place in 3D, binaural for headphones: breathing close behind the left ear, a floorboard behind, the man's steps that stop half a beat after the player stops.
- Each startle has a real source (bell, metal slot, falling boxes, door), very fast attack, clearly louder than the bed, limited so it never clips or hurts.
- The three-knock rhythm is the motif: front door, inside door, and under the last black.
- No music until the ending; only a slowed, warped tape melody from the TV speaker.
Use licensed or synthesised sounds; tell me the source and licence of each. Everything must work if the player wanders, waits or never turns round: trigger by where they look, with a fallback.

Build in this order so there is always a playable version: startles 4 and 5, phone and sound bed, front door and mail slot, eject trick, cabinet, title and ending, packaged build. If the total cannot be finished tonight, say which parts and when.
```

## 6. 19:39, sửa kịch bản sau khi một agent độc lập soát lỗ hổng

```text
Corrections to the full episode script, after an independent review. Where they differ from my last message, use these.

1. NO 20-second delay on the FOR YOU tape: a tape pushed through the slot cannot hold what happened 20 s ago. The tape shows the street, then the player's REAL recorded movements from the first minute of work (0:00 to 1:15). It then switches, unnoticed, to the hidden camera's live feed; pressing eject reveals that.
2. How the man moves (show traces, never magic): the store room has a back door to the alley, a second phone on the same line, and a loose panel into the supply cabinet. Whenever he changes place there is a footstep or a moved box. On the TV he stands half hidden behind the shelf end or boxes, in positions with real cover, so an empty look-round is believable. At the camcorder the picture is noise for about 2 s while he crosses the room.
3. New beat at 3:55, before the cabinet: the player tries to leave. The key hook is empty, the phone line is dead with a cut cord. This gives a reason to stay and to search.
4. The camcorder must NOT be findable early: hide it behind tapes until 5:20, start with the store-room door fully SHUT, and put the first shelving task on a different shelf. When the light goes out in startle 4, its red REC dot shows between the tapes and leads the player there.
5. In the cabinet the row of dated tapes has a label for tonight but an EMPTY slot. In the last black we hear eject, pen, then the three knocks, and the slot is filled.
6. Do not give every startle the same tell. Phone: no warning, in the middle of work. Mail slot: after knocks. Cabinet: short pause. One long silence where NOTHING happens, before the inside knocks. The sleeping bag gets no sound at all.
7. No beat may wait for ever or fire unseen: a sound lure first, then a fallback that is felt from any view direction. Test a player who ignores the phone, the tape, eject and the cabinet.

Your current work on the final lunge stays valid. For the slam scene, only the red dot and the shut door are new. Send your revised times once.
```

## 7. 19:42, góp ý sau lượt chơi đầu tiên

```text
I watched stills of the baseline video every 3 s and looked at its waveform. The picture holds up. Fix these within the planned steps, by priority:
1. Sound is the weakest part: the waveform is one thin flat bed for almost the whole run, with only the tape static and the final hit standing out. Give the bed separate layers that can be heard dropping out one by one, positioned breaths, floorboards and steps, and let the startles rise far above it. Send a waveform picture and the loudness numbers with the next video.
2. The seated man is visible behind the camcorder before the player looks at the flip screen: keep him out of the direct view (tapes or shelf edge in the way, or dark) until the screen has been seen.
3. The FOR YOU label shows its text twice (a second FOR YOU below the first, also in the hand). Add a hand or at least a believable hold for the tape.
4. TV picture: less saturated, the person larger in frame.
5. The on-screen title is Vietnamese while everything else is English: use THE LAST TAPE in the game.
Leaving the cabinet or the key beat for later is a last resort: opening a cabinet was asked for by name, so if time runs short drop the key and phone-line beat first.
```

## 8. 19:45, lời kể, lời thì thầm và ba chi tiết

```text
The baseline has the right vibe. Keep that look. The person in the chair at the camcorder is confusing, because he is seen too early. More shocking details and spoken lines are wanted. Add:

NARRATION, first person, past tense, told by the survivor, short white lines on black or low on screen:
- Opening: «November 1999.» / «I took the night shift because nobody else wanted it.» / «The guy before me just stopped showing up.»
- Epilogue after the last black: «I got out.» / «The police found forty-three tapes.» / «I was on the last nine.» / «Two weeks later, a tape came through my front door.» Then the three knocks, then the title THE LAST TAPE. This replaces the pen-and-label ending; the empty slot for tonight stays in the cabinet.

SPOKEN, a man's low whisper, calm, never shouting, with subtitles:
- Phone, after several breaths: «You're sitting in my chair.»
- After the final lunge, in the dark, close to the left ear: «Thanks for keeping it warm.»
Use a stock synthetic voice (no real person's voice, no new accounts), through Higgsfield audio inside the credit cap; make two or three takes and pick the most natural. Phone line filtered to telephone bandwidth.

THREE DETAILS:
- Jacket: the player's jacket hangs on a hook by the front door from the start. By the cabinet beat the hook is empty; the man on the TV and in the chair wears that jacket.
- Chair: after the player returns from the front door, the chair has turned to face them. No sound, no hint.
- Photo: in the cabinet, a snapshot of the player asleep at the desk, seen from behind or face hidden.

CHAIR REVEAL order is essential: camcorder screen first (someone in the chair), noise, empty chair, then turn round and he is there. The direct view past the camcorder must not show him before that.

The lines and the chair reveal are must-have. The jacket and the chair are cheap; the photo can wait. Startles 4 and 5 still come first. If this moves 20:30 or 22:15, tell me.
```
