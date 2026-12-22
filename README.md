# Clara · 한국어 AI 버튜버 클라라

**[개발에 조언해 주세요 · Help improve Clara](https://github.com/iyi040506-cpu/clara-ai-vtuber/issues/1)**

뉴로사마의 실시간 진행에서 영감을 받아, 한국어로 대화하고 게임을 하며 혼자서도 방송을 이어 가는 AI 버튜버를 만들고 있습니다. 클라라가 채팅을 읽고 자기 생각을 말한 뒤 자연스럽게 다음 이야기로 넘어가는 것이 목표입니다.

Clara is an original Korean-speaking AI VTuber inspired by Neuro-sama. This repository is a public space for engineering feedback. The runtime and private assets stay on the two PCs.

## How it works

| Machine | Hardware | Current role |
| --- | --- | --- |
| Desktop | Ryzen 5 7600 · RTX 4060 8 GB · 32 GB RAM | Fine-tuned Gemma, CHZZK chat, selected OBS window, VRM, captions and playback |
| Laptop | Ryzen 7 250 · RTX 5060 Laptop 8 GB · 16 GB RAM | Korean Qwen3-TTS voice synthesis and streaming PCM |
 
The desktop sends a line of dialogue over an authenticated LAN connection. The laptop returns audio in chunks. The desktop plays one voice at a time and drives the avatar and subtitles.

## Where help would be useful

- **한국어 말맛 · Prosody** — How do you preserve a Korean phrase across a streaming voice pipeline? [Voice engine discussion](https://github.com/andimarafioti/faster-qwen3-tts/issues/96#issuecomment-7933036257)
- **대화 흐름 · Dialogue** — How do you resume a topic after an interruption without repeating the last line?
- **게임과 화면 · Grounding** — Which game events deserve a reaction, and how do you check that an action succeeded?
- **응답 속도 · Latency** — Which free, local changes would get us closer to two seconds from chat input to first audio?

[첫 공개 방송 결과와 실험 조건을 보고 댓글 남기기 →](https://github.com/iyi040506-cpu/clara-ai-vtuber/issues/1)

A short comment in Korean or English is welcome. A useful reply can be as simple as what you changed, how you tested it, and what improved. Please use synthetic examples and keep credentials, private conversations and voice recordings out of public comments.
