# KiloSort

- **Status**: Actively developed; widely used GPU sorter.
- **Last checked**: 2025-11-18
- **Evidence**: [GitHub](https://github.com/MouseLand/Kilosort)

## Overview
High-throughput spike sorter implemented in MATLAB with GPU acceleration.

## Typical use-cases
- Sort high-channel-count extracellular ephys data with GPU speedups
- Use with probe formats (e.g., Neuropixels) and post-process with Phy

## Data types / Formats
- Binary ephys recordings; probe geometry files; outputs for Phy

## Platforms / Interfaces
- OS: Windows, macOS, Linux (MATLAB required)
- Interfaces: MATLAB scripts; GPU (CUDA) acceleration recommended

## Links
- Source: https://github.com/MouseLand/Kilosort

## Related / Alternatives
- [[SpikeInterface]] (wrapper), MountainSort, IronClust, SpyKING CIRCUS

## Tags
- spikesorting, matlab, gpu
