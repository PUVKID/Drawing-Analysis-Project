# Base version · Drawing detection, text and PDF

[Project overview](../../README.md) · [한국어](../../../docs/versions/stage-1.md)

[1 Beginner](#user-content-reading-level-1) · [2 Explorer](#user-content-reading-level-2) · [3 Practitioner](#user-content-reading-level-3) · [4 Advanced](#user-content-reading-level-4) · [5 Expert](#user-content-reading-level-5)

<div id="reading-level-1"></div>

## LEVEL 1 · Beginner

The drawing report PDF contains the submitted image, analysis time, whether the detector found a box, and the automatically generated message. The separate question sends the entered text to the API and displays the answer in its own field. The question and answer are not added to the drawing PDF.

The app accepts one drawing, checks whether its detector produces a box, generates a response from a short text summary, and bundles the response with the submitted image in a PDF.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-1)

<div id="reading-level-2"></div>

## LEVEL 2 · Explorer

The Gradio app runs YOLO with confidence 0.05 and image size 640. The drawing-analysis request to GPT-4o-mini contains the detection-present or detection-absent summary and the analysis time. The submitted image is used locally for detection, display and PDF creation.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-2)

<div id="reading-level-3"></div>

## LEVEL 3 · Practitioner

Check the three outputs separately: the displayed input drawing, the generated message and the PDF. The standalone inference helper uses confidence 0.25. The separate question input sends one question and does not automatically include earlier messages or the analysis.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-3)

<div id="reading-level-4"></div>

## LEVEL 4 · Advanced

The PDF combines the original drawing with the time, summary and generated text. The returned image has no new detection boxes drawn on it. The separate API entry point and training helpers have distinct configuration and evaluation requirements.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-4)

<div id="reading-level-5"></div>

## LEVEL 5 · Expert

A positive detection summary records the presence of at least one box at the configured threshold. The public source describes the prototype’s behavior. It supplies no clinical evaluation, treatment evidence or independent detection benchmark for the complete app.

[Same level in Korean](../../../docs/versions/stage-1.md#user-content-reading-level-5)
