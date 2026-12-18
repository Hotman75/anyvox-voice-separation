# Anyvox voice separation files

The two files [Anyvox](https://github.com/Hotman75/anyvox) downloads when you turn on voice
separation in Settings > Audio. They are published in the
[releases](https://github.com/Hotman75/anyvox-voice-separation/releases), not in this repository's
tree. They run on your computer's processor; no graphics card is needed.

| File | What it is | Licence |
|---|---|---|
| `two-voices.onnx` | Model that separates two voices speaking at once | [CC BY-SA 4.0](LICENSE-two-voices.txt) |
| `onnxruntime.dll` | Microsoft ONNX Runtime 1.31.1, Windows x64, unmodified | [MIT](LICENSE-onnxruntime.txt), [third-party notices](ThirdPartyNotices-onnxruntime.txt) |

SHA-256:

```
714d7b24754878bca8946f4d7621df8d0cc06c1a3b8df16f52f0ed65acdd5ed6  two-voices.onnx
cb2fa518b18356617f6f9f460c012501da2819ec7e5c1d80bd8f5de20492db0c  onnxruntime.dll
```

## The model

- **Original:** [ConvTasNet_Libri2Mix_sepclean_16k](https://huggingface.co/JorisCos/ConvTasNet_Libri2Mix_sepclean_16k)
  by Joris Cosentino, trained with [Asteroid](https://github.com/asteroid-team/asteroid),
  revision `e1ef95ab7a037950f3a606b9a56760cf94701d3d`.
- **Changes:** converted from PyTorch to ONNX (opset 17) with a fixed input of 1.5 s of mono sound
  at 16 kHz. It was not trained further.
- **Licence:** the original's page gives CC BY-SA 4.0 in its metadata and CC BY-SA 3.0 in its
  licence notice. This converted version is shared under CC BY-SA 4.0.
- **Training data:** the original is a derivative of the
  [LibriSpeech ASR corpus](http://www.openslr.org/12) by Vassil Panayotov, used under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The original authors do not endorse Anyvox or this conversion.
