[Tokens Studio For Figma](https://www.figma.com/community/plugin/843461159747178978/tokens-studio-for-figma)  

https://www.figma.com/design/dtXzs5Lylx8OgQJQDLpPAz/Tokens-Studio-for-Figma--Onboarding--korea---Community-?node-id=0-1&p=f&t=nqYDrO3g9NOfEypo-0


### Tokens Studio 와 GitHub Actions
- 디자인 변경 사항을 실시간으로 PR에 반영하여 불필요한 커뮤니케이션 및 변경사항 알림을 받을 수 있다.

### Setting
1. Github 토큰 발급

2. Github와 Figma 연동

3. Push to Local

***

하지만, Android 플랫폼에 맞는 형식이 아니기 때문에 Transform 하는 과정이 필요!
두가지 툴을 보통쓰는데..
1. Token Transformer로 변환하기 (https://github.com/lukasoppermann/design-token-transformer)
2. Style-dictionary (https://amzn.github.io/style-dictionary/#/quick_start)

🧐 **어떤걸 써야할까? **
- 기존 xml이었다면 Style-dictionary를 사용해야하지만, Compose는 코드 형식이기 때문에 Token Transformer로 가능하고 
Token Transformer가 가볍고 더 유연하게 쓸 수 있기 때문에 Token Transformer로 도전.


[***Token Transformer로 변환하기***](https://www.npmjs.com/package/token-transformer)  
-> designTokens.json 파일의 global 키 값을 참조하여 Token Transformer를 사용해 1차 변환을 수행한다.


**Style-Dictionary 세팅하기**
1.npm 설치


**Reference**
https://www.heesoo-log.com/log/tech/token-studio-github-actions