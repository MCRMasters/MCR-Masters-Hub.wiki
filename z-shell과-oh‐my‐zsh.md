# zsh란?
Z shell(Zsh)은 Bash와 같이 유닉스 쉘의 일종으로 1990년 처음 개발되었습니다. 주요 특징으로는 다음과 같습니다.
1. 실행 중인 모든 Shell은 명령어의 history를 쉘 끼리 공유합니다.
2. 간단한 설정을 통해 문법 오류를 정정해줍니다. (e.g. gut → git)
3. 다양한 테마를 지원합니다.

## zsh 설치
```bash
sudo apt install -y zsh
```
## shell 기본값을 zsh로 변경
```bash
chsh -s `which zsh`

```
이후, 쉘을 재시작(꼭 재시작해야한다)

## shell변경 확인
```bash
echo $SHELL
```

# oh-my-zsh
Oh My Zsh는 Zsh의 설정을 다루는 플러그인으로 Zsh를 보다 쉽고 편하게 사용하게 해줍니다.

## oh my zsh 설치
```bash
curl -L https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh | sh
```
설치 후에 쉘을 재시작.

## 테마 추천
[powerlevel10k](https://github.com/romkatv/powerlevel10k) 햄버거는 이걸 씁니다. 설정 자유도도 높고 이쁘고 성능도 좋음.

[starship](https://starship.rs/) rust로 짜서 가장 빠르다고 합니다. 

[spaceship](https://spaceship-prompt.sh/) 많이 쓰던데 저는 왜쓰는지 잘 모르겠음.