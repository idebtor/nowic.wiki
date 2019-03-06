Welcome to Git wiki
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

















_One thing I know, I was blind but now I see. John 9:25_