# 하율이의 단어장

책별 영단어를 **홈 책장 → 카드 암기 · 단어장 검색 · 4지선다 퀴즈**로 공부하는 웹앱입니다.
발음기호(IPA)와 예문·해석을 함께 보여 주고, 음성 파형 버튼으로 실제 영어 발음(512단어 오디오 스프라이트)을 바로 들을 수 있어요.
아이의 태블릿(아이패드 · 갤럭시 태블릿)이나 폰 브라우저에서 바로 열 수 있고, 홈 화면에 추가하면 앱처럼 쓸 수 있습니다.

- 배포 주소: https://hayul-vocab.vercel.app (Vercel `alicia-bca3` 팀, GitHub `a56381919-crypto/hayul-vocab`)
- 공부 기록: 기기 브라우저의 `localStorage`에 이름·책별로 저장(`evi.s|<uid>|<bookId>|<word>`, `evi.w|<uid>|<bookId>|<word>`, 북마크 `evi.bm|<uid>|<bookId>|<word>`). 마지막 학습 위치(마지막 책 `evi.lastbook|<uid>`, 필터·셔플 시드·단어 `evi.last|<uid>|<bookId>`)도 `localStorage`에 남아 앱을 완전히 닫았다 열어도 ‘이어하기’로 이어서 공부할 수 있습니다. 화면 상태(탭·검색어·퀴즈 설정 등)는 `sessionStorage`에도 함께 저장됩니다.
- 발음 듣기: 512단어 각각을 **단어 하나짜리 개별 MP3**(모노 24kHz 32kbps, 앞 0.06초·뒤 0.18초 무음 여백 포함)로 만들어 `word-audio.js`(`window.WORD_B64 = { "about": "//OEw...", ... }`, 약 2.3MB)에 base64로 담았습니다. 버튼을 누르면 `<audio id="vocab-audio">`의 `src`만 `data:audio/mpeg;base64,...`로 바꿔 `playbackRate = 0.94`로 재생하고, 파일이 끝나면 `ended` 이벤트로 자연스럽게 멈춥니다. **`currentTime` 시킹·구간 타이머·Range 요청·`AudioContext` 디코딩이 전혀 없어** 아이폰 피클 미니앱·아이패드 사파리·갤럭시 크롬 어디서나 첫 탭부터 같은 소리가 여유 있게 납니다. `data:` 주소가 막히면 Blob 주소로 한 번 더 시도하고, 그래도 안 되면 Web Speech API(`speechSynthesis`)로 대신 읽습니다.
- 기능: 카드 암기(알파벳·모르는/헷갈리는 단어만·북마크만·셔플), 단어장 검색(북마크만), 4지선다 퀴즈(범위: 전체/알파벳/헷갈리는 단어/북마크한 단어, 문제 수 10·25·50문제), 예문·해석 표시.

## 폴더 구성

| 파일 | 내용 |
| --- | --- |
| `index.html` | 화면과 기능 전체 (스타일 + 스크립트 포함) |
| `books.js` | **책(단어장) 데이터 `BOOKS` 배열** — 책을 더하거나 단어를 고칠 때 여기만 수정 |
| `seed-records.js` | 피클 미니앱(하율이의 단어장)에서 공부한 기록 스냅샷 `window.SEED_RECORDS` — 부팅 때 빈 키만 `localStorage`에 1회 병합 |
| `word-audio.js` | 512단어 개별 발음 MP3(base64) 맵 `window.WORD_B64` — `work/words-audio/build_individual.py`로 생성 |
| `manifest.json` | 홈 화면에 추가할 때 쓰는 앱 정보 |
| `assets/` | 감자 캐릭터 PNG 9컷(`p1`~`p9`), 책 표지(`cover-neungyul-elem.jpg`), 앱 아이콘 |

## 지금 들어 있는 책

| id | 제목 | 단어 |
| --- | --- | --- |
| `neungyul-elem-500` | 능률 VOCA 초등 필수 | 512단어 (모두 발음기호 `ipa`, 예문 `ex`·해석 `ex_ko` 포함) |

## 새 책을 추가하는 방법

`books.js`의 `BOOKS` 배열에 객체를 하나 더 넣고 표지 이미지를 `assets/`에 넣은 뒤 GitHub에 push하면, 홈 책장에 새 책 상자가 자동으로 생기고 그 책만의 외움·헷갈림·오답 기록이 따로 저장됩니다. 카드·단어장·퀴즈·알파벳 필터도 그 책의 단어 기준으로 자동으로 바뀝니다.

```js
const BOOKS = [
  {
    id: 'neungyul-elem-500',                 // 고유 아이디(영문·숫자·하이픈) — 저장 키에 쓰임
    title: '능률 VOCA 초등 필수',
    subtitle: '초등 필수 어휘 500 · 512단어',
    cover: 'assets/cover-neungyul-elem.jpg',
    words: [
      { "w": "about", "ipa": "əˈbaʊt", "p": 28, "pos": "전치사·부사", "m": "~에 대하여, 약 ~", "ex": "This book is about animals.", "ex_ko": "이 책은 동물에 관한 것이다." },
      // w: 영어 단어(소문자), ipa: 발음기호(강세 ˈ 포함, 양쪽 / 없이), p: 책 페이지, pos: 품사, m: 한국어 뜻, ex: 영어 예문, ex_ko: 한국어 해석
    ]
  }
];
```

단어 수(제목 아래 "512단어", 진행률 "0 / 512", 책장 진도)는 배열 길이를 읽어 자동으로 바뀝니다.

## 단어 업데이트하는 방법

`books.js`의 해당 책 `words` 배열만 고쳐 GitHub `main`에 push하면 Vercel이 자동으로 새 버전을 배포합니다.
태블릿에서 새로고침하면 최신 단어로 공부할 수 있고, 외운 단어 기록은 이름·책·단어 기준으로 저장되므로 그대로 남습니다.

## 피클 미니앱 학습 기록 반영(시드)

피클 미니앱 `하율이의 단어장`(`cc3e98a3-eb58-42f2-98f6-c6111bfb972c`)에서 공부한 기록을 `seed-records.js`(`window.SEED_RECORDS`)에 내려 저장해 두고, `index.html`이 부팅될 때 `applySeedRecords()`가 `localStorage`에 **한 번만** 병합합니다.

- 새 기기(빈 `localStorage`): 시드의 모든 키(`evi.cur`, `evi.u|…`, `evi.lastbook|…`, `evi.last|…`, `evi.s|…`, `evi.bm|…`, `evi.w|…`)가 그대로 들어가 외움·헷갈림·북마크·이어하기 위치가 바로 복원됩니다.
- 이미 웹앱으로 공부해 둔 기기: 기존 값은 건드리지 않고 **빈 키만** 채웁니다. `evi.last|…`는 `ts`가 더 최신인 쪽을 남깁니다.
- 웹앱을 열어 보기만 해서 생긴 **기록 없는 빈 사용자**(외움·헷갈림·오답·북마크 0개)만 있으면, 시드 사용자로 이어서 보이도록 자동 전환하고 빈 껍데기 사용자 키는 정리합니다.
- `evi.seed_ver`에 시드 `version`을 기록하므로 같은 시드는 다시 실행되지 않습니다(이후 새로 체크한 값이 시드로 덮이지 않음).
- 시드를 새 스냅샷으로 갱신하려면 `work/hayul-vocab-seed/build_seed.py`를 실행해 `seed-records.js`를 다시 만들고 push하면 됩니다(버전이 바뀌면 빈 키만 다시 채움).

## 태블릿 홈 화면에 앱처럼 추가하기

- **아이패드(사파리)**: 주소창의 공유 버튼 → `홈 화면에 추가`
- **갤럭시 태블릿(크롬)**: 오른쪽 위 `⋮` 메뉴 → `홈 화면에 추가`(또는 `앱 설치`)
- **아이폰(사파리)**: 공유 버튼 → `홈 화면에 추가`

추가하면 감자 가방 캐릭터 아이콘과 "하율이의 단어장" 이름으로 앱처럼 열립니다.
