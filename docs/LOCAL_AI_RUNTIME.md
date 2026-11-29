# Local AI runtime

Touch Grass uses the Kotlin Android API from LiteRT-LM (`com.google.ai.edge.litertlm:litertlm-android:0.18.0`) for optional, on-device text generation. LiteRT-LM is an Apache-2.0 open-source project; the existing Olauncher-derived app remains GPL-3.0. The runtime is initialized and used on a single background executor with the CPU backend. No model weights are bundled in the APK.

A user supplies a compatible `.litertlm` model through Android's document picker. Touch Grass copies the selected file into its private application storage and passes that absolute path to LiteRT-LM. The model can be replaced from Settings → AI. If no model is selected, all launcher and Brick Mode functions remain available and AI suggestions are disabled. Model inference and optional interest text stay on device; the AI feature makes no network requests.

A small compatible starter model is `Qwen3-0.6B.litertlm` from [LiteRT Community's Qwen3-0.6B model card](https://huggingface.co/litert-community/Qwen3-0.6B). The model card identifies the model license as Apache-2.0 and lists the CPU-compatible artifact at about 586 MB. Download that file separately and import it in the app. The app does not fetch model files. Avoid device-specific NPU or web artifacts unless their compatibility is verified.

LiteRT-LM 0.18.0's Android API carries Kotlin 2.4 metadata; the project therefore uses Kotlin 2.4.0. Pinning 0.18.0 also keeps its Java 21 class files compatible with the D8 toolchain in this project's AGP 8.9.1 build. Keep engine initialization, conversation calls, and resource closure off the main thread. Close each per-request conversation before closing its activity-owned engine session. If initialization fails, close the partially created engine and do not create a conversation.

## Upstream references

- [LiteRT-LM Android guide](https://developers.google.com/edge/litert-lm/android)
- [LiteRT-LM repository and Apache-2.0 license](https://github.com/google-ai-edge/LiteRT-LM)
- [LiteRT-LM Android Maven artifact](https://maven.google.com/web/index.html.google.ai.edge.litertlm:litertlm-android)
- [Kotlin 2.4.0 release notes](https://kotlinlang.org/docs/whatsnew24.html)
- [Qwen3-0.6B LiteRT model card](https://huggingface.co/litert-community/Qwen3-0.6B)
