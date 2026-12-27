# Joshua-Instrumentation

## Overview

C++17 on-device management and observability suite: a hub daemon, `istate`, and nine spoke daemons on embedded Linux, with a Yocto recipe and tests. The source still uses the name Arches in places.

## How it fits

![How Joshua-Instrumentation fits in](docs/diagrams/system.drawio.svg)

meta-joshua builds it into the device image. It defines an `HqPeer` gRPC service for HQ, but Joshua-HQ implements a different one (`AgentLink`), so no HQ link is drawn.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
