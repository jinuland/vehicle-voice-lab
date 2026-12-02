# 온 · 차량 음성 랩

**말로 가상 차량을 조작하고, Amazon Nova 2.5 Sonic의 음성 대화를 시험하는 데모입니다.** 운전석과 조수석 온도, 에어컨, 김서림 제거, 미디어 등을 말로 바꾸고 화면에서 결과를 확인할 수 있습니다.

[**한국어 데모 열기**](https://d3nymxwog7uj8p.cloudfront.net/?lang=ko) · [English demo](https://d3nymxwog7uj8p.cloudfront.net/?lang=en) · [English README](README.en.md)

![Sonic을 선택한 한국어 차량 음성 데모 화면](docs/screenshots/sonic-ko.png)

> 이 프로젝트는 **차량 시뮬레이터**입니다. 실제 차량, 센서, CAN 버스에는 연결하지 않습니다. 한국어 Sonic 음성은 이 데모에서 실험적으로 사용하며, [AWS 공식 지원 언어](https://docs.aws.amazon.com/ko_kr/ai/responsible-ai/nova-2-5-sonic/overview.html)가 아닙니다.

## 1분 만에 써보기

1. [데모](https://d3nymxwog7uj8p.cloudfront.net/?lang=ko)를 열고 **Nova 2.5 Sonic**이 선택되어 있는지 확인합니다.
2. 마이크 없이 시험하려면 **한국어 샘플 음성**을 누릅니다. 조수석 온도가 25도로 바뀌고 답변이 나오는지 확인하세요.
3. 직접 말하려면 **마이크 시작**을 누르고 브라우저의 마이크 권한을 허용합니다. 아래 문장을 하나씩 말해 보세요.

| 말해 볼 문장 | 확인할 결과 |
| --- | --- |
| “운전석 온도 24도로 맞춰줘” | 운전석 온도 변경 |
| “에어컨 끄고 김서림 제거 켜줘” | 공조 설정 두 개 변경 |
| “조수석 29도… 아니, 24도로 바꿔줘” | 최종 요청을 이해하고 조수석 설정 |
| “재즈 라디오 틀어줘” | 실제 라디오 재생 |
| “수원 날씨 알려줘” | 차량 패널에 날씨 조회 결과 표시 |

**차량 초기화**를 누르면 같은 상태에서 다시 시험할 수 있습니다. 라디오는 실제 스트림이지만, 차량 미디어 상태와 내비게이션 목적지는 시뮬레이션입니다.

## 음성 입력 방식을 비교해 보세요

화면의 **Sonic 입력 방식**에서 세 가지를 고를 수 있습니다. 세 경로 모두 Sonic이 답변과 차량 도구 호출을 담당합니다.

| 방식 | 음성을 듣는 방법 | 별도 GPU 서버 |
| --- | --- | --- |
| **Sonic 단독** | Sonic이 음성을 직접 듣고 답합니다. | 필요 없음 |
| **Transcribe + Sonic** | Amazon Transcribe가 전사한 뒤 Sonic이 답합니다. | 필요 없음 |
| **Whisper + Sonic** | 자체 서버의 Whisper가 전사한 뒤 Sonic이 답합니다. | 현재 데모에서 필요 |

Transcribe와 Whisper는 일부 한국어 음성의 인식을 개선할 수 있지만, 모든 요청에서 더 정확한 것은 아닙니다. 외부 ASR 방식은 발화가 끝난 뒤 확정 전사를 Sonic에 전달하므로 Sonic 단독과 턴 처리 방식도 다릅니다.

**모델·음성 설정 → Sonic 실행 경로**에서는 Sonic 직접 연결과 **AgentCore Runtime + Strands**를 비교할 수 있습니다. 두 경로는 같은 차량 실행기와 검증 규칙을 사용합니다.

## 테스트 결과 한눈에 보기

같은 합성 한국어 차량 요청 **31건을 각 방식에 한 번씩** 재생하고 액션, 차량 상태, 필요한 답변과 음성을 엄격하게 채점한 결과입니다. 실행 경로는 Sonic 직접 연결입니다.

| 음성 입력 | 차량 명령 성공 | 첫 서버 음성 중앙값 / p95 |
| --- | ---: | ---: |
| Sonic 단독 | 23/31 | 1.311초 / 2.698초 |
| Whisper + Sonic | 26/31 | 0.715초 / 0.927초 |
| Transcribe + Sonic | 26/31 | 0.663초 / 0.824초 |

이 점수는 일반적인 음성 인식률이 아니라 **이 데모의 차량 명령 성공률**입니다. 실제 상태가 맞아도 불필요한 도구 인자나 안전한 거절이 엄격 기준에서 실패로 잡힌 사례가 있습니다. 열선의 불필요한 `zone: both`만 같다고 보면 각각 25/31, 27/31, 26/31입니다. 나머지 채점 기준은 바꾸지 않았습니다.

합성 음성·소규모·각 1회 시험이므로 실제 운전 환경의 품질을 보장하지 않습니다. 위 시간은 브라우저 재생·마이크 발화 종료 대기·초기 연결을 제외하며, Whisper와 스트리밍 경로의 측정 시작점도 다릅니다. **실제 대화 속도의 순위로 단정할 수 없습니다.**

[AgentCore와 직접 연결의 12건 비교, 실패 사례 및 상세 결과](README.ko.details.md) · [원시 시험 기록](research/sonic-agentcore-comparison) · [시험 스크립트](scripts/sonic-three-mode-vehicle-benchmark.mjs)

## 어떻게 동작하나요?

```mermaid
flowchart LR
    U[브라우저 음성·화면] <--> B[Node 앱 백엔드]
    B -->|선택: 음성을 전사| ASR[Transcribe 또는 Whisper]
    ASR -->|확정 전사| B
    B <-->|기본: 직접 연결| S[Bedrock · Nova 2.5 Sonic]
    B <-->|선택: 인증된 WebSocket| R[AgentCore Runtime · Strands Bidi]
    R <-->|양방향 음성·텍스트| S
    B <-->|차량 명령 검증·실행| V[가상 차량 상태]
    B <-->|외부 정보 도구 · 설정 시 MCP| G[AgentCore Gateway]
    G --> X[날씨·웹검색 등 외부 서비스]
```

- **Sonic 직접 연결이 기본**입니다. 사용자가 `AgentCore Runtime + Strands`를 선택하면 백엔드가 Runtime에 연결하고, Runtime의 Strands Bidi 에이전트가 Sonic과 통신합니다. 두 경로 모두 Sonic이 답변 음성을 생성합니다.
- Sonic이 차량 도구를 호출하면 **Node 백엔드**가 인자를 검증하고 가상 차량 상태를 변경합니다. Runtime 경로에서는 도구 호출과 결과가 Runtime과 백엔드 사이를 왕복합니다.
- 외부 정보 조회는 **AgentCore Gateway가 설정된 경우 MCP를 통해** 처리합니다. 라디오, 타이머, 메모, 계산 등은 백엔드에서 처리하는 경로도 있습니다. Gateway가 설정되지 않은 경우 일부 정보 도구는 로컬 공급자 경로를 사용합니다.
- Transcribe와 Whisper는 **선택 가능한 음성 입력 경로**입니다. 전사 결과는 백엔드를 거쳐 선택한 Sonic 실행 경로에 전달됩니다. 일반 Polly 음성은 별도 미리 듣기이며 Sonic 응답 음성이나 복제 음성은 아닙니다.

[구현 상세와 연결 설정](README.en.details.md#sonic-first-strands-bidi-and-agentcore-runtime) · [정보 도구 구성](docs/ASSISTANT_TOOLS.md)

## 로컬에서 실행하기

Node.js 22.9 이상과 Sonic을 사용할 수 있는 AWS 자격 증명이 필요합니다. 기본 Sonic 경로에는 자체 GPU가 필요하지 않습니다.

```bash
npm ci
cp .env.example .env
# .env에서 AWS_PROFILE 등 AWS 설정을 확인하세요.
npm start
```

브라우저에서 [http://localhost:8787](http://localhost:8787)을 엽니다. Transcribe는 별도 AWS 권한이 필요하고, Whisper 모드는 연결된 자체 Whisper 서버가 있어야 합니다. AgentCore Runtime·Gateway 설정과 AWS 권한은 [상세 설명](README.en.details.md#sonic-first-strands-bidi-and-agentcore-runtime)을 참고하세요.

Qwen 같은 공개 가중치 모델은 GPU에서 자체 서빙하거나 SageMaker 엔드포인트용으로 구성할 수 있습니다. 이 저장소에는 SageMaker 배포 구현이 없으며, 이전만으로 품질이나 속도가 자동 개선되지는 않습니다. [EC2와 SageMaker 비교](README.en.details.md#what-would-improve-with-sagemaker)

[아키텍처와 도구](docs/ARCHITECTURE.md) · [배포 안내](docs/DEPLOYMENT.md) · [모델 목록](model-catalog.json) · [라이선스](LICENSE)
