쉘은 무한루프로 프롬프트 입력과 출력을 하는 프로그램이다. 출력은 printf로 쉘이름과 현재 경로를 출력한다.
Makefile은 main.c를 기준으로 진행되며 명령어입력시 parser.c, symbol.c에서 분석 후 execute.c와 command.c, redirect.c를 실행한다.