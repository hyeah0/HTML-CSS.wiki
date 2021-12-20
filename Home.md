git 

1. git 다운하기
2. git 세팅하기 
   1. git Bash 클릭 
   2. 터미널에 
      git config --global user.name"이름"   enter
      git config --global user.email"깃허브 가입 이메일"   enter
      git config --list
   3. 마지막에 username, useremail 확인하기
      
3. 소스코드 올리기
   1. 비쥬얼스튜디오에 뉴 터미널
   2. git init  <처음 프로젝트 올릴때>
   3. git add . <프로젝트 전부 깃허브에 올릴때>
      git add index.html <파일 하나만 올리고 싶을때>
   4. git status <깃에 추가할 수 있는 파일 생략가능>
   5. git commit -m "first commit" <"파일명 ex)최종본, 최종본-수정">
   6. git remote add origin git@~~ <- 연결링크 복사 후 붙여넣기 
   7. git remote -v
   8. git push origin master

★파일 수정시
   1. 비쥬얼스튜디오에 뉴 터미널
   2. git add . <프로젝트 전부 깃허브에 올릴때>
      git add index.html <파일 하나만 올리고 싶을때>
   3. git status <깃에 추가할 수 있는 파일 생략가능>
   4. git commit -m "first commit" <"파일명 ex)최종본, 최종본-수정">
   5. git remote add origin git@~~ <- 연결링크 복사 후 붙여넣기 
   6. git remote -v
   7. git push origin master
   
 
   

