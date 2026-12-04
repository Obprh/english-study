# english-study

Claude와 하는 영어 공부(번역 저장 · 프리토킹 · 표현학습) 설정과 표현 저장소.

- `CLAUDE.md` — 공부 규칙. Claude Code가 이 저장소를 열면 자동으로 읽는다.
- `expressions.md` — 저장된 표현과 복습 일정(라이트너 상자).

## 다른 기기에서 이어가기

### 방법 A: 브라우저/휴대폰 (설치 없음)
1. https://claude.ai/code 접속 (Claude 모바일 앱의 Code 탭도 가능)
2. GitHub 연결 후 이 저장소(`english-study`)를 선택해 새 세션 시작
3. `프리토킹`, `표현학습`, 번역 요청 등을 그대로 입력
4. 끝나면 Claude가 `expressions.md` 변경을 커밋·push한다. 별도 브랜치에 올라갔다고 하면 GitHub에서 `main`으로 병합한다.

### 방법 B: 다른 PC의 Claude Code
```
git clone https://github.com/Obprh/english-study.git ~/.claude/english
```
그리고 `~/.claude/CLAUDE.md`에 한 줄 추가:
```
@~/.claude/english/CLAUDE.md
```
이제 어느 폴더에서 Claude Code를 열어도 같은 규칙과 표현 저장소를 쓴다.
