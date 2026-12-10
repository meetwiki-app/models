# MeetWiki model files

MeetWiki for Mac downloads these Core ML models the first time they are needed. They are unmodified copies of the public releases below. The app checks every file's SHA-256 before it loads it.

The files are in [Releases](https://github.com/meetwiki-app/models/releases). Asset names are `<pack>--<path with / replaced by -->`.

| Pack | Used for | Source | License |
|---|---|---|---|
| `sortformer` | Live speaker separation (up to 4 speakers) | [FluidInference/diar-streaming-sortformer-coreml](https://huggingface.co/FluidInference/diar-streaming-sortformer-coreml) @ `ae9a27a`, converted from [NVIDIA Streaming Sortformer v2.1](https://huggingface.co/nvidia/diar_streaming_sortformer_4spk-v2.1) | [NVIDIA Open Model License](licenses/NVIDIA-Open-Model-License.txt) |
| `lseend` | Live speaker separation (5–7 speakers) | [FluidInference/ls-eend-coreml](https://huggingface.co/FluidInference/ls-eend-coreml) @ `28ce1b1`, from [LS-EEND](https://github.com/Audio-WestlakeU/FS-EEND) | [MIT](licenses/LS-EEND-LICENSE.txt) |
| `voice` | Remembering voices | [FluidInference/speaker-diarization-coreml](https://huggingface.co/FluidInference/speaker-diarization-coreml) @ `df2625a`: [pyannote segmentation-3.0](https://huggingface.co/pyannote/segmentation-3.0) and [WeSpeaker ResNet34-LM](https://huggingface.co/pyannote/wespeaker-voxceleb-resnet34-LM) | [MIT](licenses/pyannote-segmentation-LICENSE.txt), CC BY 4.0 (WeSpeaker) |

Licensed by NVIDIA Corporation under the NVIDIA Open Model License.

Questions: meetwiki.app@outlook.com
