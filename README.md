# Your Voice — modelos

Pesos de voz en formato GGUF que descarga la app **[Your Voice](https://github.com/yuniermontero) (LofiBot Studio)** para ejecutarlos con [llama.cpp](https://github.com/ggml-org/llama.cpp).

## Qwen3-TTS 0.6B Base · Q8_0

Release: [`qwen3-tts-0.6b-q8`](../../releases/tag/qwen3-tts-0.6b-q8)

| Archivo | Tamaño | SHA-256 |
|---|---|---|
| `Qwen3-TTS-0.6B-Q8_0.gguf` | 616 MB | `9fe57cef6692d6d35eaf96bb4c9ae4862d66448b1e4f21e50322d3ed0322c67d` |
| `mmproj-Qwen3-TTS-0.6B-Q8_0.gguf` | 560 MB | `755e4b3d96df7e12acbfb99ad5f48ad96d186c4d09f7ed5c4533783c767f2b42` |

**Origen:** [Qwen/Qwen3-TTS-12Hz-0.6B-Base](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-Base), de Alibaba Cloud (equipo Qwen), publicado bajo **Apache 2.0**. Estos archivos son una conversión sin otros cambios: no hay ajuste fino ni pesos añadidos.

**Conversión** con llama.cpp `b13171` (`convert_hf_to_gguf.py`):

```sh
python convert_hf_to_gguf.py Qwen3-TTS-12Hz-0.6B-Base --outtype q8_0 --outfile Qwen3-TTS-0.6B-Q8_0.gguf
python convert_hf_to_gguf.py Qwen3-TTS-12Hz-0.6B-Base --mmproj --outtype q8_0 --outfile mmproj-Qwen3-TTS-0.6B-Q8_0.gguf
```

El `mmproj` incluye el codificador de referencia del *speech tokenizer*. Gracias a él, el modelo puede clonar usando también la transcripción del audio de referencia (`--tts-speaker-text`).

**Uso:**

```sh
llama-tts -m Qwen3-TTS-0.6B-Q8_0.gguf -mm mmproj-Qwen3-TTS-0.6B-Q8_0.gguf \
  -p "Hola a todos" --tts-lang es --tts-speaker-file referencia.wav --output salida.wav
```

## Licencia y uso responsable

Los pesos se redistribuyen bajo la [licencia Apache 2.0](LICENSE) del modelo original, © Alibaba Cloud. No clones la voz de nadie sin su consentimiento explícito.
