# Security

If you find a security problem, please don't open a public issue. Use **Report a vulnerability** under Security on this repository instead.

## Programs from other people

Every robot program runs in its own worker. It can't see the page, and MicroPython's way into JavaScript is switched off before the program starts. The page also only allows connections to its own address, so a program can't send anything away.

If you host the simulator for others and they run each other's programs, keep the headers from [deploy/SELF-HOST.md](deploy/SELF-HOST.md) and the `Content-Security-Policy` in `index.html`. Don't put it on an address where people are logged in to something else.

The way into JavaScript is switched off, but still part of the MicroPython build. Building it without (`MICROPY_PY_JSFFI=0`) would be better. If you want to do that, I'm happy about a pull request.
