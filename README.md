<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/match-still.webp">
  <img src="docs/media/match.webp" alt="Two simulated robots in a sumo ring, one pushes the other out" width="100%">
</picture>

# SPARK Sim

A simulator for the [Zumo 2040](https://www.pololu.com/product/5010), a small tracked robot from Pololu. You write the program you would copy onto the robot, press Run and watch it drive out of the ring on its own. All of it runs in your browser, so you don't have to pick anything up from the floor.

I built it for a SPARK robotics hackathon, where the teams tested their code with it.

![The simulator with the editor, the ring and the robot's sensors](docs/media/sumo.webp)

There's a sumo ring, a track with a line to follow and an empty table to try things out. After a run you can go back to any moment and see what the sensors saw. If you want to know whether a change really helped, let two versions play many matches and look at the win rate.

## Start it

```bash
npm install
npm run dev     # http://localhost:5173
```

`npm test` checks speed, sensors, battery and the rules without a browser. You can also play a single match that way. The same seed always gives the same match:

```bash
npx tsx tests/match.ts src/examples/sumo_starter.py src/examples/sumo_starter.py \
  --arena dohyo --press A@0.2 --seed 7
```

If you want to put it on your own server, read [deploy/SELF-HOST.md](deploy/SELF-HOST.md) first. It needs two special headers.

## What went wrong on the way

**You won by pushing gently.** The robots have a blade at the front, and mine was a simple box at first. When two of them met, the physics lifted one robot up, and the harder it pushed, the higher it climbed. So the best strategy in sumo was good manners. I only noticed when I let all my test programs play against each other and the slow ones won. Now the edge of the blade is round.

**Then luck decided.** Real blades don't all sit at the same height, so I gave each robot a slightly different one. After that, 73% of the matches were decided by the random number they started with. I had built a dice roll with a physics engine. Now the blades are also a bit crooked, like real ones, so it matters where and at what angle they meet. There's still a lot of luck in it. Play at least 20 matches before you believe that one program is better.

**The memory filled up.** A robot program is a loop that never ends. The MicroPython I used first only cleans up its memory once your code is done, so here it never did. The robots just kept eating memory. That's why there's a separate build in [`vendor/micropython`](vendor/micropython/BUILD.md). It cleans up while the program runs, and it gives you about as much memory as the robot has.

## What's different on the real robot

I compared it with real robots, and even they don't agree with each other. With the same line and the same light, each one gives you other sensor values. Batteries get weak and tracks wear down. Grip and blade height are only estimates in here.

So use the simulator to find out if your idea works. Then calibrate on the robot you're going to use and test it there.

![A robot following the line](docs/media/line.webp)

## If you want to change something

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) explains how it's built and where to find things. New arenas, rules and your own logo can be added from outside with `registerArena`, `registerRuleHandler` and `setBrand`, so you don't have to touch the rest.

## License

[MIT](LICENSE). It's built on MuJoCo, MicroPython and Pololu's [zumo-2040-robot](https://github.com/pololu/zumo-2040-robot) library. The full list is in [NOTICE](NOTICE).
