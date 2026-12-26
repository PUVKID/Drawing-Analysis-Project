<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Drawing-Analysis-Project&view=level&level=2)

**Reading levels** · [1 Beginner](level1.md) · **2 Explorer** · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Drawing Analysis · Level 2 — Explorer

## Distinguish the two request paths

The drawing report PDF contains the submitted image, analysis time, whether the detector found a box, and the automatically generated message. The separate question sends the entered text to the API and displays the answer in its own field. The question and answer are not added to the drawing PDF.

| Path | Information used |
| --- | --- |
| Drawing analysis | Local YOLO processing uses the submitted image. The language-model request uses a detection-present or detection-absent summary and the analysis time. |
| Text question | The separate request uses the question. It does not automatically carry the previous drawing analysis or conversation into the request. |
| PDF export | The drawing, time, detection summary and generated response are combined into a record. |

The displayed drawing is the original input. The base workflow does not draw new detection boxes on that image.

The workflow links object detection, a GPT conversation and document generation.

<div align="center">

[Full project guide](../../README.md) · [Korean level 2](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)

</div>

## Source materials at this level

- [Base version · Drawing detection, text and PDF](../revisions/stage-1.md#user-content-reading-level-2)
