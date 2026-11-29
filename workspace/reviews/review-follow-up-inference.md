> Skills invoked: document-review, verification-before-completion, writing
> Agent: agent-reviewer
> Guidelines read: AGENTS.md, research-standards.md, skills-manifest.md, STATUS.md, research-plan.md

# On-device inference evidence review

**Overall verdict** `REVISE`

## [R22] Gemini Nano on Pixel 9 Pro (PARTIAL)

Google's May 2025 Android Developers post gives 510 input tokens/s, 0.8 s for image encoding, and 11 output tokens/s in the image-to-text row of the Pixel 9 Pro table under "Evaluating quality of GenAI APIs." Google's August follow-up identifies the Pixel 9 Pro row as Gemini Nano v2. The table leaves prompt size, run-to-run variation, and app-level response time unspecified. The May article was fetched using its `?debug=true` URL after the bare URL returned a verification challenge. [May benchmark table](https://android-developers.googleblog.com/2025/05/on-device-gen-ai-apis-ml-kit-gemini-nano.html?debug=true), [August follow-up benchmark](https://android-developers.googleblog.com/2025/08/the-latest-gemini-nano-with-on-device-ml-kit-genai-apis.html?debug=true).

For a 40-token output, `0.8 s + 40 tokens ÷ (11 tokens/s) = 4.436… s`, or about 4.4 s for encoding plus decoding. At the tabulated rate, prefill for `L` input tokens would add `L tokens ÷ (510 tokens/s)` under the same simple additive model. Capture, application overhead, and time to first output token require separate measurements. Make the two summary mentions consistent by describing 4.4 s as a derived Pixel 9 Pro example for a fixed output length and dropping the generic 4 s baseline. [R22]

## [R23][R80] Nanomind prototype battery runtime (PARTIAL, SOURCE CONFLICT)

Section 4.4 and Figure 9 (p. 10) of the ICLR 2026 paper estimate **up to 18.8 h** using a 2,000 mAh commercial battery and average power of 0.375 W in event-triggered, low-power operation. The custom RK3566 headband spends time on standby and runs inference on demand. The abstract names LLaVA-OneVision-Qwen2-0.5B with a camera. The authors describe a week of traces from five users for the power-mode trade-off in Figure 8 and label Figure 9's operating hours as estimated. The runtime and average draw imply `0.375 W × 18.8 h = 7.05 Wh` of usable energy. Recomputing runtime from the charge rating alone requires the pack's usable energy or voltage and conversion losses. Use the named model and "estimated up to 18.8 h in on-demand mode." The study supports local, offline inference for this prototype. A general model-size cutoff or endurance under continuous camera inference would require further evidence. [ICLR paper, §4.4 and Figure 9](https://proceedings.iclr.cc/paper_files/paper/2026/file/b20260e3e1bd7ea108831925d65ce0a6-Paper-Conference.pdf#page=10), [arXiv v6, §4.4 and Appendix A.4](https://arxiv.org/html/2510.05109v6#S4.SS4).

The ICLR proceedings HTML abstract says **nearly 20.8 h**. Its linked conference PDF gives 18.8 h in both its abstract and power analysis, and the cited arXiv v6 agrees with the PDF. Prefer the PDF result with its method and record the conflicting HTML figure. The reason for the discrepancy is unresolved. [ICLR HTML abstract](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b20260e3e1bd7ea108831925d65ce0a6-Abstract-Conference.html), [linked conference PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b20260e3e1bd7ea108831925d65ce0a6-Paper-Conference.pdf), [arXiv v6](https://arxiv.org/html/2510.05109v6).

## [R42] MobileNetV3 Large INT8 accuracy (VERIFIED)

TensorFlow Model Garden's Table 1 reports ImageNet validation top-1 accuracy for 224 × 224 inputs of 75.1% in FP32, 34.5% with full-integer post-training quantisation (PTQ), and 74.4% with INT8 quantisation-aware training (QAT). The QAT model gains 39.9 percentage points over PTQ and trails FP32 by 0.7 percentage points. Latencies for the same three TFLite variants are 13.32, 6.43, and 6.85 ms/image on a Samsung Galaxy S21 using one CPU thread. The table footnote attributes the PTQ result to this implementation's handling of hard-swish. Specify MobileNetV3 Large and ImageNet top-1, and limit the recommendation to testing target-model PTQ and using QAT where accuracy warrants it. [TensorFlow Model Garden, Table 1 and footnote](https://blog.tensorflow.org/2022/06/Adding-Quantization-aware-Training-and-Pruning-to-the-TensorFlow-Model-Garden.html?hl=en_GB).

## [R46] EfficientNet-B0 quantisation (PARTIAL)

The preprint's Table 3 reports 72.86% FP32 and 72.81% full-integer INT8 top-1 for a mature EfficientNet-B0 checkpoint at 224 × 224 on the full 50,000-image ImageNet-1k validation set. The displayed endpoints differ by `72.86 − 72.81 = 0.05` percentage points. Figure 5 gives a 0.058 percentage-point loss, which the abstract rounds to 0.06 percentage points. This is compatible with Table 3's rounded endpoints (`72.864 − 0.058 = 72.806`, which rounds to 72.81%). Use the endpoints or the author's approximately 0.06 percentage-point loss. Table 3's LiteRT CPU timings are a separate deployment measurement (9.81 ms FP32 and 6.65 ms INT8 at the median). The paper leaves the CPU model unspecified. [Cited arXiv v1, §§2 and 5, Table 3 and Figure 5](https://arxiv.org/html/2611.23445v1), [arXiv v2, same locators](https://arxiv.org/html/2611.23445v2).

Figure 2 and Table 1 give 23.03% top-1 for uniform 4-bit weight fake quantisation in a TensorFlow FP32 graph on the same validation set. The exported mixed 4-bit LiteRT CPU artifact in Table 3 uses a different scheme (INT4 pointwise and dense layers, FP32 depthwise layers) and scores 63.27%. Keep 23.03% tied to the uniform weight simulation on this checkpoint. Deployment advice should depend on the target backend's kernel support and measured model accuracy. [R46] [Cited arXiv v1, §§2.1, 3, 5, and 6, Figure 2 and Tables 1 and 3](https://arxiv.org/html/2611.23445v1).

## [R70] MobileSAM decoder timing (VERIFIED)

Qualcomm reports 4.149 ms for the float ONNX decoder on the Snapdragon 8 Gen 3 Mobile NPU, which rounds to 4.15 ms. At the card's stated 720 × 1280 input resolution for the `vit_t` checkpoint, the separately profiled float ONNX encoder on the same chipset and compute unit takes 172.741 ms. The card describes the decoder as operating on embeddings from the encoder. Keep the decoder timing as a hardware- and runtime-specific example for prompt updates on a precomputed embedding. A new frame requires image encoding and a measured application path to establish its segmentation budget. [Qualcomm model card, Snapdragon 8 Gen 3 Mobile ONNX rows](https://huggingface.co/qualcomm/MobileSam#performance-summary).
