[Tokens Studio For Figma](https://www.figma.com/community/plugin/843461159747178978/tokens-studio-for-figma)  

https://www.figma.com/design/dtXzs5Lylx8OgQJQDLpPAz/Tokens-Studio-for-Figma--Onboarding--korea---Community-?node-id=0-1&p=f&t=nqYDrO3g9NOfEypo-0


### Tokens Studio 와 GitHub Actions
- 디자인 변경 사항을 실시간으로 PR에 반영하여 불필요한 커뮤니케이션 및 변경사항 알림을 받을 수 있다.

### Setting
**1. Github 토큰 발급**
- Setting > Personal Token을 통해 Token을 얻어온다.

**2. Github와 Figma 연동**
- 해당 작업을 하기위해서는 Tokens Studio For Figma Plugin을 사용해야 하므로 가장 아래 버튼을 눌러
플러그인을 설치하고 실행한다.
- 실행하면 아래같은 화면이뜨는데 Empty를 눌러서 파일을 생성해준다.   
<img width="600" alt="스크린샷 2025-04-14 오전 10 45 51" src="https://github.com/user-attachments/assets/1c0cbc4e-74f5-40ef-9625-8610b2f70623" />
   
- Setting에 들어가서 사용하는 Repository와 연동하는 작업이 필요하다.
- Setting > add new sync provider 버튼을 통해 연동하고자 하는 곳 선택 후 토큰을 세팅해준다.

<img width="600" alt="스크린샷 2025-04-14 오전 10 48 00" src="https://github.com/user-attachments/assets/9d40d291-5762-4bc5-b05d-c8bae245679e" />.  

- 토큰 세팅, 사용할 branch, Repository를 설정해주면 된다.
<img width="485" alt="스크린샷 2025-04-14 오전 10 50 27" src="https://github.com/user-attachments/assets/70a93aee-019e-4e64-91f7-e403d0504fde" />   


**3. Push to Local**   

<img width="600" alt="스크린샷 2025-04-14 오전 10 52 26" src="https://github.com/user-attachments/assets/79d3ed4b-608e-4983-b516-3fcd2e61c617" />.   

- 이렇게 변경사항이 생기면 아래 _push to Github_ 버튼에 파란 notify를 확인할 수 있고 바로 레포지토리로 Push 할 수 있게되며 pr도 생성할 수 있다.


***

하지만, Android 플랫폼에 맞는 형식이 아니기 때문에 Transform 하는 과정이 필요!
두가지 툴을 보통쓰는데.. 우리가 쓰는 Figma Plugin 문서에 있는 **style-dictionary**를 사용해보자.
1. Token Transformer로 변환하기 (https://github.com/lukasoppermann/design-token-transformer)
2. Style-dictionary (https://amzn.github.io/style-dictionary/#/quick_start)


### Style-Dictionary 세팅하기
**1. npm 설치**
`npm install --save-dev style-dictionary`
- 해당 코드는 로컬에 설치되고, 로컬에 설치 안할경우 `--save-dev` 제거
- 설치를 완료하면 project에서 node-module과, package.json, package-lock.json파일이 생성된다.

**2. 설정 파일 만들기(style-dictionary.config.js)**  
- 해당 파일은 root에 만들고 생성해두면 style-dictionary 내부에서 config파일을 자동으로 인식해서 읽는다.
- 코드를 확인해보면 변경해야 할 json파일, 변경할 format이 필요하고 저장할 루트를 지정해주면 된다.
```js
const StyleDictionary = require('style-dictionary').default;
const path = require('path');

StyleDictionary.registerFormat({
  name: 'compose/colors',
  format: require('./designFormats/compose-colors'), 
});

module.exports = {
  source: ['designTokens/**/*.json'],
  platforms: {
    compose: {
      buildPath: 'app/src/main/java/com/dhc/dhcandroid/ui/theme/',
      files: [
        {
          destination: 'Color.kt',
          format: 'compose/colors',
        }
      ]
    }
  }
};
```
**3. 받아온 파일 Compose에 맞게 변환하는 스크립트 작성**  
- designFormats > compose-colors.js 파일 생성  
(디렉토리 이름은 아무거나 가능하나 config 파일과 맞춰서 작성 필요)
```js
${dictionary.allTokens
    .map(token => `val ${token.name.replace(/\./g, '_')} = Color(0xFF${token.value.replace('#', '')})`)
    .join('\n')}`
}
```

_Figma에서 추출한 json 파일 예시_
```json
{
  "global": {
    "dhc-pink": {
      "value": "#ffa3a3",
      "type": "color"
    },
    "dch-blue": {
      "value": "#3e85f4",
      "type": "color"
    },
    "dhc-grey": {
      "value": "#b2b2b2",
      "type": "color"
    }
  },
  "$themes": [],
  "$metadata": {
    "tokenSetOrder": [
      "global"
    ]
  }
}
```
**4. 빌드 설정하기**
- npm 설치 시 생성된 package.json 파일을 통해 빌드를 설정한다.
- scripts필드를 추가해주고 build:compose라는 명령어를 통해 해당 파일을 실행할 수 있게 한다.
```json
{
  "devDependencies": {
    "style-dictionary": "^4.3.3"
  },
  "scripts": {
    "build:compose": "style-dictionary build --config style-dictionary.config.js"
  }
}
```
`style-dictionary build` 문서상으로는 간단하게 넣어도 빌드가 되지만..이상하게 config파일을 못찾아서 위 같이 정확하게 명세해준다.

이제 build 명령어를 통해 실행하면
`npm run build:compose `  
<img width="430" alt="스크린샷 2025-04-14 오전 10 43 19" src="https://github.com/user-attachments/assets/e615e275-f1c0-4517-843f-062c9f7e7958" />
데이터가 생성된다.


***
이 과정들을 Github Action을 이용하여 자동화 해보자.



***

**Reference**
https://www.heesoo-log.com/log/tech/token-studio-github-actions