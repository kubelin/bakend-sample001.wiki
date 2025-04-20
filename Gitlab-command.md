
# remote의 브랜치를 로컬로 가져오기 
git fetch origin
git checkout develop

# git 상태확인
# git 저장소 상태
git status
# git 원격 저장소 정보
git remote -v
# git 설정 확인
git config --list
# 전역 사용자 확인
git config --global user.name
git config --global user.email
# 현재 브랜치 정보
git branch 
git branch --show-current
# 마지막 커밋 정보
git log -1
# 가장 최근 커밋
git show

# gitlab lifecycle

# initialize git
git init

# add remote origin
git remote add origin http://localhost:18080/it-digial-technology/it-deigital-cicd.git

# add all files to staging
git add .
 
# Create your first commit:
git commit -m "Initial commit"

# 로컬 브랜치와 원격 브랜치 연결 ( 최초 1회 )
git push -u origin main
# -> 로컬에는 main 브랜치가 없어서 에러가 발생할 수도 있다.
# git branch -M main 으로 이름을 변경하자.
git branch -M main
# 그래도 안될 경우는 
# 1. pull로 원격 변경사항 가져오기
# git pull origin main --rebase
# 2. 강제 push
# git push -u origin main --force

# 브랜치 생성
git branch [브랜치명]

# 예시
git branch develop
git branch feature/login

# # 로컬 브랜치 목록
git branch

# 원격 브랜치를 포함한 모든 브랜치 목록
git branch -a

# 마지막 커밋 정보와 함께 보기
git branch -v
