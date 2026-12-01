# 15 · A countdown of its own

2026-11-04

Tonight I was on a coffee chat, tapped my 15:00 Coffee Chat key, and
got the yellow triangle. A focus round was still going on my XL, and
the XL was off, so I couldn't even get to the key that would stop it.
I just watched the clock on my laptop like it's 2019.

## Why it happened

The Coffee Chat key was a Timer key: one task, one round, 15 minutes
of "focus". And the plugin runs one task at a time on purpose (see
journal 07), so a stray tap can't end a session. That rule did its job
perfectly. It just had no idea a coffee chat isn't a focus session.

There were three ways out:

- Let the Coffee Chat key take over whatever's running. That ends a
  real focus round to time a chat, and it still logs the chat as focus.
- Grab a countdown plugin from the Marketplace. I don't want one more
  plugin for a thing my own plugin already knows how to draw.
- A new key in this plugin that isn't a task at all.

I went with the third.

## What I built

A Countdown key. Tap to start, tap to pause or carry on, hold to reset.
At 0:00 it turns pink and says Done, and the next tap puts it back to
15:00. The minutes and the word on top are settings, with Coffee Chat
and 15 as what a fresh key shows.

![The Countdown key waiting, counting, paused and done](assets/15-a-countdown-of-its-own/key.png)

It lives in `src/countdown.js`, and the thing that matters is what it
doesn't touch: it never calls `act()`, so it never meets the "busy"
check, and it never hands anything to the history. No focus minutes,
no streak day, nothing toward the goal. Each key gets its own
countdown, kept by key, so two of them don't share a clock either.

I didn't write a new drawing for it. Its face comes out in the same
shape the Timer hands to `drawKey`, as a one-round timer, so it looks
exactly like the old Coffee Chat key. The one thing `drawKey` learned
is a "done" tone, colored like a break, so 0:00 reads as finished and
not as switched off.

The once-a-second tick only redraws a Countdown key while it's
counting, plus one last time on the tick it hits zero. After that the
Done picture just sits there (journal 13 is why I care).

## Did it work?

The tests drive it with a handed-in clock: start, pause for fifteen
minutes, carry on, and the pause doesn't eat the chat. A tap at zero
resets instead of pausing a finished countdown. Junk in the minutes
box goes back to 15.

Then the pretend deck with every key pressed at once and the
countdown set to 0.05 minutes. The Focus timer started at 45:00, the
countdown ran 00:03, 00:02, 00:01, Done, both at the same time, and no
alert anywhere. After a plugin restart, Countdown showed up in the
Stream Deck app's list under Pomodoro without restarting the app.

## What's not in it

It forgets where it was if the plugin restarts mid-chat. It also makes
no sound at zero, because a Glass chime during a Zoom call is a lot.
If I end up wanting a nudge, that's a setting for later.

## What I learned

- A rule that protects one kind of thing (focus sessions) shouldn't
  quietly apply to a thing that only looks like it. The Coffee Chat
  key looked like a timer, so it got timer rules.
- Reusing the drawing by matching its input shape beat writing a
  second key picture that would drift from the first.
