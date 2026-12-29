# Shredder Hand Detection

Custom hand-detection experiments for imagery near industrial shredder equipment, using TensorFlow, OpenCV and SSD-Lite.

## Implemented capabilities

- Developed a hand-detection pipeline using TensorFlow, OpenCV and SSD-Lite.
- Included a trained graph and test-image inference workflow.

## Architecture / workflow

```text
Camera image → preprocessing → trained detector → bounding boxes → visual output
```

## Advantages and trade-offs

Research prototype only. Not a certified safety system or a substitute for physical guards, interlocks or validated safety controls.

## Repository structure

`hand_detection.py`, `frozen_graphs/`, `test_images/`, `utils/`, `requirements.txt`, `environment.yml`.

## Installation and usage

Use an isolated environment with compatible TensorFlow and OpenCV versions. Review model paths and run detection on the provided test images.

## Illustrations

![image](https://user-images.githubusercontent.com/48015531/109953541-335de780-7d06-11eb-9f72-d86d3001426b.png)

![image](https://user-images.githubusercontent.com/48015531/109953719-715b0b80-7d06-11eb-8e02-9259dda2cc34.png)
