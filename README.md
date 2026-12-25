# SODA-Lehrwerk-AUDIO

SODA Lehrwerk 교재의 과 음성(MP3)을 보관하는 저장소입니다. 과 화면, 원고, 음성을 자르는 도구는 [SODA-Lehrwerk](https://github.com/SophiaDeutschAkademie/SODA-Lehrwerk)에 있습니다.

GitHub Pages 사이트 하나는 1 GB를 넘을 수 없어서 2026.12.25에 음성 보관 장소를 나눴습니다. 교재 음성은 전부 여기에 있고, 새로 만드는 교재 음성도 여기에 넣습니다.

| 폴더 | 교재 | 음성(2026.12.25) |
|---|---|---|
| `erwachsene/` | 성인 독일어(basis), 대학생 독일어(studium), 직장인 독일어(beruf)의 120화면 | MP3 15,700개, 361 MB |
| `jugend/` | 청소년 독일어의 66화면 | MP3 5,051개, 110 MB |

- 폴더는 `교재/단계/과/` 순서입니다. 예) `erwachsene/b-b2-1/3/`은 직장인 독일어 B2.1의 3과입니다. 성인 교재는 단계 이름 앞의 `s-`가 대학생, `b-`가 직장인이고 아무것도 없으면 성인 독일어입니다.
- 파일 하나가 화면의 한 줄입니다. 이름은 말하는 사람의 머리글자와 번호입니다. 예) `n01.mp3`, `do09.mp3`. 어느 줄인지는 SODA-Lehrwerk의 `erwachsene/tools/audio/`와 `jugend/tools/audio/`에 있는 이름표(JSON)에 적혀 있습니다.
- 웹 주소는 `https://sophiadeutschakademie.github.io/SODA-Lehrwerk-AUDIO/` 뒤에 폴더와 파일 이름을 붙입니다. 과 화면은 `data-audio`에 적힌 이 주소에서 음성을 듣습니다. 저장소 이름이나 폴더 이름을 바꾸면 교재의 소리가 나지 않습니다.

## 음성을 더하거나 바꿀 때

파일을 손으로 넣지 않고 SODA-Lehrwerk의 도구로 넣습니다.

1. 두 저장소를 같은 폴더에 나란히 받습니다. 이 저장소의 폴더 이름은 `soda-lehrwerk-audio`로 합니다. 다른 곳에 받았으면 환경 변수 `SODA_AUDIO`에 그 폴더를 적습니다.
2. SODA-Lehrwerk에서 `python3 erwachsene/tools/lektion.py cut 폴더`(청소년 교재는 `jugend/tools/lektion.py`)를 실행하면 자른 음성이 이 저장소에 들어갑니다. 만드는 방법은 SODA-Lehrwerk의 `erwachsene/README.md`에 있습니다.
3. **이 저장소를 먼저 올리고** 주소에서 음성이 열리는 것을 확인한 다음 SODA-Lehrwerk의 과 화면을 올립니다. 반대로 하면 그 사이에 소리가 나지 않습니다.
4. 이미 있는 파일을 바꾸면 듣는 사람의 브라우저에 옛 파일이 10분쯤 남을 수 있습니다.

- 음성을 올리기 전에 저장소 전체 크기가 1 GB 안인지 확인합니다.
- 숨김 파일 `.nojekyll`은 지우지 않습니다. 사이트를 만드는 시간이 줄어듭니다.
- 사이트 설정: Settings → Pages → Source는 `Deploy from a branch`, Branch는 `main` / `/ (root)`입니다.
