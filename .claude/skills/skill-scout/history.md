# 스킬 비서 기록

예전에 추천·설치·거절한 스킬. 거절한 것은 다시 추천하지 않고, 보류는 3개월 뒤 다시 본다.
(공개 저장소일 수 있으니 고객명·연락처·금액 등 민감 정보는 쓰지 않는다.)

## 2026-11-24
- 설치함: hyperframes, hyperframes-cli, hyperframes-registry, media-use, reverse-any-video, style-sampling (heygen-com/hyperframes) — 광고 영상 제작
- 분석 영역: 정책자금·지원사업 컨설팅 / 메타 광고 소재 / 상세페이지·상담 신청 전환 / 콘텐츠 검수
- 검색어: meta ads creative, ad creative testing, landing page conversion, 카드뉴스, instagram carousel, 정부지원사업, reels script hook, lead nurture follow-up
- 추천 (결정 대기):
  - consult-gov-grant (modu-ai/moai-cowork)
  - ad-creative (coreyhaines31/marketingskills)
  - commerce-ad-claim-compliance-kr (modu-ai/moai-cowork)
  - cro (coreyhaines31/marketingskills)
- 제외:
  - 릴스 대본·카드뉴스 스킬들 (Ootto-AI/claude-content-skills, sergebulaev/instagram-skills 등) — insaem-content-master와 겹침
  - marketing-meta-ads-analyzer (modu-ai/moai-cowork) — 내용이 얇고 소재 허브·Meta 광고 연결과 겹침
  - government-support-survey (NomaDamas/k-skill) — 실행 때마다 외부 패키지·외부 서버 경유, consult-gov-grant로 대체
  - doc-hwp (modu-ai/moai-cowork) — 보류: 한글 파일 사업계획서를 자주 만들면 재검토

## 2026-11-24 (관찰 기반 재평가)
- 방식 변경: 작업 세션 관찰 → 마찰 패턴 점수 → 기준 통과 시에만 추천
- 철회 (관찰된 마찰과 연결 안 됨):
  - ad-creative (coreyhaines31/marketingskills) — 소재 기획에서 반복 막힘이 관찰되지 않음
  - cro (coreyhaines31/marketingskills) — 상세페이지 전환 관련 마찰 관찰 안 됨
  - consult-gov-grant (modu-ai/moai-cowork) — 관찰된 마찰은 '공고 탐색'이 아니라 '기준 수치 원문 확인'이라 적합도 낮음
- 추천 (결정 대기):
  - legal-contract-review (modu-ai/moai-cowork) — 계약서 패턴, 점수 18
  - commerce-ad-claim-compliance-kr (modu-ai/moai-cowork) — 광고 문구 패턴, 점수 12
- 제안: 정책 기준 원문 확인 — 맞는 공개 스킬 없음, 전용 스킬 제작 제안

## 2026-11-24 (방식 변경: 프로젝트 감시)
- 대표님 요청: 지난 작업 이력이 아니라, 앞으로 진행하는 프로젝트를 지켜보다가 추천
- 과거 이력 기반 관찰 일지(observations.md) 삭제
- 철회 (과거 이력 기반이라): legal-contract-review, commerce-ad-claim-compliance-kr (modu-ai/moai-cowork)
- 추천 (결정 대기):
  - webapp-testing (anthropics/skills) — 회사 업무 플랫폼 / 테스트 단계, 중요도 3 × 적합도 2 = 6
- 2026-11-24 webapp-testing 설치 승인. 프로젝트 저장소(kbgc-agent-team)는 이 세션에서 접근 불가 → 프로젝트 세션에 설치 명령 전달 대기. 설치 명령은 빈 폴더에서 시험해 정상 동작 확인(파일 6개, 점검 때와 동일)

## 2026-11-25 21시 (정기 확인)
- 새 세션 1개: 정책자금 절차 안내 문서 묶음 — 한 번에 끝난 문서 작업이라 프로젝트 아님
- 회사 업무 플랫폼: 테스트 → 배포 단계 진입
- 추천 (결정 대기):
  - korean-privacy-terms (kimlawtech/korean-privacy-terms) — 배포 단계 / 개인정보 처리방침·동의 화면, 중요도 3 × 적합도 3 = 9
- 기준 미달: PWA·푸시 알림 스킬 (점수 4)
- 2026-11-25 korean-privacy-terms 설치 승인 → 프로젝트 세션에 설치 요청 전달 (이 세션은 프로젝트 저장소 권한 없음). 다음 정기 확인 때 설치 결과 확인
- 2026-11-26 확인: korean-privacy-terms 설치 완료 (프로젝트 세션이 대표님께 재확인 후 설치, 프로젝트 저장소 커밋 371fbc7)
- 2026-11-26 17시 확인: 새 세션 3개 — 2개는 회사 업무 플랫폼의 도메인 게시 작업(대표님 PC, 요약만 확인 가능), 1개는 고객사 사업계획서 1회 검토(단발). 새 추천 없음
- 2026-11-29 17시 확인: 새 세션 1개(영상 분석 스킬 설치) — 단발 도구 설치라 프로젝트 아님. 대표님 PC 2대에 설치 예정이라 설치 전 점검만 수행: 위험 없음, 주의 3가지(플러그인 자동 실행 훅, 쿠키 사용 꺼둘 것, 엔진 local 유지)
- 2026-11-30 확인 방식 수정: 세션 목록이 '시작 순서' 정렬이라 앞쪽 6개만 보면 예전에 시작한 감시 프로젝트의 갱신을 놓침 → SKILL.md에 '모든 페이지 확인 또는 감시 세션 직접 확인' 규칙 추가. 전체 재확인 결과 놓친 단계 변화 없음

## 2026-11-30 13시 (정기 확인)
- 회사 업무 플랫폼: 자체 서버 운영 시작 직전 (접속 잠금 해제) → 서버 보안·백업 재평가
- 추천 (결정 대기):
  - linux-hardening (BagelHole/DevOps-Security-Agent-Skills) — 중요도 3 × 적합도 2 = 6 · 스크립트 있음(위험 패턴 없음), 일괄 적용 시 접속 차단 주의
  - database-backups (같은 출처) — 중요도 3 × 적합도 2 = 6 · 설명서만
- 새 세션: 대표님 PC에서 영상 분석 스킬 설치 진행 (단발, 기존 항목에 포함)
- 2026-11-30 17시 확인: 새 프로젝트 2개 감시 시작(12월 콘텐츠 시리즈, 청년창업자금 분석기 개선). 롱폼 대본 스킬은 4점으로 기준 미달 → 추천 없음
- 2026-11-30 21시 확인: 새 세션 2개(광고 도구 공유 패키지, 계약서 마무리 알림) — 단발. 분석기 판정 흔들림에 맞는 공개 스킬 없음(3점). 콘텐츠 주제 법률 검토는 쟁점 확인 불가로 보류. 새 추천 없음

## 2026-12-01 21시 (정기 확인)
- 회사 업무 플랫폼: 배포 → 운영 단계 진입 (직원 실사용 시작)
- 운영 단계 능력 평가: 오류 감지(운영 감시 스킬, 2점), 정산 규칙 노무 검토(legal-compliance-check·hr-employment, 3점) — 기준 미달. 백업은 기존 추천(database-backups) 결정 대기 유지
- 새 세션 7개: 채널 학습·12월 대본(12월 콘텐츠 시리즈에 포함), 원격 제어 설정(제외). 세무 분야 유튜브 채널을 후보로 등록
- 새 추천 없음
- 2026-12-02 13시 확인: 대표님 PC 세션 10개가 한꺼번에 보관됨(정리 작업, 새 활동 아님). 새 세션·단계 변화 없음, 새 추천 없음
- 2026-12-02 17시 확인: 새 프로젝트 '신입 컨설턴트 교육 과정' 감시 시작(자료 수집·구성 단계). 후보 sales-ramp-enablement(NEON-Rutger/B2B-revops-skills) 4점으로 기준 미달. 회사 업무 플랫폼·12월 콘텐츠는 같은 단계. 새 추천 없음
- 2026-12-02 21시 확인: 단계 변화 없음(교육 과정 자료 수집, 1월 대본 초안, 플랫폼 운영 중 반영). 광고 시험 제안을 후보로 등록. 새 추천 없음
- 2026-12-03 17시 확인: 12월 콘텐츠 → 편집 단계 시작(기존 도구로 충분, 검색 안 함). 세무 분야 릴스 시리즈 감시 확정(대본 단계). 새 세션 2개(효과음 사례 조사, 브리핑 자료 1건)는 단발. 새 추천 없음
- 2026-12-05 13시 확인: 새 세션 2개(파일 찾기 — 단발), 회사 업무 플랫폼은 화면 소소한 개선(같은 운영 단계). 새 추천 없음
- 2026-12-06 17시 확인: 12-05에 시작한 찾기 세션 2개가 이어짐 — 업무 프로젝트가 아닌 개인 조사라 제외. 새 추천 없음
- 2026-12-07 13시 확인: 새 세션 1개(공고문 분석 — 방금 시작, 내용 미확인이라 일단 단발로 보고 다음 확인에서 이어지면 재분류), 회사 업무 플랫폼은 고객 등록 화면 개선(같은 운영 단계). 새 추천 없음
- 2026-12-07 17시 확인: '공고문 분석'이 사업계획서 수정·제출 준비까지 이어져 '지원사업 공고 대응 사업계획서'를 후보로 등록(다른 PC 세션이라 요약만 확인). 회사 업무 플랫폼은 고객 진행 관리 기능 보완(같은 운영 단계), 12월 대본 세션 재개(같은 대본 단계). 새 추천 없음
