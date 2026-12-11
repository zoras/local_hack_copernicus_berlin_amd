# Cup run: local vision drives the robot to a paper cup

Stage line: “The laptop sees the cup. The robot drives to it. Nothing goes to the cloud.”

The teammate is [mischa-robots](https://github.com/mischa-robots). The body is the tracked robot in the room: two cameras as eyes, a front claw, and eight wheels, four on each caterpillar track. The brain is the Ryzen AI 9 HX 370, running Gemma-4-E2B-it through Lemonade. GAIA’s tools are look, drive, grab, and stop.

About four hours are left. One behavior, rehearsed on a clear floor.

![The robot: two eye cameras, a front claw, and caterpillar tracks, with the paper cup in front.](robot.jpg)

## What the robot actually is

From [robot-control](https://github.com/mischa-robots/robot-control) and [agentic-robot](https://github.com/mischa-robots/agentic-robot):

- Jetson Nano on the back, Ubuntu, I2C, PCA9685
- Eight wheels, four per side, geared into two tracks. `agentic-robot` drives Motor1 as the whole left track and Motor2 as the whole right track. Do not command eight motors. Speeds below `0.5` are forced to stop because this robot is heavy and a slow stall can burn a motor. Pulses will lurch. Keep them short.
- Two eye cameras. `agentic-robot capture` writes one stereo JPEG. Use that one image. Do not build a new stereo pipeline.
- The claw is a separate grey motor on the front. `drive` does not close it. Ask Mischa which channel or servo command he already uses, and wrap that as `grab()` and `open()`. Do not invent a new gripper mechanism.

The demo sequence is fixed. Creep until the cup is centered and near, stop the tracks, then close the claw once. The model never chooses a wheel speed or a claw angle.

## Why this can win

Every other team will show a chatbot. A robot that rolls up to a cup in the room is the demo. The AMD half is still real: the picture is classified on the HX 370, the tool call is local, and the Jetson only receives motor numbers.

Do not turn off the link between the laptop and the Jetson. That link is the robot. Turn off internet, or show Lemonade bound to `127.0.0.1`, and say the frame never left the room.

## Control law

The model does not pick PWM. Small vision models are bad at continuous control and fine at “the cup is left of center.”

Each cycle:

1. Jetson saves one frame. Laptop fetches it over the LAN.
2. Lemonade vision returns JSON only: `visible`, `horizontal` (`left` | `center` | `right`), `distance` (`far` | `near` | `here`).
3. Code maps that to one short drive pulse, then the watchdog is refreshed:

| Seeing | Command |
| --- | --- |
| not visible | slow spin in place, one direction only |
| left | creep, left side slower |
| right | creep, right side slower |
| center and far | both sides forward, slow |
| center and near, or here | stop both tracks, then `grab()` once |

Clamp every command. One second of motion, then look again. If the model call is slow, the 5-second watchdog stopping the robot is a feature. Downscale the frame to about 720p before the call. A 4K image on a big model will eat the demo.

Use a small vision model, not Qwen4-35B and not the 23 GB Qwen3.6, for this loop. Start with **Gemma-4-E2B-it** (`lemonade pull`). One decision in a couple of seconds beats a smarter model that thinks for fifteen. If that model cannot find a white cup on a floor, switch to **Qwen3.5-4B** and stop changing models.

## Demo (60 seconds)

1. Paper cup on the floor, robot about a meter away, cup a little left of center. Empty lane. Someone’s hand on the hardware stop.
2. Say the line. Press start.
3. The laptop shows the live frame, the three JSON fields in big type, and the drive command.
4. The robot creeps, corrects, and stops at the cup.
5. Tracks stop. The claw closes once on the cup.

Rehearse that exact layout twice. Do not invite the judges to rearrange the room unless the first run already worked.

## Build

- On the Jetson: daemon up, `capture` returns a JPEG, `drive` and `stop` work, dashboard STOP is on a screen the judges can see. Speed cap at the lowest value that still moves the robot.
- On the HX 370: Lemonade plus Gemma-4-E2B-it. One saved photo of the cup returns the JSON.
- Glue, one Python process: fetch frame, call `http://localhost:13305/api/v1` (if that 404s, try `/v1`), parse JSON, map to a drive call over SSH or the robot’s HTTP API, repeat. GAIA tools can wrap those three calls if the import is quick. A plain loop that you describe as the agent is enough if GAIA fights you after 14:30.
- One page: frame, the three fields, last command, a STOP that calls `agentic-robot stop`.

Fake cups in software are useless. The only test is the real cup on the real floor.

## Clock

- **Now–13:30.** Mischa: motors, camera, stop, which API. Someone else: Lemonade pull and one cup photo to JSON. Agree the floor lane and who holds the stop.
- **13:30–15:00.** The loop drives toward a cup that starts in view. No grab yet.
- **15:00–16:00.** Centering is reliable. Add the one claw close Mischa already has. Page with the three fields and STOP.
- **16:00.** Freeze. Two full rehearsals. Fix only what breaks that path.
- **16:40.** One person talks, one person watches the robot, one person holds the stop.

## Cut if it is 15:30 and the robot is not centering

Drop stereo, drop GAIA, drop the grab. Keep one camera, the JSON labels, the code that maps them to `drive`, and the stop button. A robot that reliably creeps to a cup beats a robot that sometimes picks it up.

## Safety

Low speed, short pulses, watchdog left on, no people in the lane, cup only, hardware stop within reach. The first drive command is in an empty patch of floor, before the cup is in the way.
