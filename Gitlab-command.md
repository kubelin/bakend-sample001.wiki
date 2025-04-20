[ Git 사용법 정리 - GitLab 기준 ]

📦 Remote 브랜치 로컬로 가져오기
-------------------------------
git fetch origin
git checkout develop

🔍 Git 상태 및 설정 확인
------------------------
# 저장소 상태 확인
git status

# 원격 저장소 정보 확인
git remote -v

# Git 설정 전체 보기
git config --list

# 사용자 정보 확인
git config --global user.name
git config --global user.email

# 현재 브랜치 정보
git branch
git branch --show-current

# 마지막 커밋 로그 확인
git log -1

# 가장 최근 커밋 상세 보기
git show

🚀 GitLab 프로젝트 초기화 및 푸시 순서
-----------------------------------
1. Git 초기화
git init

2. 원격 저장소 연결
git remote add origin http://localhost:18080/it-digial-technology/it-deigital-cicd.git

3. 모든 파일 스테이징
git add .

4. 첫 커밋 생성
git commit -m "Initial commit"

5. 브랜치 이름을 main으로 변경 (필요한 경우)
git branch -M main

6. 원격 저장소로 최초 푸시
git push -u origin main

❗ 에러 발생 시 대처
------------------
# main 브랜치가 없을 경우
git branch -M main

# 원격과 충돌이 발생할 경우
git pull origin main --rebase
git push -u origin main --force

🌿 브랜치 관리
--------------
# 브랜치 생성
git branch [브랜치명]

# 예시
git branch develop
git branch feature/login

# 로컬 브랜치 목록 보기
git branch

# 원격 브랜치 포함 모든 브랜치 보기
git branch -a

# 브랜치와 마지막 커밋 정보 보기
git branch -v

💡 유용한 팁
-------------
- 로컬에 브랜치가 없을 경우, fetch 후 checkout
- git pull --rebase 옵션은 커밋 히스토리를 깔끔하게 유지함
- 브랜치 이름은 일관성 있게: 예) feature/기능, bugfix/버그
- 커밋 메시지는 명확하고 구체적으로 작성할 것

문서 업데이트: 2025-04
작성자: [작성자 이름 또는 팀명]
