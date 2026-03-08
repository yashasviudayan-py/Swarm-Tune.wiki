# Running a Local Simulation

  This spins up 6 Docker containers on a single machine — 5 honest nodes + 1 adversarial node — and runs a full training
  simulation with automatic chaos testing.

  ## Prerequisites

  - Docker + Docker Compose
  - `make`
  - 4 GB free RAM (for 6 Python processes)

  No GPU required. The simulation uses CPU.

  ## Start the Simulation

  ```bash
  git clone https://github.com/yashasviudayan-py/Swarm-Tune
  cd Swarm-Tune
  make sim-up

  This does:
  1. Builds the Docker image
  2. Generates 6 synthetic data shards in data/shards/ if they don't exist
  3. Starts all 6 containers with docker-compose up

  node_0 starts first and acts as the bootstrap peer. The other nodes discover it and begin gradient synchronization
  automatically.

  Watch the Logs

  # All nodes, live
  docker-compose -f docker/docker-compose.yml logs -f

  # One node
  docker-compose -f docker/docker-compose.yml logs -f node_1

  You'll see:
  - peer discovery started — node bound and listening
  - bootstrap peer connected — connected to node_0
  - training round completed — loss value for each round
  - rejected gradient from peer — adversarial gradient rejected (from node_5)
  - peer evicted — if a node is killed mid-run

  Open the Dashboard

  While the simulation is running, open dashboard/index.html in your browser.

  Add these node URLs:
  http://localhost:9100
  http://localhost:9101
  http://localhost:9102
  http://localhost:9103
  http://localhost:9104
  http://localhost:9105

  You'll see the live peer network graph, loss curves, and rejection events.

  Chaos Testing

  Kill a node mid-training:
  docker-compose -f docker/docker-compose.yml stop node_2

  The swarm continues. Remaining nodes evict node_2 after SWARM_HEARTBEAT_EVICTION_SECS (default 60s) and keep training.

  Bring it back:
  docker-compose -f docker/docker-compose.yml start node_2

  The node rejoins on the next heartbeat with no special handling.

  Stop the Simulation

  make sim-down
  # or
  docker-compose -f docker/docker-compose.yml down

  Generate a Benchmark Score

  After training completes (or at any point):
  make benchmark CHECKPOINT=checkpoints/node_0_final.pt

  Outputs deterministic perplexity on the WikiText-103 test split.

  Simulation Node Layout

  ┌───────────┬─────────────────────┬──────────────────────┬────────────────────────────────┐
  │ Container │        Role         │         Port         │          Adversarial           │
  ├───────────┼─────────────────────┼──────────────────────┼────────────────────────────────┤
  │ node_0    │ Bootstrap + trainer │ 9000 (metrics: 9100) │ No                             │
  ├───────────┼─────────────────────┼──────────────────────┼────────────────────────────────┤
  │ node_1    │ Trainer             │ 9001 (metrics: 9101) │ No                             │
  ├───────────┼─────────────────────┼──────────────────────┼────────────────────────────────┤
  │ node_2    │ Trainer             │ 9002 (metrics: 9102) │ No                             │
  ├───────────┼─────────────────────┼──────────────────────┼────────────────────────────────┤
  │ node_3    │ Trainer             │ 9003 (metrics: 9103) │ No                             │
  ├───────────┼─────────────────────┼──────────────────────┼────────────────────────────────┤
  │ node_4    │ Trainer             │ 9004 (metrics: 9104) │ No                             │
  ├───────────┼─────────────────────┼──────────────────────┼────────────────────────────────┤
  │ node_5    │ Adversarial trainer │ 9005 (metrics: 9105) │ Yes — broadcasts NaN gradients │
  └───────────┴─────────────────────┴──────────────────────┴────────────────────────────────┘

  node_5's gradients are always rejected by the other nodes' validation gates. The swarm converges regardless.

  ---