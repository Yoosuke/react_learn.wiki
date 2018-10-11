## Rendering Elements

* ReactDOMのレンダリングを再更新する場合は、今まで習得した知識ではReactDOM.render()に渡す必要があります。次の例を見て見ましょう。


```
function tick() {
  const element = (
    <div>
      <h1>Hello, world!</h1>
      <h2>It is {new Date().toLocaleTimeString()}.</h2>
    </div>
  );
  ReactDOM.render(element, document.getElementById('root'));
}

setInterval(tick, 1000);
```
* setInterval関数
  * setIntervalは第一引数に与えられた関数を、第二引数の間隔で実行。
  * 第二引数は、ミリ秒単位で記載する

* Date()オブジェクト
  * 日付や時刻を扱うことが可能な、JavaScript の Date インスタンスを生成します。Date オブジェクトは、1970 年 1 月 1 日 (UTC) から始まるミリ秒単位の時刻値を基準としています。
  * [Dateオブジェクトのリファレンス](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Date)

* 必要な更新のみに反応する
  * React DOMは、要素とその子要素を前の要素と比較し、DOMを必要な状態にするために必要なDOM更新のみを適用します。

---
## Components and Props

コンポーネントを使用すると、UIを独立した再利用可能な部分に分割し、各部分について個別に考えることができます。

概念的には、コンポーネントはJavaScript関数のようなものです。 これらは任意の入力（「props（プロパティの略称）」と呼ばれます）を受け入れ、何が画面に表示されるべきかを記述するReact要素を返します。

### Function and Class Components
コンポーネントには、関数とクラスの２種類あります。

#### 関数コンポーネント
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}
```

#### クラスコンポーネント(ES2015)
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
};
```

* 要素はユーザー定義のコンポーネントを表すこともできます。

```
const element = <Welcome name="Sara" />;
```

Reactは、ユーザ定義のコンポーネントを表す要素を見ると、JSX属性を単一のオブジェクトとしてこのコンポーネントに渡します。 このオブジェクトを「小道具(props)」と呼びます。

たとえば、次のコードでは、ページに「Hello、Sara」と表示されます。
```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

const element = <Welcome name="Sara" />;
ReactDOM.render(
  element,
  document.getElementById('root')
);
```
---
* コンポーネントの作成
コンポーネントは、出力の他のコンポーネントを参照できます。 これにより、どのレベルの詳細に対しても同じコンポーネント抽象化を使用できます。 ボタン、フォーム、ダイアログ、画面：Reactアプリケーションでは、すべてがコンポーネントとして一般的に表現されます。

* たとえば、ウェルカムを何度もレンダリングするAppコンポーネントを作成できます。

```
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

function App() {
  return (
    <div>
      <Welcome name="Sara" />
      <Welcome name="Cahal" />
      <Welcome name="Edite" />
    </div>
  );
}

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```
* 通常、新しいReactアプリケーションには、一番上に1つのAppコンポーネントがあります。 しかし、Reactを既存のアプリケーションに統合する場合は、Buttonのような小さなコンポーネントでボトムアップを開始し、徐々にビュー階層の最上位に向かって作業を進めることができます。
---
## Extracting Components

```
import React from 'react';
import ReactDOM from 'react-dom';

function formatDate(date) {
  return date.toLocaleDateString();
}

function Comment(props) {
  return (
    <div className="Comment">
      <div className="UserInfo">
        <img
          className="Avatar"
          src={props.author.avatarUrl}
          alt={props.author.name}
        />
        <div className="UserInfo-name">
          {props.author.name}
        </div>
      </div>
      <div className="Comment-text">{props.text}</div>
      <div className="Comment-date">
        {formatDate(props.date)}
      </div>
    </div>
  );
}

const comment = {
  date: new Date(),
  text: 'I hope you enjoy learning React!',
  author: {
    name: 'Hello Kitty',
    avatarUrl: 'https://placekitten.com/g/64/64',
  },
};
ReactDOM.render(
  <Comment
    date={comment.date}
    text={comment.text}
    author={comment.author}
  />,
  document.getElementById('root')
);


```

* 最初のStep 分割1

```
function Avatar(props) {
  return (
    <img className="Avatar"
      src={props.user.avatarUrl}
      alt={props.user.name}
    />

  );
}
```

* step2

```
function Comment(props) {
  return (
    <div className="Comment">
      <div className="UserInfo">
        <Avatar user={props.author} />
        <div className="UserInfo-name">
          {props.author.name}
        </div>
      </div>
      <div className="Comment-text">
        {props.text}
      </div>
      <div className="Comment-date">
        {formatDate(props.date)}
      </div>
    </div>
  );
}
```

* step3

```
function UserInfo(props) {
  return (
    <div className="UserInfo">
      <Avatar user={props.user} />
      <div className="UserInfo-name">
        {props.user.name}
      </div>
    </div>
  );
}
```

* step4

```
function Comment(props) {
  return (
    <div className="Comment">
      <UserInfo user={props.author} />
      <div className="Comment-text">
        {props.text}
      </div>
      <div className="Comment-date">
        {formatDate(props.date)}
      </div>
    </div>
  );
}
```

* 完成

```
import React from 'react';
import ReactDOM from 'react-dom';

function formatDate(date) {
  return date.toLocaleDateString();
}

function Avatar(props) {
  return (
    <img
      className="Avatar"
      src={props.user.avatarUrl}
      alt={props.user.name}
    />
  );
}

function UserInfo(props) {
  return (
    <div className="UserInfo">
      <Avatar user={props.user} />
      <div className="UserInfo-name">{props.user.name}</div>
    </div>
  );
}

function Comment(props) {
  return (
    <div className="Comment">
      <UserInfo user={props.author} />
      <div className="Comment-text">{props.text}</div>
      <div className="Comment-date">
        {formatDate(props.date)}
      </div>
    </div>
  );
}

const comment = {
  date: new Date(),
  text: 'I hope you enjoy learning React!',
  author: {
    name: 'Hello Kitty',
    avatarUrl: 'https://placekitten.com/g/64/64',
  },
};
ReactDOM.render(
  <Comment
    date={comment.date}
    text={comment.text}
    author={comment.author}
  />,
  document.getElementById('root')
);

```

## Props are Read-Only

* props（プロパティの略）はクラスコンポーネントであれ、関数コンポーネントであれ、渡されるpropsを変更してはならない。

* 例えば、Inputに対して、常に同じ結果をうむ関数定義をピュア関数と呼び、それが正しい作り方

* 対して、Inputに対して、outputが変化する関数の作り方は不純な関数と呼び、そのような運用は、Reactのコンポーネントのpropsではしてはならない。

* しかし、状態は、常に変化するもので、それらを管理するためにStatsを定義する。
