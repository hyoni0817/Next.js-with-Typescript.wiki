# 목표
Next.js에 Typescript를 같이 사용해서 개발할 수 있는 환경을 구축합니다.

# 설치 방법
1. package.json 생성을 위해 `npm init`을 먼저 해줍니다.
2. react와 react-dom, next를 설치해줍니다.
   단! next는 명령어 실행을 위해 `npm i -g next`로도 설치가 되어있어야합니다.
   ```
   npm i react react-dom next
   ```
3. .gitignore 파일을 생성해서 node_modules 폴더가 github에 올라가지 않도록해줍니다.
   .gitignore에는 아래와 같이 작성해줍니다. 
   ```
   node_modules
   ```
4. `npm i -D typescript`로 typescript도 같이 설치를 해줍니다.
5. 그리고 타입스크립트 형태로 사용하기 위해서 리액트와 노드의 타입 선언을 설치해줍니다. 
   ```
   npm i -D @types/react @types/react-dom @types/node
   ```
# ESLint 설치하기
ESLint는 자바스크립트 문법 중 에러가 있는 곳에 표시를 달아놓는 도구를 의미합니다. 코드를 분석해서 문법적인 오류나 안티 패턴(성능, 디버깅, 유지보수, 가독성 측면에서 부정적인 영향을 줄 수 있어 지양하는 패턴)을 찾아주고 일관된 코드를 작성할 수 있도록 해줍니다. 

이 프로젝트에서도 문법 에러 등을 잡기 위해 ESLint를 사용할 것 입니다. 

## 설치 방법
[이 영상](https://www.youtube.com/watch?v=sH93pQb9bWM)의 2:22~3:56 부분을 참고해서 설치했습니다.    
1. `npm i -D eslint`으로 eslint를 설치해줍니다.   
   에디터에 따라서 따로 플러그인을 설치해줘야 할 수도 있습니다. VSCode는 eslint 플러그인을 따로 설치해줘야 합니다.   
2. 그리고 `.eslintrc.js` 파일 생성을 위해 `npx eslint --init`을 실행시켜줍니다. 
3. 위 명령어를 실행해주면 다음과 같은 질문들이 이어집니다. 저는 해당 질문에 대한 답은 **굵은 글씨**로 된 것들입니다.   
   a. How would you like to use ESLint? **To check syntax, find problems, and enforce code style.**   
   b. What type of modules does your project use? **Javascript modules (import/export)**   
   c. Which framework does your project use? **React**   
   d. Does your project use Typescript? **Yes**   
   e. where does code your run? **browser**   
   f. How would you like to define a style for your projects? **Use a popular style guide**   
   g. Which style guide do you want to follow? **Airbnb**   
   h. What format do you want your config file to be in? **Javascript**   
   i. 아래 플러그인들을 함께 설치할거라면 Yes로 답해줍니다.   
      Would you like to install them now with npm? **Yes**   
      ```
      eslint-plugin-react@^7.27.1 @typescript-eslint/eslint-plugin@latest eslint-config-airbnb@latest eslint@^7.32.0 || ^8.2.0 eslint-plugin-import@^2.25.3 
      eslint-plugin-jsx-a11y@^6.5.1 eslint-plugin-react-hooks@^4.3.0 @typescript-eslint/parser@latest
      ```
4. 3-i단계에서 플러그인이 설치되고나면 package.json의 devDependencies에 플러그인들이 추가됩니다. 그리고 `.eslintrc.js` 파일이 생성됩니다. 
5. 생성된 `.eslintrc.js`에 아래 settings 옵션을 추가해줍니다. 영상에서는 latest로 설정했지만 [동작하지 않는다는 의견](https://blog.kwonmory.com/tip/react-version-not-specified-in-eslint-plugin-react-settings/)도 보아서 detect로 설정했습니다. 
   ```
   ...
   rules: {},
   settings: {
     react: {
       version: 'detect',
     },
   },
   ```    

# Prettier 설치하기
Prettier는 개발자 혹은 팀에서 정한 규칙에 따라 정해진 스타일로 코드를 작성하도록 변환해주는 코드 포맷터입니다. 

이 프로젝트에서도 동일한 스타일로 코드가 작성될 수 있게끔 Prettier를 설치할 것입니다.    
다만, eslint와 함께 사용하기 위한 설정 방법도 추가되어 있습니다.

## 설치 방법
[Prettier 설치 방법 참고 영상](https://www.youtube.com/watch?v=sH93pQb9bWM)도 ESLint 설치 방법에서 참고한 영상과 같은 것으로, 3:57~5:22 부분을 참고했습니다. 
1. `npm i -D prettier`로 prettier를 설치해주세요.   
   VSCode에 prettier를 확장 플러그인을 설치할 수도 있습니다.   
2. `npm i -D eslint-config-prettier`로 `.eslintrc.js`에 추가할 Prettier 플러그인도 추가해줍니다.
   이 플러그인은 Prettier와 충돌할 수 있는 규칙을 해제해줍니다.
   그리고 `.eslintrc.js`의 extends 부분에 prettier를 추가해줍니다.
   ```javascript
   extends: ['plugin:react/recommended', 'airbnb', 'prettier'],
   ```
3. 프로젝트의 root 경로에 `.prettierrc` 파일을 추가해서 적용할 코드 스타일 규칙 옵션을 추가해줍니다.   
   여러 규칙 옵션에 대한 설명은 [이 글](https://heewon26.tistory.com/262)을 참고해주세요.
   ```javascript
   {
     "tabWidth": 2, // 탭 너비
     "printWidth": 120, // 줄 바꿈할 폭 길이
     "singleQuote": true, // 따옴표 사용시, 작은 따옴표로 나타낼지에 대한 설정
     "trailingComma": "es5", // 후행 콤마 사용 방식
     "semi": true, // 세미콜론 사용 여부
     "jsxBracketSameLine": false // JSX의 마지막 `>`를 다음 줄로 내릴지 여부 
   }
   ``` 

# Next.js 실행하기
1. 일단 먼저 root 경로에 pages 폴더를 생성하고 index.tsx 파일을 하나 만들어줍니다.
   그리고 index.tsx 파일 내용에는 아래와 같은 코드가 작성되어집니다. 당장 빨간 밑줄이 뜨는 것은 eslint 에러이므로 코드 실행이 되는데는 지장이 없기에 일단 정상적으로 Next가 실행되는지 체크하기 위해서 무시를 해줍니다. eslint 에러를 없애는 방법은 ESLint 에러 해결하기에서 다룹니다. 
   ```
   import React, { FC } from 'react';

   const Home: FC = () => {
     return <div>Hello, Next.js</div>;
   };

   export default Home;
   ```
2. npm으로 next를 실행하기 위해 pakage.json의 scripts에 아래의 코드를 추가해줍니다.
   ```
   "scripts": {
    ...
    "dev": "next",
    "build": "next build",
    "start": "next start"
   },
   ```
3. npm run dev로 next를 실행해줍니다. 
   실행 과정에서 `tsconfig.json`파일이 없다는 것을 감지하여 `tsconfig.json`파일을 자동으로 생성해줍니다. 
4. 성공적으로 컴파일이 완료되고 나면 http://localhost:3000 으로 접속해서 index.tsx에서 작성한 내용을 확인할 수 있습니다.
5. 그리고 root 경로를 보면 next-env.d.ts 파일과 .next 폴더가 새로 생성된 것을 확인할 수 있는데 .next 폴더는 .gitignore에 추가해서 github에 올라가지 않도록 해줍니다.
   ```
   node_modules
   .next
   ```
   next-env.d.ts 파일은 Next.js 타입을 Typescript 컴파일러가 선택하도록 합니다. 관련 설명은 [공식 문서](https://nextjs.org/docs/basic-features/typescript)를 참고해주세요.

# ESLint 에러 해결하기
바로 위의 index.tsx에서 발생한 ESLint 에러를 해결하는 방법입니다.    
**아래 ESLint 에러를 해결하는 작업은 `.eslintrc.js`의 rules에서 이뤄집니다.**

## Function component is not a function expression. 에러 해결하기
rules에 아래 코드를 추가해줍니다. ([참고한 해결 방법](https://stackoverflow.com/a/69931909/8006592))
```javascript
rules: {
  ...,
  'react/function-component-definition': [
    2,
    {
      namedComponents: 'arrow-function',
      unnamedComponents: 'arrow-function',
    },
  ],
},
```

## Unexpected block statement surrounding arrow body; move the returned value immediately after the `=>`. 에러 해결하기
rules에 아래 코드를 추가해줍니다. ([참고한 해결 방법](https://eslint.org/docs/rules/arrow-body-style))
```javascript
rules: {
  ...,
  "arrow-body-style": ["error", "always"],
}
```
   
## JSX not allowed in files with extension '.tsx' 에러 해결하기
rules에 아래 코드를 추가해줍니다. ([참고한 해결 방법](https://stackoverflow.com/questions/43031126/jsx-not-allowed-in-files-with-extension-js-with-eslint-config-airbnb))
```javascript
rules: {
  ...,
  'react/jsx-filename-extension': [1, { extensions: ['.js', '.jsx', '.tsx'] }],
```

# 참고
[타입스크립트 수동 설치 방법](https://github.com/vercel/next.js/tree/canary/examples/with-typescript])   
[ESLint 설명](https://tech.kakao.com/2019/12/05/make-better-use-of-eslint/)   
[ESLint 사용 이유](https://anywaydevlog.tistory.com/10)   
[안티 패턴](https://ui.toast.com/fe-guide/ko_ANTI-PATTERN)   
[eslint내 settings에서 react 버전에 부여한 detect값의 동작 원리](https://github.com/yannickcr/eslint-plugin-react/pull/1978)    
[Prettier](https://www.daleseo.com/js-prettier/)    
[Prettier에서 사용되는 값에 대한 설명](https://hj-blog.github.io/frontend/Prettier/)    
[eslint-config-prettier](https://velog.io/@njh7799/Eslint-Prettier-%EC%84%A4%EC%A0%95-%EB%B0%A9%EB%B2%95)     
[next-env.d.ts에 대한 설명](https://stackoverflow.com/questions/61420392/how-do-i-use-the-next-env-d-ts-file-in-next-js)     
[jsx-filename-extension](https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-filename-extension.md)   