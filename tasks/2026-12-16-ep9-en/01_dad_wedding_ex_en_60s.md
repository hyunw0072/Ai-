# 📱 지시서: 9편 영문판(해외 쇼츠 채널 Night Library용) 제작 (`shorts_09_dad_wedding_ex_en`)

## 0. 작업 원칙 (필수)
- **모든 진행 보고는 한국어로 작성한다.**
- 이미지는 새로 생성하지 않고 **`tasks/2026-12-16-ep9/assets/`의 20장(`cut_01.png` ~ `cut_20.png`)을 그대로 재사용**한다.
  - ★ 그 폴더 `assets/`가 비어 있으면(이미지 생성 크레딧 소진으로 미생성 상태) `tasks/2026-12-16-ep9/01_dad_wedding_ex_shorts_60s.md`의 **부록 A 영문 프롬프트**로 먼저 20컷을 만든 뒤, 한국판과 이 영어판을 같은 에셋으로 렌더한다.
- 대본은 같은 폴더 `script_en.md`를 그대로 사용한다 (약 160단어, 53~58초 분량 — TTS 실측이 넘치면 `atempo`를 1.12~1.16까지 올려 58초 이내로 맞춘다).
- **회차 번호 표기 금지**: 영상 상단 타이틀·자막·유튜브 업로드 제목에 `EP.09` 등을 넣지 않는다.
- 미국 시청자 기준 자연스러운 구어체를 유지하고, 화면 자막에는 **큰따옴표와 아라비아 숫자를 쓰지 않는다**(`two years`, `every Saturday`처럼 단어로 표기).

## 1. 영상 포맷 & 자막
- **비율/해상도**: `1080x1920` (9:16), `30fps`, **53~58초**, **24MB 이하**
- **컷 호흡**: 한국판과 동일 — 컷 1~17은 2.2~2.9초, 컷 18~20은 3.2~4.5초, 크로스 디졸브 0.25~0.30초 + 미세 줌인(`1.00 → 1.03`)
- **상단 타이틀** (블랙 반투명 바, 굵은 영문 산세리프 2줄):
  - 1줄(흰색): `MY DAD'S WEDDING MC`
  - 2줄(노란색 `#FFE58F`): `WAS MY EX-BOYFRIEND`
- **하단 자막**: 중앙 1~2줄, 반투명 어두운 바 위 흰색, 핵심 키워드만 노란색 강조 — `my ex's`, `in a tuxedo`, `two-for-one joke`, `asked him out for a drink`, `every Saturday for two years`, `never misses my ex's birthday`
- **엔딩**: 마지막 컷(20) 위에 3.5초간 2줄 고정 —
  `Would you call your dad out on it,` / `or just let it go?`

## 2. TTS & 사운드
- **화자**: `Qwen3-TTS` 영어 여성 화자(예: `Serena`, 낮고 마른 코미디 톤), 속도 `1.08~1.12`
- 문장 앞뒤 무음 정리. `We were over.` 뒤 `0.2초` 정적, `His loyalty to my dad never was.` 직전 `0.15초` 정적
- BGM·효과음은 `outputs/2026-12-16-ep9/`와 동일 톤 재사용 (밝은 웨딩 팡파르 → 코믹 브라스 → 카톡 순간 신스 브레이크 → 엔딩 피아노, `-25dB` 이하)

## 3. 산출물
1. `outputs/2026-12-16-ep9-en/shorts_09_dad_wedding_ex_en.mp4` (53~58초, 24MB 이하)
2. `outputs/2026-12-16-ep9-en/shorts_09_dad_wedding_ex_en_check.png`
3. `outputs/2026-12-16-ep9-en/README.md` (총 컷 수, 러닝타임, 속도/무음 설정, 업로드용 제목·해시태그 포함)
   - 업로드 제목 예: `My Dad's Wedding MC Was My Ex-Boyfriend #shorts`
   - 해시태그 예: `#storytime #comic #exboyfriend #weddingdrama #shorts`

## 부록. 영어 자막 22줄 (TTS 타임코드 기준, 20컷 위를 흐른다)
| # | Caption | Highlight |
|---|---|---|
| 1 | I walked into my dad's wedding, | |
| 2 | and the name on the MC's podium card was my ex's. | my ex's |
| 3 | Two years of silence, | |
| 4 | and there he was in a tuxedo, | in a tuxedo |
| 5 | reading the cue sheet like he ran the place. | |
| 6 | I asked what he was doing here. | |
| 7 | He grinned, said he came as a guest of the groom, | |
| 8 | and told the host's daughter to sit up front. | sit up front |
| 9 | Turns out my dad asked my current boyfriend to host first, | |
| 10 | but he opened with a two-for-one joke about the remarriage, | two-for-one joke |
| 11 | so my dad called the ex he always adored. | |
| 12 | After the reception, | |
| 13 | my dad asked him out for a drink. | asked him out for a drink |
| 14 | I figured he was trying to set us up again. | |
| 15 | That night, my ex sent me a photo. | |
| 16 | Screen golf, | |
| 17 | the two of them side by side. | |
| 18 | Every Saturday for two years. | every Saturday for two years |
| 19 | We were over. | |
| 20 | His loyalty to my dad never was. | |
| 21 | And my dad still forgets my boyfriend's name, | |
| 22 | but he never misses my ex's birthday. | never misses my ex's birthday |

※ 컷 경계와 자막 경계는 1:1이 아니다. 한국판과 같은 컷 위에 영어 자막을 얹되, 최종 배치는 영어 TTS 실측 타임코드에 맞춘다.
