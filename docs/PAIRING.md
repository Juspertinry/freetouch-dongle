# Pairing CV1 Touch controllers

A CV1 Touch remembers one host: its headset, or a FreeTouch dongle. Pairing it to the dongle
replaces its pairing with a headset (pair it with the Oculus app again to go back), and nothing else
on the controller changes: its firmware is never written.

The controllers must run their standard Touch firmware, which every controller that has worked with
a Rift does.

## Pair one controller

1. Run `freetouch-cli pair`. The dongle pauses its link to the controllers it already has and
   listens for up to 60 seconds.
2. Put the controller in pairing mode:
   - **left**: hold **Menu + Y**
   - **right**: hold **Oculus + B**

   and keep holding until `freetouch-cli` reports the result.
3. `freetouch-cli` prints `paired`, and the dongle goes back to polling every paired controller,
   the new one included.

If it says `no controller in pairing mode within 60 s`, run it again and put the controller in
pairing mode sooner. If it says `pairing failed`, bring the controller closer to the dongle and try
again. A failed attempt changes nothing on the controller.

An app with dongle support pairs the same way: it sends the pair command (`P`) and watches the
pairing status records (docs/PROTOCOL.md).

## Reply slots, and more than two controllers

> **Experimental branch.** This firmware (0x0310) uses reply timings of its own, not the ones
> Meta used. Every controller paired under older firmware has to be paired again at the new times.
> Stay on `main` unless you want more than four controllers on one dongle.

The dongle polls every 2 ms and each controller answers at its own fixed delay after the poll, its
**reply slot**. Pairing writes that delay into the controller. Without one given, the dongle picks
by hand: 875 us for a left controller and 1100 us for a right one, so a plain pair of controllers
needs nothing more.

Two controllers of the **same hand** need different slots, or their replies collide. Five fit, 225
us apart. With more than two controllers, pair every one at its time below, the first two included:

| Slot | Time | Controller | Pair with |
|---|---|---|---|
| 4 | 650 us | second left | `freetouch-cli pair 650` |
| 1 | 875 us | first right | `freetouch-cli pair 875` |
| 2 | 1100 us | first left | `freetouch-cli pair 1100` |
| 3 | 1325 us | second right | `freetouch-cli pair 1325` |
| 5 | 1550 us | third left | `freetouch-cli pair 1550` |

In time order the hands alternate, and that matters: a configuration reply (a calibration read) is
longer than an input report, and while the dongle takes one in it misses the start of the next
slot's reply. Controllers of one hand all answer a read of that hand, so two of them in neighbouring
slots lose the later one's replies, and its calibration cannot be read while the other is awake.
Neighbours of the other hand only lose an input report now and then. Slots 1 and 2 are the first
pair of hands, 3 and 4 the second, 5 the third: a host can tell units apart by slot number.

A controller takes a new delay only after it restarts: pull its battery once after pairing.

Firmware before 0x0310 used four slots, 250 us apart (1000, 1250, 1500 and 750 us for slots 1-4).
Controllers still paired at those times keep their slot numbers, so they can be moved one at a
time, but an old time and a new one overlap on air: move them all before adding a fifth.

Delays from 400 to 1620 us are accepted. Replies start late below about 650 us, and one must end
before the dongle stops listening ahead of the next poll (about 1940 us; a reply takes about 320 us).

Two controllers of one hand share the hand's radio session. They are told apart by their reply slot
(every input record carries it), but a haptic command goes to the session, so it buzzes both.

## Checking

`freetouch-cli monitor` lists each controller once a second by hand and slot, with its report
rate, signal strength and live inputs. Press buttons to see which controller is which.

Reports that do not decrypt are counted separately. A few are radio corruption that got past the
packet checksum and are dropped harmlessly; a steady stream means something is wrong with the link
and is worth a bug report with `freetouch-cli monitor` output.

A controller paired to a headset or to another dongle listens on that host's radio address, so it
does not appear here at all until it is paired to this dongle.

## After a firmware update

Nothing to do: updates keep the dongle's identity and so every pairing (docs/INSTALL.md). Only a
chip erase or a bootloader update can clear it; then pair every controller again.
