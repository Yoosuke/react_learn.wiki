 # React Step by Step
[Reactチュートリアル](https://reactjs.org/tutorial/tutorial.html)
[Reactステップバイステップ](https://reactjs.org/docs/hello-world.html)
[JavaScript学び直し](https://developer.mozilla.org/ja/docs/Web/JavaScript/A_re-introduction_to_JavaScript)

## 準備（Mac）
* ```$ rm -rf src ```
* ```$ mkdir src ```
* ```$ atom src/index.js ```

## 準備(Win)
* ```> rmdir/s src```
* ```> mkdir src```


## step1 Hello,World!
#### src/index.js
```
import React from 'react';
import ReactDOM from 'react-dom';

ReactDOM.render(
  <h1>Hello,World!</h1>,
  document.getElementById('root')
);

```
## step2 JSXを使ってnameを渡そう
#### src/index.js

```
import React from 'react';
import ReactDOM from 'react-dom';

const name = 'My name';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);

```
## step3 JavaScriptを使ってJSX内で利用しよう。
#### src/index.js

```
function formatName(user) {
  return user.firstName + '　' + user.lastName;
}

const user = {
  firstName: 'Harper',
  lastName: 'Perez'
};

const element = (
  <h1>
    Hello, {formatName(user)}!
  </h1>
);

ReactDOM.render(
  element,
  document.getElementById('root')
);
```
* 有効なJavaScript式をJSXの{中括弧}の中に入れることができます。
* 上記の例は、formatName(user)関数をelementの中にJSXで記載された中より利用している。

## step4 JavaScriptのifやforなども使える
#### src/index.js
```
function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}
```
* 記載方法

```
import React from 'react';
import ReactDOM from 'react-dom';

function getGreeting(user){
  if(user){
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}

function formatName(user){
  return user.firstName + ` ` + user.lastName;
}

const user = {
  firstName: 'Eichi',
  lastName: 'Shibusawa'
};

const element = (
  <div>
    {getGreeting(user)}
  </div>
);

ReactDOM.render(
  element,
  document.getElementById('root')
);

```

## step5 文字リテラルとして埋め込む方法

```
const element = <img src={user.avatarUrl}></img>;
```

```
import React from 'react';
import ReactDOM from 'react-dom';


const user = {
  avatarUrl: 'https://reactjs.org/granular-dom-updates-c158617ed7cc0eac8f58330e49e48224.gif'
};

const element = <img src={user.avatarUrl}></img>;

ReactDOM.render(
  element,
  document.getElementById('root')
);

```

* デフォルトでは、React DOMはそれらをレンダリングする前にJSXに埋め込まれた値をエスケープします。 したがって、アプリケーションに明示的に記述されていないものを挿入することは絶対にできません。 すべてがレンダリングされる前に文字列に変換されます。 これにより、XSS（クロスサイトスクリプティング）攻撃を防ぐことができます。

---
