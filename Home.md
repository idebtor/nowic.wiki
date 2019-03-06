# Welcome to the nowic wiki!
----------------------------
Nowic Wiki에 오신 여러분을 환영합니다. 

이 곳은 우리가 C++와 DS를 가르치거나 배우면서 경험한 것들을 서로 나눌 수 있는 공간입니다.  강의/수업에서 어려웠던 부분이나, 새롭게 배운 부분이나, 좀 더 잘 정리하여 서로 돕고, 다음 학우들에게도 도움을 주기 위하여 함께 만들어가는 Wiki입니다. Piazza에서도 질의 응답을 하겠지만, 그 중에 좋은 질문이나 정보(link 포함)들을 이곳에 정리하면 좋겠습니다. 우리 학우들을 많이 참여할 수 있게 되기를 바랍니다. 사용하는 언어는 영어도 좋고 한국어도 좋습니다. 

분야를 크게 세 부분으로 나누어 보았습니다. 
1. C++ for C Coders
2. Git
3. Atom
4. Data Structures(DS)

# C++ for C Coders Wiki
-------------------------


---------------------------
# Git Wiki 
-------------------------
## local files을 모두 origin/master와 강제로 동기화(Overwrite)하기

GitHub Descktop은 Git의 일부 중요한 기능만을 발췌하여 쉽게 사용하도록 만든 프로그램입니다. 그러므로, 좀 디테일하고, 다양한 기능을 원한다면, Git 명령어를 사용하여 우리가 필요한 작업들을 할 수 있습니다. 예를 들면, nowic를 clone하여 사용하다보면, 때때로 nowic에서 파일을 고치고, 새로 만들기 하고, 실수로 파일을 삭제하기도 하며, nowic가 원본과 많이 달라질 수 있습니다. 이럴 때, 종종 우리는 local folder를 원본(master/origin)과 복원하고 싶을 때가 있습니다.  물론, nowic folder를 삭제하고, 새로 clone을 할 수도 있지만, 아래와 같은 방법으로 local files들을 모두 동기화 시킬 수 있습니다. 

      __JoyNote__: How do I force `git pull` to overwrite local files?

      - Go to the ~/nowic folder.
      - Open a console and run the following two commands.
      ```
      git fetch --all
      git reset --hard origin/master
      ```
      __Explanation:__ `git fetch` downloads the latest from remote without trying to merge or rebase anything. Then the `git reset` resets the master branch to what you just fetched. The `--hard` option changes all the files in your working tree to match the files in origin/master
      __Causion:__ If you have any local changes, they will be lost. With or without --hard option, any local commits that haven't been pushed will be lost.


## local files중에서 master/origin에 없는 파일들을 삭제하기 
      - Go to the ~/nowic folder.
      - Open a console and run the following command.
      ```
      git clean -f
      ```
      __Explanation:__ To delete all untracked files.
---------------------------
# Git Atom
-------------------------



---------------------------
# Data Structures
-------------------------



_One thing I know, I was blind but now I see. John 9:25_