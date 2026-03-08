Docker:
  docker run --env-file .env -p 9002:9002 -p 9102:9102 swarmtune/node

  Direct:
  python -m swarm_tune.node.main

  Step 5 — Share Your Address (bootstrap node only)

  If you are node_index=0, after startup your log will print:

  Swarm-Tune node node_XXXXXXXX is READY
    libp2p address : /ip4/YOUR_IP/tcp/9000/p2p/12D3KooW...
    metrics        : http://YOUR_IP:9100/metrics

  Share the libp2p address with all other participants. They set it as SWARM_BOOTSTRAP_PEERS in their .env.

  Run Manifests

  Run manifests live in the runs/ directory:

  {
    "run_id": "gpt2-wikitrain-001",
    "model_name": "gpt2",
    "dataset_name": "wikitext",
    "dataset_config": "wikitext-103-raw-v1",
    "max_seq_len": 512,
    "num_shards": 4,
    "num_rounds": 100,
    "learning_rate": 0.0001,
    "batch_size": 8,
    "min_peers": 2,
    "aggregation_timeout_secs": 30.0
  }

  num_shards = total participants. Each gets a unique node_index.

  Available Runs

  ┌──────────────────────┬─────────────┬──────────────┬────────────┬────────┐
  │        Run ID        │    Model    │   Dataset    │   Nodes    │ Rounds │
  ├──────────────────────┼─────────────┼──────────────┼────────────┼────────┤
  │ gpt2-wikitrain-001   │ GPT-2 small │ WikiText-103 │ 4          │ 100    │
  ├──────────────────────┼─────────────┼──────────────┼────────────┼────────┤
  │ gpt2-competition-001 │ GPT-2 small │ WikiText-103 │ 4 per team │ 50     │
  └──────────────────────┴─────────────┴──────────────┴────────────┴────────┘

  Hardware Requirements

  ┌─────────────────┬────────────────────────┐
  │     Minimum     │      Recommended       │
  ├─────────────────┼────────────────────────┤
  │ 8 GB RAM        │ 16 GB RAM              │
  ├─────────────────┼────────────────────────┤
  │ 8 GB VRAM (GPU) │ 24 GB VRAM             │
  ├─────────────────┼────────────────────────┤
  │ 10 Mbps upload  │ 50 Mbps upload         │
  ├─────────────────┼────────────────────────┤
  │ Python 3.12+    │ Python 3.12+, CUDA 12+ │
  └─────────────────┴────────────────────────┘

  GPT-2 small (117M parameters) fits comfortably in CPU RAM. No GPU required for the base runs.