# How it's built

```mermaid
flowchart LR
  UI["Page<br/>editor, 3D view, charts"] -- "start, stop, buttons" --> W["World worker<br/>physics, battery, sensors, rules"]
  W -- "60 pictures a second" --> UI
  R1["Robot worker 1<br/>MicroPython"] <-- "shared memory" --> W
  R2["Robot worker 2<br/>MicroPython"] <-- "shared memory" --> W
```

The world and every robot run in their own worker. There's no server. Your code stays in your browser.

## Time

This is the most important part. Every robot has its own simulated clock. Its program runs until it needs something from the world, for example a sensor value, or until it has used one millisecond. Then it writes down what time it is for it and waits. The world answers the requests in the order of those times. Before each answer it moves the physics to exactly that moment.

That has two effects:

- The result doesn't depend on how fast your computer is. The same seed gives the same match, to the millisecond.
- Your loops run at about the speed they have on the robot. The simulator counts bytecodes, and reading a sensor takes as long as on the board. Reading the line sensors takes about 1 ms, for example.

If a program doesn't ask for anything for five real seconds, it gets disconnected so the others can go on.

## Where to find what

| | |
|---|---|
| `src/shared/zumo-spec.ts` | every number about the robot, and where it comes from |
| `src/shared/arenas.ts` | the arenas: shape, picture and what the line sensors see |
| `src/shared/protocol.ts` | what the robots and the world say to each other |
| `src/world/mjcf.ts` | the robot as a MuJoCo model |
| `src/world/world.ts` | motors, battery, sensors and the order of time |
| `src/world/rules.ts` | sumo, race and the other games |
| `src/robot/runtime.ts` | starts MicroPython and connects it to the world |
| `src/robot/python/` | the simulated `zumo_2040_robot` library, `time`, `machine` and timers |
| `src/ui/` | everything you see |
| `vendor/micropython/` | the MicroPython build, explained in [BUILD.md](../vendor/micropython/BUILD.md) |

## The robot

Every number in `zumo-spec.ts` is marked. `DB` is from the datasheet or Pololu's library, `STEP` is measured in Pololu's CAD model, `DER` is calculated from those and `EST` is a guess.

- **Tracks:** four rollers per side that turn together. MuJoCo has no tracks.
- **Motors and battery:** the voltage drops under load and with an empty battery. The top speed is about 0.65 m/s, like Pololu says. Each motor is a bit stronger or weaker than the others.
- **Blade:** an edge with a round lower side. Height and tilt are slightly different for each robot. Both are guesses, and they decide a lot of sumo matches.
- **Line sensors:** each one looks at a spot of about 5 mm, so an edge is a ramp and not a jump. In the air they read 1024, like black.
- **Proximity sensors:** rays from the front and the sides, with the six brightness levels of the real robot.
- **Memory:** a fixed limit, so you get a `MemoryError` like on the robot.

## Tests

```bash
npm test                        # the world: speed, sensors, battery, rules
npx tsx tests/runtime-check.ts  # real programs on the simulated robot
node tests/mp-build-check.mjs   # the MicroPython build
```

## What's missing

- Grip, blade height and a few other values have not been measured on real robots yet. [calibration/](../calibration/README.md) explains how to do it.
- Extra sensors on I2C don't work.
- `asyncio.run` doesn't work.
- Numbers with decimals are more precise than on the robot, and cleaning up memory takes no time.
- The infrared light of one robot doesn't disturb the others.
- Each robot has one program file. You can't import your own modules.

## Adding something

**An arena:** write a function like the ones in `src/shared/arenas.ts` and register it with `registerArena`. If it needs its own scoring, add that with `registerRuleHandler`. The page and the tests find it by themselves.

**A sensor:** it needs a request in `protocol.ts`, an answer in `world.ts` with the time it really takes, the Python side in `src/robot/python/` and a check in `tests/runtime-check.ts`.

**A number:** put it into `zumo-spec.ts` and say where it's from.
