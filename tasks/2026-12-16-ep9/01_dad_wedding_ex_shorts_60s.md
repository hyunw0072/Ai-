# 📱 지시서: 아빠 재혼식 사회자가 내 전남친인 역설 코미디 세로 숏츠 제작 (`shorts_09_dad_wedding_ex`)

## 0. 작업 원칙 (필수)
- **모든 진행 보고와 결과 요약은 한국어로 작성한다.**
- 대본은 같은 폴더의 `script.md`를 그대로 사용한다 (공백 포함 약 559자, 약 53초).
- 이미지는 같은 폴더 `assets/`의 **미형 한국 로맨스·코미디 웹툰 스타일 세로 일러스트 20장**(`cut_01.png` ~ `cut_20.png`)을 순서대로 전부 사용한다.
- **★ assets가 비어 있는 경우(중요)**: 현재 이미지 생성 크레딧 소진으로 20컷이 아직 생성되지 않았다. 이때는 **부록 A의 영문 프롬프트를 컷별로 그대로 사용해** PC 클로드(또는 그록 이미지 생성)에서 20장을 만들고, 파일명을 `cut_01.png` ~ `cut_20.png`로 맞춰 `assets/`에 넣은 뒤 렌더한다. 프롬프트 맨 앞의 `STYLE` 블록과 필요한 `CHARACTERS` 블록은 **컷마다 그대로 붙여** 인물 일관성(검은 생머리 여주, 턱시도 전남친, 은발 신랑 아빠, 캐주얼 현남친)을 유지한다.
- **회차 번호 표기 금지**: 영상 상단 타이틀·자막·유튜브 업로드 제목에 `9화`, `EP.09` 등을 넣지 않는다.

---

## 1. 영상 포맷 & 컷 호흡
1. **비율/해상도**: `1080x1920` (9:16 세로형 숏츠), `30fps`, **53~58초**, **24MB 이하**
2. **컷 호흡 (1초 빠른 컷 금지)**:
   - 컷 1~17은 **2.2~2.9초**, 컷 18~20(카톡 반전~엔딩)은 **3.2~4.5초**로 여운을 준다.
   - 컷 전환 시 **0.25~0.30초 부드러운 크로스 디졸브**와 미세 줌인(`1.00 → 1.03`)을 적용한다.
   - 내레이션이 자막과 어긋나지 않도록 **TTS 타임코드에 컷 경계를 맞춘다**(자막 24줄이 20컷 위를 흐르는 구조 — 부록 B).
3. **상단 타이틀** (상단 7~13% 블랙 반투명 바, 굵은 고딕 2줄):
   - 1줄(흰색): `아빠 재혼식 사회자가`
   - 2줄(노란색 `#FFE58F` 강조): `내 전남친이었다`
4. **하단 자막**:
   - 하단 24~26% 위치 중앙, 반투명 어두운 바 위 흰색/크림색 폰트
   - 큰따옴표(`"`)·아라비아 숫자 없이 출력
   - 핵심 키워드만 노란색 강조: `전남친 이름`, `턱시도를 차려입고`, `원플러스원 드립`, `어깨를 툭 치며`, `매주 토요일마다`, `생일은 기가 막히게`
5. **엔딩 댓글 유도**: 마지막 컷(20) 위에 3.5초간 2줄 고정 —
   `여러분이라면 이 상황, 아빠한테 말리시겠어요?` / `아니면 그냥 두시겠어요?`

---

## 2. TTS 톤 & 사운드 연출
- **화자**: `Qwen3-TTS (Sohee)` 단일 화자 (황당한 자조 → 어이없는 코미디 → 밤 카톡의 서늘함 → 건조한 팩트 폭격)
- **속도 & 무음 트림**: `atempo=1.14~1.16`, 문장 앞뒤 무음 정리, `너랑은 끝났어도 형님이랑은 의리 지킨다고.` 직전 `0.2초` 정적, `지금도 아빠는 내 현남친 이름은 까먹으면서` 앞에도 `0.15초` 정적
- **BGM & SFX**: 밝은 웨딩 팡파르(-25dB) → 코믹 브라스·피치카토 → 카톡 도착 순간 음악 끊고 서늘한 신스 → 엔딩 짠한 피아노. SFX: 예식장 웅성거림, 큐시트 넘기는 소리, 카톡 알림음, 골프공 타격음

---

## 3. 산출물 및 저장 위치
1. `outputs/2026-12-16-ep9/shorts_09_dad_wedding_ex.mp4` (9:16, 53~58초, **24MB 이하**)
2. `outputs/2026-12-16-ep9/shorts_09_dad_wedding_ex_check.png` (타이틀·자막·웹툰 작화 확인 캡처)
3. `outputs/2026-12-16-ep9/README.md` (총 컷 수, 러닝타임, 속도/무음 설정, 업로드용 제목·해시태그 포함)
   - 업로드 제목 예: `아빠 재혼식 사회자가 내 전남친이었다 #shorts`
   - 해시태그 예: `#썰만화 #웹툰 #전남친 #재혼 #아빠 #실화썰 #shorts`

---

## 부록 A. 20컷 샷리스트 + 영문 이미지 프롬프트

### 공통 STYLE 블록 (모든 컷 프롬프트 맨 앞에 그대로 붙인다)
```
Korean webtoon illustration, semi-realistic manhwa art, glossy cel shading, clean thin line art, cinematic Korean drama lighting, warm pastel wedding palette, vertical 9:16 portrait composition, full-bleed, no text, no lettering, no speech bubbles, no captions, no watermark, no logo, no signature, no visible logos on clothing.
```

### 공통 CHARACTERS 블록 (등장하는 인물만 골라 붙인다)
```
HER (the narrator): late-20s Korean woman, long straight jet-black hair with bangs, beige midi wedding-guest dress with a small navy cardigan, expressive eyes.
EX (her ex-boyfriend): late-20s Korean man, neat side-parted dark hair, tall slim build, black tuxedo with satin lapels and a black bow tie.
DAD (her father, the groom): late-50s Korean man, neat salt-and-pepper hair, warm tired face, groom's black tuxedo with a white rose boutonniere.
BOW (her current boyfriend): late-20s Korean man, messy soft light-brown hair, open casual blazer over a t-shirt, boyish cheeky grin.
```
※ 스크린골프 장면의 복장: DAD는 `navy golf cap, white polo shirt, dark slacks`, EX는 `light grey golf polo and cap, casual golf wear`.

### 컷별 샷리스트

**cut_01.png — 예식장 입구 도착** (대본: 아빠 재혼식장에 들어섰는데)
```
[STYLE] Wide establishing shot at the entrance lobby of a modern Korean wedding hall: HER standing alone holding a small gift bag, looking up at the hall entrance with an awkward forced smile, marble floor, tall pastel flower arrangements, glass chandelier, blurred guests walking past. Evening wedding lighting, slight low angle.
```

**cut_02.png — 사회자 이름표 클로즈업 + 충격** (단상 위 사회자 이름표에 내 전남친 이름이 적혀 있었다)
```
[STYLE] Close-up over the shoulder of HER: in sharp foreground a small white name card in a brass holder on a wooden podium, the card softly out of focus with only illegible brush strokes; beyond it HER face turned toward the camera, eyes wide, mouth open in disbelief, hand rising to her chest. Blurred ceremony hall in the background.
```

**cut_03.png — 식장 안, 시선이 향하는 곳** (이 년 전에 헤어진 뒤로 연락도 끊고 살았는데)
```
[STYLE] HER standing at the back of a wedding ceremony hall between rows of empty chairs, seen from behind and slightly to the side, head turned toward the far side of the room; rows of guests in soft focus, warm string lights, ceremony floral arch far ahead. Her shoulders stiff.
```

**cut_04.png — 턱시도 차림의 전남친** (식장 한쪽에서 턱시도를 차려입고 큐시트를 보고 있는 전남친)
```
[STYLE] EX in a black tuxedo with a bow tie standing at the side of the ceremony hall, holding a folded cue sheet, head lowered as he reads it, three-quarter shot, one hand adjusting his cuff; bokeh of guests and white flower arrangements behind him, calm professional posture.
```

**cut_05.png — 따지러 가는 투샷** (황당해서 다가가 왜 기어 나왔냐고 따졌더니, 녀석이 뻔뻔하게 웃으며 말한다)
```
[STYLE] Two-shot in the ceremony hall aisle: HER facing EX, leaning in with an accusing pointed finger and a shocked angry expression; EX already smirking shamelessly, one hand in his trouser pocket, unbothered. Side profile framing, guests blurred on both sides, warm light from tall windows.
```

**cut_06.png — 뻔뻔한 미소 클로즈업** (녀석이 뻔뻔하게 웃으며 말한다)
```
[STYLE] Tight close-up of EX smiling shamelessly, eyes half-lidded and amused, cue sheet held loosely against his chest, one eyebrow slightly raised, soft bokeh of the wedding hall behind. Confident and completely unembarrassed.
```

**cut_07.png — 신랑 측 하객 + 맨 앞자리** (신랑 측 하객으로 왔다고. 혼주 따님은 저기 맨 앞자리에 앉으시라고)
```
[STYLE] EX half-turned toward the camera, one palm open and gesturing gracefully toward the empty front row of chairs with a reserved ribbon, other hand pressed to his chest in a mock-formal bow; HER at the edge of frame looking at him in flat disbelief. Ceremony hall, front row seating visible, warm light.
```

**cut_08.png — 회상: 아빠가 현남친에게 부탁** (알고 보니 아빠가 처음엔 내 현남친한테 사회를 부탁했었다)
```
[STYLE] Warm sepia-toned flashback memory: DAD in a groom's tuxedo handing a folded cue sheet to BOW in a casual blazer at a sofa in a wedding hall waiting room, both smiling politely; slightly faded colors, soft vignette, film grain, like a remembered moment.
```

**cut_09.png — 현남친의 오프닝 드립** (그런데 현남친이 오프닝 멘트로 재혼이니까 원플러스원 드립을 쳐도 되냐며 선을 넘었고)
```
[STYLE] Warm sepia-toned flashback: BOW standing at a microphone stand in the ceremony hall, grinning with both index fingers raised in a cheeky two-for-one gesture, microphone in one hand, one eyebrow up; blurred guests and floral arch behind. Comic timing energy.
NOTE: keep both hands clean and anatomically correct, five fingers each.
```

**cut_10.png — 하객 경악과 아빠의 분노** (원플러스원 드립을 쳐도 되냐며 선을 넘었고)
```
[STYLE] Reaction shot in the ceremony hall: DAD's face going red with fury, jaw clenched, eyes bulging, neck tendons tight; behind him an older female relative covers her mouth in shock and a middle-aged male guest winces; warm hall lighting, guests in rows, comic exaggeration without looking cartoonish.
```

**cut_11.png — 아빠의 밤 통화** (열받은 아빠가 예전부터 예뻐하던 전남친한테)
```
[STYLE] Night interior, DAD out of his tuxedo jacket with the bow tie loosened, standing in a dim living room holding a phone to his ear, expression set and decisive, lamp light from one side, deep shadows, cold blue window light behind him.
```

**cut_12.png — 전남친, 사회를 맡다** (직접 연락해 사회를 맡긴 거였다)
```
[STYLE] EX at the podium in his black tuxedo, holding a microphone, composed and handsome with a professional smile, warm spotlight on him, wedding guests and the floral arch softly out of focus behind, golden ceremony lighting.
```

**cut_13.png — 식 끝, 축의금 정산** (그렇게 식이 끝나고 축의금 정산을 돕는데)
```
[STYLE] After the ceremony: a long table with stacks of white gift envelopes and a ledger, HER seated sorting envelopes, EX standing beside the table doing the same, both mid-motion and deliberately not looking at each other; half-dismantled floral decorations and stacked chairs in the background, late afternoon light through tall windows.
```

**cut_14.png — 어깨동무와 한잔** (아빠가 전남친 어깨를 툭 치며 한잔하자고 하셨다)
```
[STYLE] DAD with his arm slung around EX's shoulder, patting him warmly and laughing, the other hand holding a small glass of soju; EX laughing along, slightly leaning; empty reception hall in warm evening light, a few glasses and bottles on a nearby table; HER small in the background watching with a deadpan expression.
```

**cut_15.png — 밤, 폰 불빛** (혹시 나랑 다시 이어주려는 건가 싶었는데, 그날 밤 전남친한테 카톡이 왔다)
```
[STYLE] Night bedroom: HER lying on her side under a blanket, face lit only by the cold glow of her phone, eyebrows slightly raised, lips parted, a mix of hope and wariness; dark room, faint blue light on the pillow, hand holding the phone just below her chin.
```

**cut_16.png — 폰 화면의 사진** (그날 밤 전남친한테 카톡이 왔다)
```
[STYLE] Over-the-shoulder close-up of HER hands holding a smartphone in a dark bedroom, the screen showing a messenger chat with a small photo attachment: the photo shows two men standing shoulder to shoulder at an indoor screen golf booth; screen glow on her fingers, chat bubbles with no legible text, everything else in shadow.
```

**cut_17.png — 스크린골프 투샷** (스크린골프장에서 아빠랑 나란히 찍은 사진이랑 같이 온 메시지)
```
[STYLE] Bright indoor screen golf booth: DAD in a navy golf cap and white polo standing shoulder to shoulder with EX in light grey golf wear and cap, both grinning wide at the camera, golf clubs leaned against the divider, a large screen showing a fairway behind them, selfie-style framing from slightly above.
```

**cut_18.png — 매주 토요일의 골프** (나랑 헤어지고 이 년 동안 매주 토요일마다 아빠랑 골프 치러 다녔다더라)
```
[STYLE] In the screen golf booth: DAD mid-swing with a driver, form focused and happy, while EX stands behind watching and clapping with a grin; indoor turf mat, bright booth lighting, screen of a green fairway, casual warm atmosphere between them.
```

**cut_19.png — 의리 지키는 남자** (너랑은 끝났어도 형님이랑은 의리 지킨다고)
```
[STYLE] EX in golf wear sitting on a bench in the screen golf booth, leaning back and typing a message on his phone with a satisfied half-smile, his golf glove resting on his knee; DAD blurred in the background mid-practice swing; cool indoor lighting, relaxed confident body language.
```

**cut_20.png — 생일은 기가 막히게 챙기는 아빠** (지금도 아빠는 내 현남친 이름은 까먹으면서 전남친 생일은 기가 막히게 챙기신다)
```
[STYLE] Home living room, evening: DAD at a table cheerfully tying a ribbon on a wrapped birthday gift box beside a small cake with one lit candle, humming happily; in the near foreground HER seen from behind at the edge of frame, head tilted back with a hand over her forehead in exasperation. Warm lamp light, cozy interior.
```

---

## 부록 B. 자막 24줄 (TTS 타임코드 기준, 20컷 위를 흐른다)
| # | 자막 | 강조 |
|---|---|---|
| 1 | 아빠 재혼식장에 들어섰는데, | |
| 2 | 단상 위 사회자 이름표에 | |
| 3 | 내 전남친 이름이 적혀 있었다. | 전남친 이름 |
| 4 | 이 년 전에 헤어진 뒤로 연락도 끊고 살았는데, | |
| 5 | 식장 한쪽에서 턱시도를 차려입고 | 턱시도를 차려입고 |
| 6 | 큐시트를 보고 있는 전남친. | |
| 7 | 황당해서 다가가 왜 기어 나왔냐고 따졌더니, | |
| 8 | 녀석이 뻔뻔하게 웃으며 말한다. | |
| 9 | 신랑 측 하객으로 왔다고. | |
| 10 | 그러면서 혼주 따님은 저기 맨 앞자리에 앉으시라고. | |
| 11 | 알고 보니 아빠가 처음엔 내 현남친한테 사회를 부탁했었다. | |
| 12 | 그런데 현남친이 오프닝 멘트로 재혼이니까 | |
| 13 | 원플러스원 드립을 쳐도 되냐며 선을 넘었고, | 원플러스원 드립 |
| 14 | 열받은 아빠가 예전부터 예뻐하던 전남친한테 | |
| 15 | 직접 연락해 사회를 맡긴 거였다. | |
| 16 | 그렇게 식이 끝나고 축의금 정산을 돕는데, | |
| 17 | 아빠가 전남친 어깨를 툭 치며 한잔하자고 하셨다. | 어깨를 툭 치며 |
| 18 | 혹시 나랑 다시 이어주려는 건가 싶었는데, | |
| 19 | 그날 밤 전남친한테 카톡이 왔다. | |
| 20 | 스크린골프장에서 아빠랑 나란히 찍은 사진이랑 같이 온 메시지. | |
| 21 | 나랑 헤어지고 이 년 동안 매주 토요일마다 아빠랑 골프 치러 다녔다더라. | 매주 토요일마다 |
| 22 | 너랑은 끝났어도 형님이랑은 의리 지킨다고. | 의리 |
| 23 | 지금도 아빠는 내 현남친 이름은 까먹으면서 | |
| 24 | 전남친 생일은 기가 막히게 챙기신다. | 생일은 기가 막히게 |

※ 컷 경계와 자막 경계는 1:1이 아니다. 컷 1~17이 자막 1~21을, 컷 18~20이 자막 21~24를 덮도록 잡되, 최종 배치는 TTS 실측 타임코드에 맞춘다.
