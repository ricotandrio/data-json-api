# MobileNet Iris Recognition with LoRA, Pruning, and Quantization

This article explains how to build an iris recognition workflow with MobileNet and then optimize it with LoRA, pruning, and quantization for production constraints.

## Why this approach

Mobile and edge environments need fast inference, small model size, and stable accuracy. Combining lightweight architecture and post-training/model-adaptation techniques can help balance those requirements.

## Pipeline overview

1. Prepare and clean iris image data.
2. Train or fine-tune MobileNet for classification/identification.
3. Apply LoRA to adapt key layers with lower parameter overhead.
4. Prune redundant weights/channels to reduce complexity.
5. Quantize the final model for smaller binaries and faster inference.

## Evaluation focus

- Accuracy and F1 before vs after optimization
- Parameter count and model size
- Latency on target hardware

## Notes

The optimization strategy should be tuned to deployment targets and acceptable accuracy trade-offs.
