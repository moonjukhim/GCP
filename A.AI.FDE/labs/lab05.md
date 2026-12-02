# 05. Hillclimbing with Autoraters

## 목표: LLM 판정자의 평가 기준 중 믿을 만한 것을 고르고, 그 점수로 부동산 분석 에이전트를 개선합니다.

##### 핵심 내용

- 점수를 쓰기 전에 판정자 자체의 일관성부터 확인합니다.
- 평가 서비스는 4표 다수결을 쓰므로 일치도가 부풀려집니다. 따라서 기준을 보수적으로 잡아야 합니다.
- 지표 중 일부는 distractor이고, 'homogeneity trap'도 조심하라고 안내합니다. 어떤 지표가 distractor인지는 지침에 나오지 않으므로 직접 판단해야 합니다. 단순 일치율보다 Krippendorff's Alpha와 보고서 간 점수 분산을 함께 보는 편이 안전합니다(제 해석입니다).

##### 랩 흐름

1. 환경 설정 후 adk web으로 re_analyst 에이전트를 실행해 구조를 파악합니다.
2. 10개 필지에 대해 에이전트를 돌려 evalset을 만듭니다.
3. dry-run으로 평가 프롬프트를 확인하고, k=3으로 실제 평가를 실행합니다.
4. 미리 준비된 데이터(32 필지 × 19 기준 × 15 패스)를 분석해 신뢰할 만한 기준 3개를 골라 제출합니다.
5. run_hillclimb로 기준점을 잽니다.
6. 판정 근거, rubrics.json, 에이전트 실행 기록을 보고 스킬을 수정합니다.
7. cost-per-acre와 neighboring-flood-risk 평균이 둘 다 4.0 초과할 때까지 반복합니다. 체크는 마지막 실행만 보므로, 달성하면 바로 눌러야 합니다.

---

##### Step 4 :

```bash
cd ~/autoraters
echo -n "environmental-esa,monthly-tax-holding,flood-zone-flagging" > best_criteria_submission.txt
cat best_criteria_submission.txt
gcloud storage cp best_criteria_submission.txt gs://qwiklabs-gcp-01-b08209d544ca-bucket/best_criteria_submission.txt
```
