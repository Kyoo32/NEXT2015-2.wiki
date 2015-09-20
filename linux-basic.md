### 리눅스 명령어 

먼저 자주 사용하는 파일 시스템 조작 명령어이다.<br>
pwd : points working directory<br>
cd : change directory<br>
touch <file> : make file <br>
nano  <file> <br>
mv <file> <directory/filename> : move or modify<br>
rm <file> : remove <br>
Rmdir : remove a directory / rm -rf <br>
cat <file> : show the body of file<br>
ls : list up<br>
-l : long<br>
-al : all long  = ll<br>
<file>|more : show as a page<br>
locate <file> : find where the file is<br>
file <file> : show the information of the file<br>

프로세스 관리 명령어<br>
ps : processes processing<br>
kill :  put signal interrupt <br>

사용자 관리 명령어<br>
sudo : command as manager group<br>
login  : log in<br>
su : command as super user<br>

기타
man : manual of sth<br>
<command> --help : show manual of command<br>

### 리눅스 개발도구

리눅스 개발도구는  vi editor, gcc compiler, make build 도구,  gdb debugger가있다. 각각의 리눅스 개발도구의 필요성을 알기 위해, 프로그램 컴파일과 실행과정을 살펴본다. 
 컴파일이란 프로그램을 컴퓨터가 이해하고 실행할 수 있는 언어로 번역하는 과정이다. 컴파일은 전처리기, 컴파일러,  어셈블러, 링커 순서로 처리된다. 전처리기는 원시코드를 수정한다. 컴파일러는 이 코드를 어셈블리어로 바꾼다. 어셈블러는  다시 이 코드를 relocatable한 이진코드로 수정한다.  마지막으로 링커가 여러 파일을 묶어 실행가능한 상태로 만든다.
 프로그램 실행은 프로그램이 여러 시스템 자원을 쓰며 이루어진다. 대표적으로 cpu와 메모리를 사용한다.  메모리를 낮은 주소 순으로 코드영역, 데이터영역, 힙영역, 스택영역으로 나뉜다. 여러프로세스가 메모리를 목적과 의도에 맞게 골라 쓴다. 이때 가상메모리 기법을 사용하면, 모든 프로세스 각각은 메모리 전부를 쓴다고 착각한다.
 프로그램 컴파일과 실행 과정 중에서, vi editor는 실행될 프로그램 코드를 작성하는 역할을 하고, gcc compiler는 작성된 코드를 컴파일한다. Make build도구는 링킹을 한다. 컴파일 후 오류가 있다면, gdb debugger로 수정을 한다.