# Git·GitHub 명령 참고서

Git과 GitHub를 처음 쓰면서 정리한 개인 학습 가이드입니다. 변경 기록, 브랜치, 원격 저장소, Pull Request까지 자주 쓰는 명령을 한 곳에서 찾아볼 수 있습니다.

## 자주 쓰는 명령

| 목적 | 명령어 |
| --- | --- |
| 현재 변경 상태 | `git status` |
| 파일 변경 내용 | `git diff` |
| 커밋에 넣을 파일 선택 | `git add <파일>` |
| 변경 기록 저장 | `git commit -m "설명"` |
| 커밋 목록 확인 | `git log --oneline --graph --decorate` |
| 새 브랜치 생성·이동 | `git switch -c <브랜치>` |
| 다른 브랜치 병합 | `git merge <브랜치>` |
| 원격 변경 정보 가져오기 | `git fetch origin` |
| 원격에 브랜치 올리기 | `git push -u origin <브랜치>` |
| 커밋을 되돌리는 새 커밋 만들기 | `git revert <커밋>` |

```mermaid
flowchart LR
    Work[작업 파일 변경] -->|git add| Stage[스테이징]
    Stage -->|git commit| Commit[로컬 커밋]
    Commit -->|git push| Remote[원격 저장소]
    Remote --> PR[Pull Request / 코드 검토]
```

`Git` · `GitHub` · `Markdown`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026-05 (첫 커밋 기준) |
| 형태 | 개인 학습 정리 |

## 주요 내용

| 주제 | 내용 |
| --- | --- |
| Git 기본 | `init`, `add`, `commit`, `log`, `revert` |
| 브랜치 | 생성, 이동, 병합, 충돌이 생기는 경우 |
| GitHub | `clone`, `pull`, `push`, 원격 저장소 연결 |
| 협업 | Fork, Pull Request, `.gitignore` |

Clone, Fork, Pull Request의 차이는 다음과 같이 정리했습니다.

| 개념 | 의미 |
| --- | --- |
| Clone | 저장소를 내 컴퓨터에 복제 |
| Fork | GitHub 계정 아래에 원본과 연결된 별도 저장소 생성 |
| Pull Request | 브랜치의 변경을 원본 저장소에 반영해 달라고 제안하고 검토 |

### 팀원의 이슈를 내 포크에서 고치는 경우

1. `git remote -v`로 `origin`(내 포크)과 팀 원본의 주소를 구분합니다.
2. 팀 원본을 `upstream`으로 추가했다면 `git fetch upstream`으로 최신 브랜치를 가져와 차이를 봅니다.
3. 작업 브랜치에서 수정을 커밋하고 내 포크에 올립니다.
4. Pull Request에서 기준 저장소가 팀 원본인지, 비교 브랜치가 내가 올린 수정인지 확인하고 요청합니다.

이 흐름으로 병합된 수업 실습 사례는 [Dicaf25/2025OSSW PR #4](https://github.com/Dicaf25/2025OSSW/pull/4/files)에서 볼 수 있습니다.

## 참고

- 브랜치 이름은 환경 설정에 따라 `main` 또는 `master`일 수 있습니다.
- 브랜치가 갈라진 뒤의 병합은 서로 다른 파일을 고쳤더라도 항상 fast-forward가 되지는 않습니다.

## 구조

```text
.
├── README.md             명령 참고표
├── LEARNING-NOTES.md     개념 설명과 GitHub 화면 캡처가 담긴 학습 노트
├── docs/learning-notes.md  학습 노트의 이전 README 판
└── images/               학습 노트에 쓴 그림과 캡처
```

[학습 노트 전체](LEARNING-NOTES.md) · [명령어별 실습 저장소](https://github.com/unknownamed/Git-practice) · [커밋 이력 연습장](https://github.com/unknownamed/Git-GitHub-playground) · [Git 공식 문서](https://git-scm.com/docs)
