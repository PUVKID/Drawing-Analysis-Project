<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Drawing-Analysis-Project&view=level&level=4)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · **4 Advanced** · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Drawing Analysis · Level 4 — Advanced

## Trace inference, requests and export

The drawing report PDF contains the submitted image, analysis time, whether the detector found a box, and the automatically generated message. The separate question sends the entered text to the API and displays the answer in its own field. The question and answer are not added to the drawing PDF.

The base revision documents an image size of 640 and a confidence threshold of 0.05 in the Gradio path. The standalone helper uses a confidence threshold of 0.25. Keep those configurations distinct when comparing box detections.

Check local image handling, the outbound summary or question, and the report layout separately. The API entry point and data-preparation or training scripts have their own configurations and need separate verification.

Trace which fields move from the detector into the prompt and which fields are written into the PDF.

<div align="center">

[Full project guide](../../README.md) · [Korean level 4](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)

</div>

## Source materials at this level

- [Base version · Drawing detection, text and PDF](../revisions/stage-1.md#user-content-reading-level-4)
