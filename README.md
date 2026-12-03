# Git·GitHub 명령 참고서

**Git과 GitHub의 기본 흐름을 정리한 개인 학습 가이드입니다.**

파일 변경 기록, 브랜치 작업, 원격 저장소 공유, Pull Request의 연결을 빠르게 찾아볼 수 있도록 구성했습니다.

[명령별 설명과 실습 화면](LEARNING-NOTES.md) · [명령어별 실습](https://github.com/unknownamed/Git-practice) · [Git 공식 문서](https://git-scm.com/docs)

## 기본 작업 흐름

```mermaid
flowchart LR
    Work[작업 파일 변경] -->|git add| Stage[스테이징]
    Stage -->|git commit| Commit[로컬 커밋]
    Commit -->|git push| Remote[원격 저장소]
    Remote --> PR[Pull Request / 코드 검토]
```

## 자주 쓰는 명령어

| 목적 | 명령어 |
| --- | --- |
| 현재 변경 상태 | `git status` |
| 파일 변경 내용 | `git diff` |
| 커밋에 넣을 파일 선택 | `git add <파일>` |
| 변경 기록 저장 | `git commit -m "설명"` |
| 커밋 목록 확인 | `git log --oneline --graph --decorate` |
| 새 브랜치 생성·이동 | `git switch -c <브랜치>` |
| 기존 브랜치 이동 | `git switch <브랜치>` |
| 현재 브랜치에 다른 브랜치 병합 | `git merge <브랜치>` |
| 원격 변경 정보 가져오기 | `git fetch origin` |
| 원격에 브랜치 올리기 | `git push -u origin <브랜치>` |
| 특정 커밋의 변경을 새 커밋으로 되돌리기 | `git revert <커밋>` |

초기 브랜치 이름은 환경 설정에 따라 달라질 수 있습니다. 브랜치가 갈라진 뒤의 병합은 서로 다른 파일을 수정했더라도 항상 fast-forward인 것은 아닙니다.

## Clone · Fork · Pull Request

| 개념 | 의미 |
| --- | --- |
| Clone | 저장소를 내 컴퓨터에 복제 |
| Fork | GitHub 계정 아래에 원본과 연결된 별도 저장소 생성 |
| Pull Request | 브랜치 변경 사항을 원본 저장소에 반영하도록 제안하고 검토 |

## 팀원의 이슈를 내 포크에서 고치는 경우

공동 작업 중인 저장소를 처음 받았을 때는 먼저 `git remote -v`로 어느 주소가 내 포크이고 어느 주소가 팀 원본인지 확인합니다. 내 포크를 복제한 경우 보통 `origin`이 내 저장소입니다. 팀 원본에 `upstream`이라는 이름을 붙였다면, `git fetch upstream`으로 팀의 브랜치 정보를 가져와 현재 작업과 차이를 볼 수 있습니다.

수정은 작업 브랜치에서 커밋하고 그 브랜치를 내 포크에 올립니다. PR에서는 **기준 저장소·브랜치가 팀 원본인지**, **비교 브랜치가 내가 올린 수정인지**를 대조합니다. 이 구분 덕분에 변경을 제안한 사람과 병합을 결정한 사람의 작업이 각각 기록됩니다. 같은 흐름을 사용한 수업 사례에서는 이슈가 요청한 두 변경이 한 PR에 어떻게 담겼는지 볼 수 있습니다. [명령별 학습 기록](LEARNING-NOTES.md) · [수업에서 병합된 실제 PR](https://github.com/Dicaf25/2025OSSW/pull/4/files)

## 함께 보기

- [원본 학습 기록](LEARNING-NOTES.md): 개념 설명, 브랜치·커밋·GitHub 이미지
- [Git-practice](https://github.com/unknownamed/Git-practice): ADD·COMMIT·PUSH·MERGE·RESET·TAG·REVERT 기록
