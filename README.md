# CogACT2-Benchmarks

Evaluation scripts for LIBERO, LIBERO-plus, LIBERO-Pro, RoboDojo, RoboTwin
and RoboTwin-Instr live in [benchmarks/](benchmarks/).

## Benchmark evaluation

To run an evaluation, place your CogACT2 inference package at `cogact/`
alongside `benchmarks/`. Run the setup and evaluation commands from this
repository's root. [Setup, simulator guides and scoring](benchmarks/README.md)

| Benchmark | Hugging Face checkpoint |
| --- | --- |
| LIBERO, LIBERO-plus, LIBERO-Pro | `microsoft/CogACT2-LIBERO` |
| RoboDojo | `microsoft/CogACT2-RoboDojo` |
| RoboTwin | `microsoft/CogACT2-RoboTwin-Clean` or `microsoft/CogACT2-RoboTwin-CleanRandom` |
| RoboTwin-Instr | `microsoft/CogACT2-RoboTwin-CleanRandom` |

## Inference

With the model environment active, start the LIBERO server.

```bash
cogact-infer --checkpoint microsoft/CogACT2-LIBERO --arms right \
  --image-types IMAGE_HISTORY_HEAD IMAGE_HISTORY_RIGHT IMAGE_HEAD IMAGE_RIGHT \
  --cfg-scale 1.5 --cfg-baseline visual_only
```

From a second terminal at the repository root, send the recorded observation.

```bash
gzip -dc benchmarks/libero/sample_observation.json.gz | \
  curl -fsS http://127.0.0.1:5600/infer -H 'Content-Type: application/json' --data-binary @-
```

## License

[MIT license](LICENCE.txt) · [Third-party notices](THIRD_PARTY_NOTICES.md)
