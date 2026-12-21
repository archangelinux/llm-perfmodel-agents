# llm-perfmodel-agents

A roofline performance simulator of LLM inference on GPUs and heterogeneous systems, and agents that use it to explore design options, diagnose bottlenecks and calibrate the simulator against measurements.

## Motivation

Serving a large language model involves many decisions, including weight and KV cache precision, tensor parallelism, batch size, how layers are placed across different chips, and speculative decoding, which are the ones this project models. Each choice shifts the bottleneck between compute, memory bandwidth and communication. A performance model estimates these effects without running the hardware. Using the model still requires an engineer to choose which configurations to simulate, read each result to find the bottleneck, and compare predictions with measurements to correct the model. This project builds a roofline simulator and three agents that each automate one of those tasks, and measures each agent against a baseline that uses no agent.

## How it works

### Simulator

Not built yet.

### Agents

Not built yet.

## Hardware and model assumptions

Not built yet.

## Running

Not built yet.

## Results

Not built yet.

## Limitations

The simulator does not model pipeline or expert parallelism, prefill and decode disaggregation, continuous batching or chunked prefill, KV cache offloading, or kernel-level effects such as fusion and FlashAttention. Other limitations will be added as the simulator is built.