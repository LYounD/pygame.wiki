# ThiS is pygame TeTris wiki


***
## Index


* 구현한 기능들
1. 기본적인 테트리스
2. 추가기능들

* 코드 설명

* 스크린샷

* 그 외

***
### 1. 기본적인 테트리스

* 게임판을 생성합니다.
* 블록이 무작위로 생성되고 떨어집니다.
* 좌우 방향키로 이동을, 위쪽 방향키로 회전을 스페이스바와 아래쪽 방향키로는 가속이 가능합니다.
* 한줄이 가득 차면 지워집니다.

### 2. 추가기능들
* 게임 시작시에 간단한 안내 화면과 bgm이 출력됩니다.
* 스코어가 추가되어있습니다.
* 다음 블록을 확인 할 수 있습니다.
* 블록이 삭제될 때 시각적 이펙트와 사운드를 추가했습니다.
* 점수가 오를수록 속도가 빨라집니다.
* 특정 점수에 도달시 하위 4줄에 무작위로 블록들이 생성됩니다.
* 특정 점수에 도달시 루시우의 신나는 목소리와 함께 속도가 많이 빨라집니다.
* 게임이 종료되는 경우 특정 사이트(steam)가 실행되며 특정 경로에 특정 파일(steam.exe)이 있을경우 그 파일을 실행합니다.
* 특정 점수에서 게임이 종료되면 재실행됩니다.

***

### 코드 설명
![](https://github.com/LYounD/pygame/blob/master/new_tetris/def_define.JPG)
* 기본적인 함수들(블록 생성, 게임 판 생성)의 정의 부분입니다.

![](https://github.com/LYounD/pygame/blob/master/new_tetris/base.JPG)
* 게임의 기본틀을 실행시키는 코드입니다.

![](https://github.com/LYounD/pygame/blob/master/new_tetris/map_block.JPG)
* 기본적 진행상황에 대한 코드입니다.

![](https://github.com/LYounD/pygame/blob/master/new_tetris/define_input.JPG)
* 입력에 대한 반응을 정해둔 코드입니다.

![](https://github.com/LYounD/pygame/blob/master/new_tetris/effection.JPG)
* 각종 효과들을 정의해둔 코드입니다.

***

### 스크린 샷
![](https://github.com/LYounD/pygame/blob/master/new_tetris/start.JPG)
* (안내화면이 지나간 후) 기본 게임 시작 화면입니다.

![](https://github.com/LYounD/pygame/blob/master/new_tetris/deletion_and_effection.JPG)
* 효과 실행 및 삭제가 이뤄지는 화면입니다.

![](https://github.com/LYounD/pygame/blob/master/new_tetris/effected.JPG)
* 특정 코드(방해)가 발동된 화면입니다.

![](https://github.com/LYounD/pygame/blob/master/new_tetris/execute.JPG)
* 종료시 프로그램 및 링크 실행 화면입니다.

***

### 그 외

* 해당 코드는 https://github.com/gusalsdmlwlq/SE-2017/ 에서 포킹 후 수정했습니다.
