<!-- portfolio-doc-nav:start -->

[Project overview](../../README.md) · [한국어](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md) · [View portfolio ↗](https://puvkid.github.io/PUVKID/?lang=en#project=Drawing-Analysis-Project&view=level&level=5)

**Reading levels** · [1 Beginner](level1.md) · [2 Explorer](level2.md) · [3 Practitioner](level3.md) · [4 Advanced](level4.md) · **5 Expert**

<!-- portfolio-doc-nav:end -->

# Drawing Analysis · Level 5 — Expert

## Keep detection and interpretation separate

The drawing report PDF contains the submitted image, analysis time, whether the detector found a box, and the automatically generated message. The separate question sends the entered text to the API and displays the answer in its own field. The question and answer are not added to the drawing PDF.

A positive summary records that at least one box was returned at the configured threshold. It does not validate the interpretation that a language model produces from the summary. Preserve the user's question, the detector observation and the generated text as separate types of evidence.

The public source documents a prototype. It does not include a clinical evaluation, treatment outcome or independent detection benchmark for the complete app. PDF generation establishes that a document was produced, not that its interpretation is reliable.

Test missing detections, long answers, font coverage and page breaks.

Distinguish user statements from model output in the exported record.

[Full project guide](../../README.md) · [Korean level 5](../../../docs/%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)

## Source materials at this level

- [Base version · Drawing detection, text and PDF](../revisions/stage-1.md#user-content-reading-level-5)
