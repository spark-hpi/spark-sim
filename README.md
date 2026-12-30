# SPARK Sim

A simulator for the [Zumo 2040](https://www.pololu.com/product/5010), a small tracked robot from Pololu. You write the same MicroPython program you would copy onto the robot, press Run and watch what it does. Everything runs in your browser.

![Two robots in a sumo match](docs/media/sumo.webp)

I built it for a SPARK robotics hackathon, where the teams used it to test their code.

## How close is it to the real robot?

The code runs in real MicroPython, with the same memory limit as on the robot. The physics come from MuJoCo. Reading a sensor takes as long as it does on the board, so your loops run at about the same speed.

It's still a simulation. Batteries get weak, tracks wear down, and two real robots on the same line give you different sensor values. So calibrate on the robot you're going to use, and always test there before it counts.

## Run it

```bash
npm install
npm run dev     # http://localhost:5173
npm test
```

You can also run a match without a browser. The same seed always gives the same match.

```bash
npx tsx tests/match.ts src/examples/sumo_starter.py src/examples/sumo_starter.py \
  --arena dohyo --press A@0.2 --seed 7
```

## Host it yourself

```bash
npm run build
node deploy/serve-practice.mjs 8099 ./dist
```

If you use your own server, it has to send these two headers. Without them the browser blocks `SharedArrayBuffer` and nothing starts.

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

## What's in it

There's a mini sumo ring, a line track and an empty table, with an example program for sumo and one for following a line.

You can scrub back through a run, plot the sensors and your own `print`s, and see in 3D what the robot sees. The test bench runs many matches at once and gives you the win rate. When you're happy with your program, download it and copy it to the robot.

![A robot following the line](docs/media/line.webp)

## Finding your way around the code

```
src/world/      physics, motors, battery, sensors, rules
src/robot/      MicroPython and the simulated zumo_2040_robot library
src/ui/         editor, 3D view, charts, docs
src/shared/     arenas and robot constants
src/examples/   example programs
tests/
```

The world and every robot run in their own worker. When a robot reads a sensor it waits until the world has caught up, so the result doesn't depend on how fast your computer is. There's more on that in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

For your own event you can add arenas, rules and your own look with `registerArena`, `registerRuleHandler` and `setBrand`.

## License

[MIT](LICENSE). What I used from others is listed in [NOTICE](NOTICE), mainly MuJoCo, MicroPython and Pololu's [zumo-2040-robot](https://github.com/pololu/zumo-2040-robot) library.
