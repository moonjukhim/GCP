### 1. 에이전트 카드(Agent Card) URL

현재 정상 응답 중인 bq-agent의 외부 Agent Card URL은 아래 두 경로 모두 동일하게 사용할 수 있습니다.

• 기본 경로: http://136.65.191.183:8080/.well-known/agent-card.json
• A2A 앱 경로: http://136.65.191.183:8080/a2a/app/.well-known/agent-card.json
──────

### 2. 배포한 bq-agent를 다음번에 다시 활용하는 방법

GKE Autopilot 클러스터에 상시 구동 중이므로, 클러스터를 삭제하지 않는 한 다시 배포할 필요 없이 위 URL만으로 언제든 바로 호출할 수 있습니다.

#### ① 상위/다른 에이전트(RemoteA2aAgent)에서 연동해 쓰기

~/.bashrc에 URL을 저장해 두면 새 터미널이나 Cloud Shell 재접속 후에도 그대로 유지됩니다.

    export BQ_AGENT_URL='http://136.65.191.183:8080/.well-known/agent-card.json'
    echo "export BQ_AGENT_URL='${BQ_AGENT_URL}'" >> ~/.bashrc

• 워크스페이스의 agent.py:148-154처럼 ADK의 RemoteA2aAgent에서 agent_card에 이 URL만 넘기면 피어(Peer) 에이전트로 즉시 연결됩니다:
from google.adk.agents.remote_a2a_agent import RemoteA2aAgent

    bug_db_agent = RemoteA2aAgent(
        name="bug_db_agent",
        description="Searches the internal bug database in BigQuery.",
        agent_card=os.environ["BQ_AGENT_URL"],
        use_legacy=False,
    )

#### ② CLI에서 원격 에이전트로 직접 질문하기

로컬 서버를 띄우지 않고 어느 디렉터리에서든 배포된 GKE 엔드포인트로 바로 질의할 수 있습니다.

    agents-cli run --url http://136.65.191.183:8080 --mode a2a "FastAPI returns a 500 on startup after a dependency bump."

(출력되는 --session-id <ID>를 붙이면 이전 대화를 이어서 진행할 수 있습니다.)

#### ③ Gemini 앱에 등록해 UI에서 사용하기 (선택)

Gemini 앱(구 Gemini Enterprise)이 있다면 Agent Card URL로 등록해 웹 UI에서도 활용할 수 있습니다.

    agents-cli publish gemini \
      --agent-card-url "http://136.65.191.183:8080/a2a/app/.well-known/agent-card.json" \
      --gemini-app-id "<GEMINI_APP_RESOURCE_NAME>"

#### ④ 나중에 확인하거나 코드를 수정해 업데이트할 때

• 접속 주소/파드 상태 다시 확인 (새 세션에서 kubectl 자격증명이 초기화된 경우):
gcloud container clusters get-credentials bq-agent \
 --region us-central1 \
 --project qwiklabs-gcp-01-3507ebd64785
kubectl get svc,pods -n bq-agent

• 코드 수정 후 재배포: bq-agent 폴더(agent.py, tools.py)에서 코드를 수정한 뒤 agents-cli deploy --project qwiklabs-gcp-01-3507ebd64785를 실행하면 기존
클러스터와 외부 IP(136.65.191.183)는 유지된 채 새 컨테이너 이미지만 롤아웃됩니다.

---
