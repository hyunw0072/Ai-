# PC 클로드 스킬 일괄 세팅 가이드

이 파일은 `hyunw0072/Ai-` 저장소를 PC 클로드에서 처음 열었을 때, 영상·편집·마케팅 스킬을 `.claude/skills/`에 한 번에 정렬·설치하기 위한 지시서입니다.

## 이미 저장소에 포함된 스킬 (바로 사용 가능)
1. `.claude/skills/viral-hooks-and-psychology.md` — 바이럴 릴스 구조 분해 & 마케팅 심리 16가지
2. `.claude/skills/high-cpm-topic-filter.md` — 고단가(CPM) & 제휴 전환 주제 선별 기준

## PC 클로드가 추가로 설치·연동할 오픈소스 도구
아래 3가지는 PC 로컬 환경(`ffmpeg`, `node`, `python` 등)에 맞춰 공식 GitHub 저장소를 확인한 뒤 설치하고, 사용법을 `.claude/skills/`에 정리해 두세요.

1. **영상 편집 자동화 (`ffmpeg-skill`)**
   - 용도: 무음 구간 자동 컷, 세로 쇼츠/릴스(9:16) 변환, 오디오 노멀라이즈
   - 할 일: 로컬 `ffmpeg` 설치 여부 확인 후, 에이전트용 ffmpeg 스킬을 `.claude/skills/ffmpeg-editing.md`로 등록

2. **효과음 자동 매칭 (`EarShot`)**
   - 용도: 영상 장면에 맞는 효과음(SFX) 자동 추천 및 삽입
   - 할 일: GitHub에서 `EarShot` 오픈소스 저장소 확인 후 로컬 세팅 가능 여부 점검 및 `.claude/skills/sfx-earshot.md` 정리

3. **코드 기반 쇼츠 & 자막 (`Remotion` + `WhisperX`)**
   - 용도: 템플릿 기반 쇼츠 자동 렌더링 + 단어 단위 타이밍 자막 생성
   - 할 일: 필요 시 프로젝트 내 `video-pipeline/` 폴더에 초기 템플릿 세팅
