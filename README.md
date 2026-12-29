# Shredder Hand Detection

Custom hand-detection experiments for imagery near industrial shredder equipment, using TensorFlow, OpenCV and SSD-Lite.

**Status:** Computer vision research prototype.

## Problem and approach

Demonstrates object detection in a specific industrial setting rather than general image classification.

## Architecture / workflow

```text
Camera image → preprocessing → trained detector → bounding boxes → visual output
```

## Advantages and trade-offs

Demonstrates object detection in a specific industrial setting rather than general image classification.

Research prototype only. Not a certified safety system; never rely on it as a substitute for physical guards, interlocks or validated safety controls. Detection performance has not been independently reproduced.

## Repository structure

`hand_detection.py`, `frozen_graphs/`, `test_images/`, `utils/`, `requirements.txt`, `environment.yml`.

## Installation and usage

Use an isolated environment with compatible TensorFlow and OpenCV versions. Review model paths and run detection on the provided test images.

## Testing and benchmarks

Research prototype only. Not a certified safety system; never rely on it as a substitute for physical guards, interlocks or validated safety controls. Detection performance has not been independently reproduced.

## Reference illustrations

![image](https://user-images.githubusercontent.com/48015531/109953541-335de780-7d06-11eb-9f72-d86d3001426b.png)

![image](https://user-images.githubusercontent.com/48015531/109953719-715b0b80-7d06-11eb-8e02-9259dda2cc34.png)

## License

No explicit license file was identified in the repository root.
