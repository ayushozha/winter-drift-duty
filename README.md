# Drift Duty

Clear three snowed-in cabins with a little plow, a ticking clock and a street map that changes each shift.

[Open Drift Duty](https://winterlabs.srv1165436.hstgr.cloud/drift-duty/) · [Watch the 49-second film](https://winterlabs.srv1165436.hstgr.cloud/drift-duty/watch.html) · [Read the project notes](projects/drift-duty/README.md)

[![Drift Duty film poster](projects/drift-duty/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/drift-duty/watch.html)

Built for [AI Game Jam · Snowed in](https://vibecode.games/jam/). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/drift-duty/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/drift-duty/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py drift-duty
```

To test the hosted app and film playback, run `python test/flows.py drift-duty --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/drift-duty/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/projects/drift-duty/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/dc8cd0cb1a2cd9a7dda6793947e6dfe804b2ee85/motion/drift-duty) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/drift-duty.mp4) or read the [captions](projects/drift-duty/captions.vtt). The film’s SHA-256 digest is `40a56b2acd2bb8c964ae5e826778b0f5ba26e05266aa39b9faa80584e762ead4`.
