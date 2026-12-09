# Herdr Copy Mode

[English](README.md)

터미널의 이전 출력에서 원하는 줄을 찾아 Vim 키로 복사하세요. 다른 pane에서 작업하다 돌아와도 커서와 선택 영역이 그대로 이어집니다.

![Herdr의 Copy Mode에서 세 줄을 선택해 복사하는 화면](media/demo.gif)

[데모 영상 MP4 다운로드](https://raw.githubusercontent.com/chspower1/herdr-copy-mode/main/media/demo.mp4)

## 설치

에이전트에게 `~/.config/herdr-app/AGENTS.md`를 읽고 [설치 가이드](RECIPE.md)를 적용해 달라고 하세요. 모드와 단축키를 추가한 뒤 개인 레이아웃의 pane 헤더에 모드를 연결합니다.

## 사용법

- `Ctrl+Shift+[`로 들어갑니다. `h` `j` `k` `l`로 이동하고 `/` 또는 `?`로 검색합니다.
- `v`로 문자, `V`로 줄을 선택합니다. `y`는 복사하고 모드를 유지하며, `Enter`는 복사한 뒤 모드를 닫습니다.

[전체 키 목록](mods/copy-mode/README.md) · Linux에서 Herdr app 0.1.21로 검증
