<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Drawing-Analysis-Project&view=level&level=1)

**Reading levels** · **1 Beginner** · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · [5 Expert](level5.md)

<!-- portfolio-doc-nav:end -->

# Drawing Analysis · Level 1 — Beginner

## Follow one drawing through the app

The drawing report PDF contains the submitted image, analysis time, whether the detector found a box, and the automatically generated message. The separate question sends the entered text to the API and displays the answer in its own field. The question and answer are not added to the drawing PDF.

The Gradio prototype displays an uploaded drawing, checks whether its detector finds a box, and uses a short text summary to generate a response. The PDF includes the drawing, the observation summary and the generated response.

| Output | What it means |
| --- | --- |
| Input image | The drawing supplied for analysis. |
| Detection summary | Whether the detector produced a box at its threshold. |
| Generated response and PDF | Application outputs for reading or recordkeeping. They cannot establish a diagnosis or treatment effect. |

A drawing becomes a starting point for a conversation and a PDF record.

<div align="center">

[Full project guide](../../README.md) · [Korean level 1](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)

</div>

## Source materials at this level

- [Base version · Drawing detection, text and PDF](../revisions/stage-1.md#user-content-reading-level-1)
