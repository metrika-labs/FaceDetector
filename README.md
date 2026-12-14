


<div align="center">
  <img src="media/banner.webp" width="100%" alt="Face Detector">
  <br>
  <a href="https://huggingface.co/collections/metrika-labs/face-detector"><img src="https://img.shields.io/badge/🤗_Hugging_Face-FaceDetector-FFD21E" alt="Hugging Face"></a>
  <a href="https://github.com/metrika-labs/FaceDetector"><img src="https://img.shields.io/badge/GitHub-FaceDetector-181717?logo=github" alt="GitHub"></a>
</div>

# Open-Source face detection models

<p><img src="media/FaceDetector_demo.webp" width="100%" alt="FaceDetector demo"></p>

<p><img src="media/bechmark.png" width="100%" alt="benchmark"></p>

<table width="100%">
  <thead>
    <tr>
      <th align="left">Model</th>
      <th align="center">Architecture</th>
      <th align="left">Target Use Case</th>
      <th align="center">mAP50&#8209;95</th>
      <th align="center">AP50</th>
      <th align="center">Latency</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>FaceDetector&nbsp;Large</strong>&nbsp;<sup><code>closed</code></sup></td>
      <td align="center"><code>SCRFD-10G</code></td>
      <td>Maximum precision, rare &amp; hard cases (extreme angles, occlusions, distant/tiny faces)</td>
      <td align="center">78.2%</td>
      <td align="center">92.7%</td>
      <td align="center">2.50&nbsp;ms</td>
    </tr>
    <tr>
      <td><strong><a href="https://huggingface.co/metrika-labs/FaceDetector-medium">FaceDetector&nbsp;Medium</a></strong></td>
      <td align="center"><code>SCRFD-1G</code></td>
      <td>High-precision box localization, recognition cropping &amp; everyday complex scenes</td>
      <td align="center">72.6%</td>
      <td align="center">91.5%</td>
      <td align="center">1.03&nbsp;ms</td>
    </tr>
    <tr>
      <td><strong><a href="https://huggingface.co/metrika-labs/FaceDetector-small">FaceDetector&nbsp;Small</a></strong></td>
      <td align="center"><code>YuNet-N</code></td>
      <td>Real-time video streams, mobile apps &amp; multi-stream tracking</td>
      <td align="center">62.2%</td>
      <td align="center">90.1%</td>
      <td align="center">0.57&nbsp;ms</td>
    </tr>
    <tr>
      <td><strong><a href="https://huggingface.co/metrika-labs/FaceDetector-tiny">FaceDetector&nbsp;Tiny</a></strong></td>
      <td align="center"><code>YuNet-S</code></td>
      <td>CPU-only inference, low-power edge devices &amp; close-range tasks</td>
      <td align="center">56.4%</td>
      <td align="center">87.6%</td>
      <td align="center">0.46&nbsp;ms</td>
    </tr>
  </tbody>
</table>

## Details

The face detection model family includes three models based on the SCRFD and YuNet architectures, trained by Metrika Labs on 160K images from the Google Open Images dataset with our own carefully prepared annotations. The models combine high speed and accuracy, making them suitable for real-time applications, including mobile and edge devices. Available in ONNX (OpenCV), TFLite, and libfacedetection (C++) formats.

Models are released under the Apache 2.0 license.

contact@metrika.cc