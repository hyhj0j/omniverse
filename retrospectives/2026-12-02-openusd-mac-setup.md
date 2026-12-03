# Learn OpenUSD 환경 설정 회고 — Mac (2026-12-02)

## 요약

하루 만에 Mac에서 Learn OpenUSD 강의 공통 환경 설정을 모두 마쳤다. VS Code 문법 하이라이팅, Jupyter 노트북, usdview 실행까지 확인했다. 시간이 가장 많이 든 단계는 usdview 빌드였다. NVIDIA가 Mac용 완성본을 제공하지 않아 소스코드로 직접 빌드해야 했고, 이 과정에서 여러 번 막혔다.

## 설치한 것들

목적이 세 가지였고, 그중 usdview를 위한 설치가 가장 많았다.

| 목적 | 설치한 것 | 역할 |
| --- | --- | --- |
| 강의 노트북 | Git, Git LFS | 강의 저장소와 용량이 큰 자료(이미지, USD 파일) 받기 |
| 강의 노트북 | uv | 강의용 Python 3.12와 라이브러리(usd-core, Jupyter) 자동 설치 |
| .usda 텍스트 보기 | VS Code + USD Language 확장 | .usda 파일 문법 하이라이팅 |
| usdview | Command Line Tools | C++ 컴파일러 |
| usdview | CMake | 빌드 관리 도구 |
| usdview | Xcode 본체 (App Store) | 빌드에 필요했다. 설치 전에는 segmentation fault가 계속 났다. visionOS·iOS 개발에도 필요하다 |
| usdview | OpenUSD 소스코드 | usdview를 만드는 원재료 |
| usdview | Homebrew Python 3.12 + venv(PySide6, PyOpenGL) | 빌드용 Python과 usdview 창·3D 그리기 부품 |

## 실행한 순서

안내받아 실제로 실행한 행동을 순서대로 적었다. 굵게 표시한 단계는 문제가 생겨 다시 한 부분이다.

1. Command Line Tools 설치: `xcode-select --install`
2. 기본 도구 설치: `brew install git git-lfs` → `git lfs install`
3. uv 설치: `curl -LsSf https://astral.sh/uv/install.sh | sh` → 새 터미널에서 `uv --version`으로 확인
4. VS Code 설치 → Extensions(⌘⇧X)에서 Animal Logic의 USD Language 설치
5. 강의 저장소 받기: `git clone https://github.com/NVIDIA-Omniverse/LearnOpenUSD.git`
6. 노트북 빌드와 실행: `uv run sphinx-build -M html docs/ docs/_build/` → `uv run launch_notebooks`
7. 빌드용 환경 만들기: `uv venv --python 3.12 ~/usd-build-venv` → `uv pip install PySide6 PyOpenGL`
8. OpenUSD 소스 받기: `git clone https://github.com/PixarAnimationStudios/OpenUSD` (LearnOpenUSD 폴더 안에 받음)
9. **첫 빌드 시도:** `python OpenUSD/build_scripts/build_usd.py ~/usd` → `NoneType` 에러
10. **원인 확인과 조치:** `cmake --version`으로 CMake가 없는 걸 확인 → `brew install cmake`. 같은 시점에 App Store에서 Xcode를 내려받고 `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` 실행 → `sudo xcodebuild -license accept`로 라이선스 동의
11. **두 번째 빌드:** 같은 명령으로 다시 빌드 → 성공
12. alias 등록: `open ~/.zshrc`로 열어 alias를 추가 → `source ~/.zshrc`
13. **pxr 위치 찾기:** `find ~/usd -type d -name pxr` → 실제 위치 `~/usd/lib/python3.12/site-packages` 확인 → alias의 PYTHONPATH 수정
14. **segfault 원인 확인:** `otool -L ~/usd/lib/python3.12/site-packages/pxr/Tf/_tf.so | grep -i python` → uv의 libpython에 연결된 것 확인
15. **세 번째 빌드:** `brew install python@3.12` → `/opt/homebrew/bin/python3.12 -m venv ~/usd-venv` → `pip install PySide6 PyOpenGL` → 같은 명령으로 다시 빌드
16. alias의 venv 경로를 `~/usd-venv`로 바꾸고 `source ~/.zshrc` → `usdview` 뒤에 파일을 드래그해서 실행 → 창이 뜸

## 막힌 지점과 해결

기억해 둘 만한 문제는 두 가지였고, 둘 다 usdview 빌드와 실행 단계에서 생겼다.

| # | 증상 | 원인 | 해결 |
| --- | --- | --- | --- |
| 1 | 빌드 시 `'NoneType' object has no attribute 'split'` | CMake가 설치되지 않아 버전 확인 명령이 실패했다 | `brew install cmake`. 이 에러는 이걸로 넘어갔다 |
| 2 | `segmentation fault` (`from pxr import Usd`) | 빌드에 uv가 설치한 Python을 써서 Python 엔진이 두 개 겹쳤다. `otool -L`로 확인했다 | Xcode 본체를 설치하고, Homebrew Python 3.12로 venv를 새로 만들어 다시 빌드했다 |

### uv Python 충돌은 왜 생겼고, Homebrew로 왜 해결됐나

한 프로세스 안에 Python 엔진이 두 개 올라가서 생긴 문제였다. Homebrew Python은 엔진을 하나만 쓰기 때문에 해결됐다. 단, 내 환경에서는 Xcode 본체까지 설치한 뒤에야 segfault가 사라졌다.

1. **USD의 Python 부품은 C++로 만든 확장 모듈이다.** `pxr/Tf/_tf.so` 같은 파일이고, 빌드할 때 그 시점의 Python 엔진 라이브러리(`libpython3.12.dylib`)에 연결된다. `otool -L` 결과에서 uv 경로의 libpython이 보인 게 이 연결이다.
2. **uv의 Python은 실행 파일 안에 엔진을 통째로 내장하고 있다(정적 링크).** 그래서 `python`을 실행하는 순간 엔진 1개가 이미 돌고 있다.
3. **`from pxr import Usd`를 하면 `_tf.so`가 libpython3.12.dylib을 추가로 불러온다.** 엔진 2개가 동시에 존재하게 된다. 둘은 같은 Python 3.12지만 각자 따로 상태(메모리, 객체 관리)를 가진다.
4. **한 엔진이 만든 객체를 다른 엔진이 다루려다 메모리 오류가 난다.** 그 결과가 segmentation fault다. 장부를 따로 쓰는 관리자 두 명이 같은 물건을 서로 관리하려는 상황과 비슷하다.
5. **Homebrew Python은 실행 파일이 공유 라이브러리(Python.framework의 libpython)를 불러와서 쓴다(동적 링크).** USD를 이 Python으로 빌드하면 확장 모듈도 같은 libpython에 연결된다. 실행 파일과 USD가 엔진 하나를 함께 쓰므로 충돌이 없다.

강의 노트북은 uv로 계속 써도 된다. pip로 받는 `usd-core`는 특정 libpython에 연결하지 않고, 실행 중인 Python의 엔진을 그대로 빌려 쓰도록 미리 빌드되어 있다. 문제는 uv Python으로 C++ 확장을 직접 빌드할 때만 생긴다.

## 최종 환경 구성

강의용 Python(uv)과 usdview용 Python(Homebrew)을 분리해서 서로 섞이지 않게 했다.

| 항목 | 위치 |
| --- | --- |
| 강의 저장소 | `~/Documents/Omniverse/openUSD/LearnOpenUSD` |
| OpenUSD 소스코드 | `LearnOpenUSD/OpenUSD` (나중에 밖으로 옮길 예정) |
| USD 설치 폴더 | `~/usd` |
| usdview용 venv | `~/usd-venv` (Homebrew Python 3.12) |

`~/.zshrc`에 등록한 alias:

```bash
alias usdview='PYTHONPATH=$HOME/usd/lib/python3.12/site-packages $HOME/usd-venv/bin/python $HOME/usd/bin/usdview'
```

작업 흐름:

1. 노트북에서 코드를 실행한다 (`uv run launch_notebooks`).
2. 결과 .usda 파일을 VS Code에서 텍스트로 본다.
3. 같은 파일을 usdview에서 3D로 본다. 파일을 수정한 뒤에는 ⌘R로 다시 불러온다.

남은 정리: `~/usd-build-venv`와 `~/usd/build` 삭제.

## 배운 점

- **소스 폴더와 설치 폴더는 다르다.** 이름이 같은 `usdview`라도 소스 폴더에 있는 건 실행 파일이 아니다. 빌드는 마지막에 "Success!" 문구가 나와야 끝난 것이다.
- **Mac에서 C++ 빌드에는 CMake와 Xcode 본체가 모두 필요하다.** Command Line Tools만으로는 부족했다. 빌드가 실패하면 `cmake --version`, `xcodebuild -version`으로 도구가 갖춰졌는지부터 확인한다.
- **경로는 추측하지 말고 찾는다.** `find`, `type`, `otool -L`로 실제 위치와 연결 상태를 확인하면 금방 풀렸다.
- **C++ 프로그램을 빌드할 때는 Python 종류도 중요하다.** uv가 설치한 Python은 노트북 실행에는 괜찮지만, 직접 빌드에는 Homebrew나 python.org의 Python을 쓴다.
- **긴 명령어는 통째로 복사해서 붙여넣는다.** alias를 손으로 고치다가 일부가 지워져서 에러가 한 번 더 났다.
- **파일 경로는 드래그로 넣는다.** Finder에서 터미널로 파일을 끌어다 놓으면 전체 경로가 자동으로 입력된다.
