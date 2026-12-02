# On · Vehicle Voice Lab

**A voice-driven vehicle simulator for trying Amazon Nova 2.5 Sonic.** Change the driver and passenger temperatures, climate controls, and media by speaking, then see the results on the vehicle panel.

[**Open the English demo**](https://d3nymxwog7uj8p.cloudfront.net/?lang=en) · [한국어 데모](https://d3nymxwog7uj8p.cloudfront.net/?lang=ko) · [한국어 README](README.md)

![Vehicle Voice Lab with Sonic selected in the English interface](docs/screenshots/sonic-en.png)

> This is a **vehicle simulator**. It does not connect to a real vehicle, sensors, or a CAN bus. Korean Sonic speech is experimental in this demo and is not an [officially supported language](https://docs.aws.amazon.com/ai/responsible-ai/nova-2-5-sonic/overview.html).

## Try it in a minute

1. Open the [demo](https://d3nymxwog7uj8p.cloudfront.net/?lang=en) and check that **Nova 2.5 Sonic** is selected.
2. To try it without a microphone, click **English audio sample** and check whether the driver temperature changes to 24°C.
3. To speak your own request, click **Start microphone** and allow microphone access. Try the examples below one at a time.

| Try saying | What to check |
| --- | --- |
| “Set the driver temperature to 24 degrees.” | Driver temperature changes. |
| “Turn off the air conditioning and turn on the defroster.” | Both climate settings change. |
| “Set the passenger temperature to 29 degrees... no, make it 24.” | The final temperature request is understood. |
| “Play jazz radio.” | A real radio stream starts. |
| “What's the weather in Suwon?” | Weather results appear on the panel. |

Use **Reset cabin** to start again from the same state. The radio plays a real stream; vehicle media state and navigation destinations are simulated.

## Compare speech input modes

Choose an option under **Sonic input mode**. In all three paths, Sonic handles the reply and vehicle tool calls.

| Mode | How the speech is understood | Separate GPU server |
| --- | --- | --- |
| **Sonic only** | Sonic receives audio directly and replies. | Not required |
| **Transcribe + Sonic** | Amazon Transcribe provides a transcript to Sonic. | Not required |
| **Whisper + Sonic** | Self-hosted Whisper provides a transcript to Sonic. | Required by this demo |

Transcribe and Whisper can improve recognition for some Korean speech, but they do not improve every request. The external ASR modes send a finalized transcript to Sonic after the utterance, so their turn-taking differs from native Sonic.

Under **Model and voice settings → Sonic runtime**, compare a direct Sonic connection with **AgentCore Runtime + Strands**. Both use the same vehicle executor and validation rules.

## Test results at a glance

The same **31 synthetic Korean vehicle requests** were replayed once per input mode through direct Sonic. Strict scoring checked actions, vehicle state, required replies, and audio.

| Input | Vehicle command success | Median / p95 first server audio |
| --- | ---: | ---: |
| Sonic only | 23/31 | 1.311 / 2.698 s |
| Whisper + Sonic | 26/31 | 0.715 / 0.927 s |
| Transcribe + Sonic | 26/31 | 0.663 / 0.824 s |

These are **vehicle-command success rates**, not general speech-recognition accuracy. Strict scoring can mark a correct state as a failure because of an extra tool argument or a validation error on a safe refusal. Normalizing only the unused seat-heater `zone: both` argument yields 25/31, 27/31, and 26/31; all other scoring rules stay unchanged.

This is a small, single-run synthetic test, not a guarantee of driving-condition performance. Timings exclude browser playback, microphone endpointing, and connection startup. Whisper and streaming modes also use different timing starting points, so these values **do not establish a live-conversation speed ranking**.

[12-case AgentCore comparison, failures and details](README.en.details.md) · [Raw test results](research/sonic-agentcore-comparison) · [Replay script](scripts/sonic-three-mode-vehicle-benchmark.mjs)

## How it works

```mermaid
flowchart LR
    U[Browser audio and UI] <--> B[Node application backend]
    B -->|Optional transcription| ASR[Transcribe or Whisper]
    ASR -->|Final transcript| B
    B <-->|Default: direct| S[Bedrock · Nova 2.5 Sonic]
    B <-->|Optional: authenticated WebSocket| R[AgentCore Runtime · Strands Bidi]
    R <-->|Bidirectional audio and text| S
    B <-->|Validate and execute vehicle commands| V[Simulated cabin state]
    B <-->|External tools · MCP when configured| G[AgentCore Gateway]
    G --> X[Weather, web search and other providers]
```

- **Direct Sonic is the default.** When the user chooses `AgentCore Runtime + Strands`, the backend connects to Runtime, where a Strands Bidi agent communicates with Sonic. Sonic produces the reply audio in both paths.
- When Sonic calls a vehicle tool, the **Node backend** validates the arguments and changes the simulated cabin state. On the Runtime path, the tool call and its result travel between Runtime and the backend.
- External information requests use **MCP through AgentCore Gateway when configured**. Radio, timers, notes and calculations also have backend-local paths. Without a Gateway, some information tools use local provider integrations.
- Transcribe and Whisper are **optional input paths**. The backend forwards their final transcripts to the selected Sonic runtime. Standard Polly is a separate voice preview, not Sonic's response voice or a cloned voice.

[Implementation and configuration](README.en.details.md#sonic-first-strands-bidi-and-agentcore-runtime) · [Information tools](docs/ASSISTANT_TOOLS.md)

## Run locally

You need Node.js 22.9 or newer and AWS credentials with access to Sonic. The default Sonic path does not require a self-hosted GPU.

```bash
npm ci
cp .env.example .env
# Check AWS_PROFILE and the other AWS settings in .env.
npm start
```

Open [http://localhost:8787](http://localhost:8787). Transcribe needs additional AWS permissions; the Whisper option requires a configured self-hosted Whisper server. See the [detailed guide](README.en.details.md#sonic-first-strands-bidi-and-agentcore-runtime) for AgentCore Runtime, Gateway, and IAM configuration.

Open-weight models such as Qwen can be self-hosted on GPUs or adapted for SageMaker endpoints. This repository does not implement a SageMaker deployment, and moving a model alone does not automatically improve its quality or speed. [EC2 and SageMaker comparison](README.en.details.md#what-would-improve-with-sagemaker)

[Architecture and tools](docs/ARCHITECTURE.md) · [Deployment](docs/DEPLOYMENT.md) · [Model catalog](model-catalog.json) · [License](LICENSE)
