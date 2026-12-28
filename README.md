# Ritto 7630 TwinBus Smart Intercom

Turning a [Ritto 7630](https://www.ritto.de/) TwinBus apartment intercom into a
fully integrated Home Assistant device with a Seeed XIAO ESP32-C6 and ESPHome.

I rent a flat with one of these old TwinBus intercoms on the wall. It does
exactly one thing: it chimes, and if I happen to be standing next to it I can
press a button to buzz the street door open. I wanted more than that. I wanted my
phone to tell me who is at the door, I wanted to buzz people in from anywhere, I
wanted parcels to end up in the hallway when I am not home, and I wanted to let
myself in without digging for keys when I come back with my hands full.

There are a handful of existing projects that smarten a TwinBus (Shelly, Wemos,
powering the board from the bus, see [sources](#sources-and-inspiration)), but
each made a trade-off I did not want: not really telling the two bells apart, or
hanging off the unreliable bus voltage for power. So I put an oscilloscope on the
thing, worked out how it signals, and built my own. The code is the easy part.
The interesting work, and most of this write-up, is the reverse engineering.

![The finished node installed behind the intercom](images/hardware/installed.jpg)

## What I wanted it to do

- Know the difference between the **apartment bell** (someone at my flat door
  inside the building) and the **street bell** (someone at the main entrance).
- Send a **phone notification** when either one rings.
- **Open the street door** from my phone, from anywhere.
- A **parcel mode**: when I am out and a delivery rings, open the door
  automatically so the courier can leave the box in the hallway.
- A **one-tap "let me in"** for myself and a few trusted people.

## The starting point

The Ritto 7630 is the indoor handset of a TwinBus system. Everything (both door
stations and all the flats) shares a single two-wire bus that carries power and
signalling together. The board chimes with two different tones, one for the
street door and one for the apartment door, and it has a button that briefly
energises the door opener at the street station.

To make this smart I needed three things from the board: a clean signal for "the
street bell rang", a clean signal for "the apartment bell rang", and a way to
trigger the door opener myself. None of that is exposed as a tidy interface, so I
had to find it on the board.

## Reverse engineering the bus

I tapped the candidate signal lines on the back of the board against ground and
rang each bell while watching them on a scope.

![Oscilloscope on the intercom signal lines](images/hardware/measurement-setup.jpg)

Two lines turned out to matter. On the scope, channel 1 (blue) is the chime line
and channel 2 (yellow) is the apartment line.

**Street door.** The chime line normally sits at ground and jumps to a clean
digital HIGH of about 5V for a fixed length of time (around 500 ms), then drops
back. The apartment line does not move at all.

![Street door: a single chime pulse](images/oscilloscope/doorbell-outside.png)

**Apartment door, short press.** Now the apartment line, which normally idles
HIGH at about 5V, gets pulled to ground for exactly as long as the button is held.
The button behind the wall is just a mechanical contact that shorts this line to
ground while pressed. The chime line fires its 500 ms pulse too, but not at the
same instant.

![Apartment door, short press](images/oscilloscope/doorbell-apartment-short.png)

**Apartment door, long press.** I measured a short and a long press on purpose, to
find out what the chime pulse is actually tied to. Both shots are triggered on the
chime pulse (channel 1), so it sits at the centre of the screen in each. Notice
that the apartment line's **falling** edge lands at the same spot in both, while
its rising edge (the moment I let go) moves with how long I held the button.

![Apartment door, long press](images/oscilloscope/doorbell-apartment-long.png)

So the chime always fires a **fixed delay after the press begins** (a little over
three divisions on the 500 ms/div grid, so roughly 1.6 s), and the press duration
does not matter at all. The
trigger for the whole event is the falling edge of the apartment line. This is why
the firmware only reacts to that falling edge, and why a fixed blocking window is
enough to swallow the chime echo that follows.

Here is the catch that shapes the whole design: the chime line pulses for **both**
bells, so on its own it cannot tell them apart. The discriminator is the apartment
line. If it drops to ground, the ring was the apartment bell; if it stays HIGH,
the ring was the street door.

![How the two signals distinguish the bells](images/signals.svg)

This matches what others mapped on the same board (see
[quhfan.de](https://quhfan.de/post/ritto-twinbus-7630-smart-home-assistant/) and
the [deh0511 TwinBus pinout](https://deh0511.de/twinbus/)). The signals sit on
bare solder pads at the edge of the handset board, in two groups: three pads
next to the green bus plug and seven along the bottom edge.

![Where the six pads are on the Ritto 7630 board](images/hardware/ritto-board-pads.svg)

| # | Pad | Behaviour |
| --- | --- | --- |
| 1 | GND | Ground |
| 2 | KLINGEL (chime) | Goes to ~5V on **any** ring |
| 3 | +24V | Bus voltage, not used here |
| 4 | ETAGE (apartment) | Idles at ~5V, **drops to ground** on an apartment ring |
| 5 | Door opener | Buzzes the street door when **pulled to ground** |
| 6 | GND | Ground, same net as pad 1 |

The numbers are the ones quhfan.de uses. They are not printed on the board, and
deh0511.de counts the same signals as 03 to 09 (04 chime, 06 apartment, 08 door
opener). My board is revision HW:16 (7630.0.006.16).

Pad 3 carries the 24V bus voltage and sits directly next to the chime pad. I left
it alone. A solder bridge between pads 2 and 3 is the one mistake to avoid here.

The scope also answers the practical question of how to interface safely. The
signalling happens at about 5V, while the bus as a whole runs at +24V. I read the
~5V level directly off the traces (the captures top out around 4.8V), and that is
the number I size the input resistors against further down.

## How the firmware uses all this

With the signals understood, the logic is small:

- **ETAGE (pad 4) → GPIO D9.** When it drops to ground, an apartment ring is
  happening.
- **KLINGEL (pad 2) → GPIO D10.** Pulses on every ring.
- Because KLINGEL also pulses during an apartment ring, the firmware **blocks the
  KLINGEL line for a few seconds whenever ETAGE fires**. That leaves a bare
  KLINGEL pulse meaning "street door" and an ETAGE drop meaning "apartment door".
- **Door opener (pad 5) → GPIO D8.** A short pulse pulls it to ground and
  buzzes the street door.

That blocking flag is the heart of [`esphome/ritto-intercom.yaml`](esphome/ritto-intercom.yaml).
Home Assistant only ever sees two clean binary sensors and an "Open Door" button;
the raw bus inputs and the relay stay internal to the node.

## The circuit and build

I did not want to wire the ESP32 directly to a 24V bus, so every line between the
intercom and the XIAO goes through an **optocoupler** for galvanic isolation: two
on the inputs (KLINGEL, ETAGE) and one on the output (door opener). The XIAO is
powered over USB-C, which sidesteps the unreliable bus voltage entirely.

### Wiring

![Schematic: three optocouplers between the Ritto pads and the XIAO](images/schematic.svg)

| Ritto pad | Role | Through | XIAO pin |
| --- | --- | --- | --- |
| 2 KLINGEL | chime, any ring | R1 470Ω, LED of OK1 | D10 |
| 4 ETAGE | apartment line | R2 470Ω, LED of OK2 | D9 |
| 5 Door opener | buzz street door | transistor of OK3 | D8, through R3 220Ω |
| 1 GND | Ritto ground | LED cathodes of OK1 and OK2, emitter of OK3 | not connected |
| — | XIAO ground | emitters of OK1 and OK2, LED cathode of OK3 | GND |

The two grounds stay separate. Ritto GND only ever meets the intercom side of the
optocouplers and XIAO GND only the other side; joining them would defeat the
isolation.

On the build photo the screw terminals are labelled (left to right) TÜR
(door opener), KLINGEL, ETAGE, and Ritto GND. The XIAO is wired to D8, D9, D10 and
GND. The drawn lines use the same colours as the schematic. OK3, the left one of
the three optocouplers, sits turned by 180° compared to the other two, because its
LED faces the XIAO and its transistor the intercom.

![Perfboard, component side with labelled terminals](images/hardware/pcb-front.jpg)

![Perfboard, solder side](images/hardware/pcb-back.jpg)

### Sizing the resistors

Each optocoupler LED needs a series resistor. A PC817 LED drops about 1.2V and is
comfortable anywhere between 5 and 10mA:

- **Inputs (KLINGEL, ETAGE):** driven by the signal lines, which top out at about
  4.8V. I fitted **470Ω**, which gives (4.8 − 1.2) / 470 ≈ 7.7mA. Anything up to
  680Ω (about 5mA) leaves the PC817 plenty of margin.
- **Output (door opener):** driven by the XIAO's 3.3V GPIO. **220Ω** gives
  (3.3 − 1.2) / 220 ≈ 9.5mA.

### Bill of materials

| Part | Notes |
| --- | --- |
| Seeed XIAO ESP32-C6 | The controller |
| 3 × PC817 optocoupler (or similar) | 2 inputs, 1 output |
| 2 × 470Ω resistor | Input optocoupler LEDs (R1, R2) |
| 1 × 220Ω resistor | Output optocoupler LED (R3) |
| Perfboard | Any small prototype board |
| 4-position screw terminal | Connection to the Ritto pads |
| 4 thin wires, about 20 cm | From the screw terminal to pads 1, 2, 4 and 5 |
| 2.4GHz antenna with U.FL plug | Optional, see [Flashing the firmware](#flashing-the-firmware) |
| USB-C cable + 5V supply | Power |

I used a piece of perfboard because that is what I had. A proper PCB or even a
small breadboard would do the same job.

> [!NOTE]
> Pin polarity matters in the firmware. ETAGE idles HIGH, so the LED of OK2 is lit
> at rest, its transistor conducts and D9 reads LOW. An apartment ring turns the
> LED off and the internal pullup takes D9 HIGH. KLINGEL is the other way round:
> OK1 only conducts during a ring and pulls D10 to ground, hence `inverted: true`.
> The `delayed_on` filters debounce the lines. Do not change these without
> rechecking against the scope captures above.

### Test it on the bench first

It is much easier to find a wiring mistake on the desk than behind the handset.
Flash the XIAO (next section), leave it on USB and watch `esphome logs`. All you
need besides that is a separate 5V source, for example a second USB supply or
three AA cells, with its minus on the Ritto GND terminal. Give the node a few
seconds after boot before you start:

1. **Chime input:** touch plus to the KLINGEL terminal for a second. The log shows
   `Doorbell Main` going ON.
2. **Apartment input:** hold plus on the ETAGE terminal (that is the idle state),
   then take it away. The log shows `Doorbell Apartment` going ON.
3. **Door opener:** connect plus through a 1kΩ resistor and an LED to the TÜR
   terminal. Press "Open Door" in Home Assistant: the LED flashes for half a
   second.

Do not borrow the 5V from the XIAO for this test. That would tie the two grounds
together and hide exactly the kind of mistake the test is meant to find.

## Flashing the firmware

The full config is [`esphome/ritto-intercom.yaml`](esphome/ritto-intercom.yaml).
Wi-Fi credentials and the API encryption key live outside it, so copy the example
secrets file first:

```bash
cp esphome/secrets.yaml.example esphome/secrets.yaml
openssl rand -base64 32                     # paste as api_encryption_key
# edit esphome/secrets.yaml

esphome run esphome/ritto-intercom.yaml     # build, flash over USB (OTA afterwards)
esphome logs esphome/ritto-intercom.yaml    # stream logs
```

The config switches the XIAO to its external antenna on boot; drop that block if
you use the internal one.

The key is not an optional extra. Without it, anything on your Wi-Fi could press
"Open Door" or flash its own firmware onto the node. The same key protects OTA
updates, and Home Assistant asks for it once when you add the device.

## Living with it

Once the node is adopted, Home Assistant has two binary sensors
(`...doorbell_apartment`, `...doorbell_main`) and a `...open_door` button. The
example automations are in [`home-assistant/`](home-assistant/), translated to
English with secrets replaced by placeholders. This is where the project actually
earns its keep.

**Knowing who rang.** Every ring sends a Telegram message. The street-door message
carries an inline "open door" button, so I can buzz someone in straight from the
notification without opening any app. A small retry loop makes it robust against
Telegram timeouts, which were the one annoying source of missed notifications
early on.

**Parcel mode.** This is the feature I use most. When I am not home and expecting
a delivery, I send the bot `/postmode_on`. The next time the street bell rings,
the door opens automatically after three seconds and the courier leaves the parcel
in the hallway. I never have to be there or even react. `/postmode_off` puts it
back to normal, and `/postmode` reports the current state. It runs locally on
Home Assistant, so it does not depend on the Telegram round-trip.

**Letting myself in.** Coming home with full hands and fishing for keys is exactly
the kind of small daily annoyance worth automating away. Each trusted person gets
their own unguessable webhook URL that buzzes the door. On my phone it is a single
tap: an iOS Shortcut on the Home Screen (or an NFC tag by the door), an HTTP
request automation on Android. Walk up, tap, door opens.

### Setting up the personal door button

1. In `home-assistant/automations/webhook-access.yaml`, give each person a long
   random `webhook_id`.
2. The webhook URL is `https://<your-ha>/api/webhook/<that-id>` (POST).
3. **iOS:** Shortcuts → new shortcut → "Get Contents of URL" pointing at that URL,
   method POST. Add it to the Home Screen, or trigger it from an NFC tag.
4. **Android:** any HTTP-request automation app (HTTP Shortcuts, Tasker, etc.)
   calling the same URL.

Keep it behind HTTPS and treat the webhook ids like passwords for your front door,
because that is what they are.

## Sources and inspiration

- [deh0511.de TwinBus](https://deh0511.de/twinbus/) — bus and terminal pinout
- [quhfan.de: Ritto TwinBus 7630 in Home Assistant](https://quhfan.de/post/ritto-twinbus-7630-smart-home-assistant/) — the numbered board legend
- [nicht-trivial.de: Ritto zu MQTT](https://www.nicht-trivial.de/index.php/2018/02/14/ritto-zu-mqtt/)
- [XIAO ESP32-C6 antenna switching](https://wiki.seeedstudio.com/xiao_esp32c6_getting_started/)

## License

[MIT](LICENSE)
