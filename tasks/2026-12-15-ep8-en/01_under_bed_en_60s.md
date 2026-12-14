# 📱 지시서: 8편 영문판(해외 쇼츠 채널용) 제작 (`shorts_08_under_bed_en`)

## 0. 작업 원칙 (필수)
- **모든 진행 보고는 한국어로 작성한다.**
- 이미지는 새로 생성하지 않고 **`tasks/2026-12-15-ep8/assets/`의 20장을 그대로 재사용**한다.
- 대본은 같은 폴더 `script_en.md`를 그대로 사용한다 (55~60초 분량).
- **회차 번호 표기 금지**.

## 1. 영상 포맷 & 자막
- **비율/해상도**: `1080x1920` (9:16), `30fps`, **55~60초**, **24MB 이하**
- **상단 타이틀** (블랙 반투명 바, 굵은 영문 산세리프 2줄):
  - 1줄(흰색): `MISSING FOR 7 DAYS`
  - 2줄(노란색 `#FFE58F`): `MY ROOMMATE WAS UNDER MY BED`
- **하단 자막**: 중앙 1줄, 핵심 키워드(`right underneath my bed`, `icy fingers`, `standing inside your closet`)만 노란색 강조
- **엔딩**: 마지막 질문 문장 4줄 고정 표시

## 2. TTS & 사운드
- **화자**: `Qwen3-TTS` 영어 화자 (낮고 긴장감 있는 여성 톤, 예: `Serena` 또는 영어 지원 여성 화자, 속도 `1.08~1.12`)
- `Do not even tell the police.` 직전 0.25초 정적 + 저음 히트
- BGM·효과음은 `outputs/2026-12-15-ep8/`와 동일 톤 재사용

## 3. 산출물
1. `outputs/2026-12-15-ep8-en/shorts_08_under_bed_en.mp4` (24MB 이하)
2. `outputs/2026-12-15-ep8-en/shorts_08_under_bed_en_check.png`
3. `outputs/2026-12-15-ep8-en/README.md` (영문 업로드 제목: `Missing for 7 Days, My Roommate Was Under My Bed #shorts`, 해시태그 포함)
