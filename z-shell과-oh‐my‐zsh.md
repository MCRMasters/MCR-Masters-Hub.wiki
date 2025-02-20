# zsh란?
Z shell(Zsh)은 Bash와 같이 유닉스 쉘의 일종으로 1990년 처음 개발되었습니다. 주요 특징으로는 다음과 같습니다.
1. 실행 중인 모든 Shell은 명령어의 history를 쉘 끼리 공유합니다.
2. 간단한 설정을 통해 문법 오류를 정정해줍니다. (e.g. gut → git)
3. 다양한 테마를 지원합니다.

## zsh 설치
```
sudo apt install -y zsh
```
## shell 기본값을 zsh로 변경
```
chsh -s `which zsh`

```
이후, 쉘을 재시작(꼭 재시작해야한다)

## shell변경 확인
```
echo $SHELL
```