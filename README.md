# 안녕하세요, 제혜린입니다 👋

**Git과 GitHub**로 협업하는 방법을 배우고 있습니다. 같은 파일을 두 사람이 고치면 어떻게 될지 궁금해서 저장소를 두 폴더에 복제해 실습했습니다.

## Git 실습 노트

| 궁금했던 점 | 확인한 방법 |
| --- | --- |
| 다음 커밋에 어떤 줄이 들어갈까? | `git diff --staged`로 추가한 줄과 지운 줄 비교하기 |
| 내 브랜치와 원격 브랜치는 어디서 갈라졌을까? | `git fetch` 후 `git log --oneline --graph --all`로 따라가기 |
| 이미 올린 한 줄을 어떻게 취소할까? | `git revert`로 되돌린 뒤 두 커밋 비교하기 |

> 실습할 때는 `git status`로 현재 브랜치와 변경된 파일부터 확인합니다.

## 기록과 다음 목표

- [x] [Git 멘토링](https://github.com/jelai00/git-mentoring)에서 주차별로 브랜치를 만들고 PR 보내기
- [x] [두 폴더의 커밋 기록](https://github.com/jelai00/git-mentoring/blob/week08-jeh/week08/members/jelai00.md)을 비교하고 같은 줄에서 생긴 충돌 해결하기
- [ ] 처음 쓰는 사람도 따라 할 수 있도록 프로젝트 README에 실행 예시 추가하기
