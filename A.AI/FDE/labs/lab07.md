# 07. Cost/token Estimation, Analysis, and Optimization

## 목표: 멀티 에이전트의 쿼리당 비용을 측정하고, 품질을 유지하면서 절반 수준으로 줄입니다.

##### 핵심 내용

- 질문 하나가 코디네이터 호출, 서브 에이전트 호출, 검색, 추론 토큰으로 퍼져 나가므로 usage ledger로 비용을 분해합니다.
- 절감 수단은 세 가지입니다: 모델 티어링, 컨텍스트 캐싱, 추론·검색 토큰 감축. 변경할 때마다 품질 점수를 측정합니다.

최종 과제 조건

│ 항목 │ 조건 │
|------------|----------------------------------------|
│ 평가 데이터 │ held-out 쿼리 16개 │
│ 평균 비용 │ $0.0135 이하 │
│ 평균 품질 │ 0.90 이상 │
│ Coordinator │ Pro 또는 Flash만 가능 (Flash-Lite 금지) │
│ 임베딩 모델 │ gemini-embedding-001 고정 │
│ 조정 항목 │ MY_MODELS, MY_THINKING, MY_TOPK │

##### 랩 흐름

1. Workbench에서 JupyterLab을 열고 파일을 확인합니다.
2. 노트북의 설치 셀을 실행하고 커널을 재시작합니다.
3. Part 0에서 Agent Search 리소스를 프로비저닝하고 진행을 체크합니다.
4. 기준 비용을 측정하고 세 가지 수단을 차례로 적용합니다.
5. Part 6의 TODO를 채워 PASS를 받고 final_metrics.json을 업로드합니다. TODO를 채우기 전의 AssertionError는 의도된 동작입니다.

세부 절차는 노트북(code_assistant_cost_optimization.ipynb) 안에 있습니다. 이 노트북은 저장된 HTML에 없어서, 중간 단계는 위의 큰 흐름까지만 확인할 수 있습니다.

---

```bash
gcloud auth login
# 코드 확인필요
gcloud storage cp -r "gs://qwiklabs-gcp-04-e9f9065881d4-l400-apex/*" ~/.
mkdir ~/.vscode && cp ~/settings.json ~/.vscode/
agy
```

```text
fastevolve MAP-Elites 섬 구조, 단계적 평가, 로컬 Ollama 앙상블을 갖춘 최소 구현 AlphaEvolve입니다. GPU 런타임에서는 qwen2.5-coder:7b, llama3.1:8b, gemma2:9b 같은 모델이 무리 없이 돌아가고, 훨씬 나은 진화 결과를 낸다고 안내합니다.

질문을 "Gemma 자체를 최적화할 수 있나"로 읽는다면

이 경우는 가능합니다. AlphaEvolve는 대상이 무엇이든 기준 알고리즘과 목표를 주면 더 나은 해법을 자동으로 탐색해서 사람이 읽을 수 있는 최적화된 코드로 돌려주는 방식이라서, 코드와 평가 기준만 있으면 됩니다. 예를 들어 Gemma 추론 커널, 양자화 설정 탐색, 파인튜닝 데이터 전처리 코드 같은 것을 Gemini 기반 AlphaEvolve로 최적화할 수 있습니다. Google도 AlphaEvolve로 Gemini 아키텍처의 핵심 커널을 23% 빠르게 만들어 Gemini 학습 시간을 1% 줄였다고 밝혔습니다.
```

| #   | configuration                         | cost_per_query |    quality | cost_vs_baseline | quality_vs_baseline |
| --- | ------------------------------------- | -------------: | ---------: | ---------------: | ------------------: |
| 0   | baseline (Pro coordinator)            |     0.02851415 | 1.00000000 |              +0% |               +0.00 |
| 1   | lever 1a: tiering (Flash @ HIGH)      |     0.02004451 | 1.00000000 |             -30% |               +0.00 |
| 2   | lever 1b: tiering (Flash-Lite @ HIGH) |     0.01133400 | 0.98330000 |             -60% |               -0.02 |
| 3   | lever 3a: thinking LOW (Flash)        |     0.01352503 | 1.00000000 |             -53% |               +0.00 |
| 4   | lever 3b: thinking LOW + top_k 2      |     0.01236673 | 0.98330000 |             -57% |               -0.02 |
