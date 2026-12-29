# Mandarin text-to-speech voices

Realistic computer voices for learning Mandarin. List made December 29, 2026.

## Listen

Download [Listen.html](Listen.html) (open it here, then use the download button) and open it in a browser. It has 32 clips to compare, with pinyin, English and a slow-down control. GitHub shows only the code, so it has to be downloaded to play.

The MiniMax and ElevenLabs clips are samples those companies published, and belong to them.

## Models

| Model | Good for | Cost | Try it |
|---|---|---|---|
| **Microsoft Azure: Xiaoxiao (woman), Yunxi (man)** | Studying. Some versions let you type the exact pinyin and tone to fix a wrong reading. | Free to hear with Read Aloud in the Edge browser | [Voice gallery](https://speech.microsoft.com/portal/voicegallery), [pinyin control](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-synthesis-markup-pronunciation) |
| **MiniMax Speech** | Natural sound and accent | Paid for regular use | [Website](https://www.minimax.io/audio), [sample clips](https://huggingface.co/spaces/MiniMaxAI/MiniMax-Speech-Tech-Report) |
| **ElevenLabs** | Expressive voices and listening practice | Free plan with 10,000 credits a month; paid plans from about $6 a month | [Chinese voices](https://elevenlabs.io/text-to-speech/chinese) |
| **Qwen3-TTS** | Free use on your own computer. Also does English, Japanese, Korean, Spanish, French, German, Italian, Portuguese and Russian. | Free, open source (Apache 2.0) | [Project](https://github.com/QwenLM/Qwen3-TTS), [version for Apple chip Macs](https://huggingface.co/mlx-community/Qwen3-TTS-12Hz-1.7B-CustomVoice-4bit), [Mac runner](https://github.com/Blaizzy/mlx-audio) |
| **CosyVoice** (not tried yet) | Another free one to run yourself | Free, open source (Apache 2.0) | [Project](https://github.com/FunAudioLLM/CosyVoice) |

**Where to start:** Xiaoxiao for studying, then compare MiniMax and ElevenLabs by ear.

## Good to know

- No fair test by native speakers was found that ranks all of these on tones.
- A smooth voice can still say the wrong tone. Watch characters with two readings, like 行 (xíng / háng) and 长 (cháng / zhǎng).
- A quick test is 银行行长长大了。 (Yínháng hángzhǎng zhǎngdà le. "The bank president grew up.") In one try, a speech recognizer understood Microsoft's voices but not the start of Qwen3's.
- For single words and tone drills, use recordings of real people: [Forvo](https://forvo.com/languages/zh/) or [Pleco](https://www.pleco.com).
