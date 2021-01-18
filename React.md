JSXとJS ( JavaScript ) の記述部分は分かれて
renderメソッドのreturn内のみ、JSXで記述する必要があります。JSXで記述された要素はブラウザに表示
イベント名={() => { 処理 }}と書くことで、指定したタイミングで処理を実行
ユーザーの動きに合わせて変わる値のことを、Reactではstate
stateは、constructorの中で、オブジェクトとして定義
this.setState({プロパティ名: 変更する値})とすることで、指定されたプロパティに対応するstateの値が変更されます。その結果、「this.state.name」で表示できる値も変更
index.js内で「ReactDOM.render(<App />, ...」と書くことで、App.jsのJSXが、HTMLに変換
JSXにクラス名をつける場合、「className='クラス名'」
propsは、「props名=値」という形で、コンポーネントを呼び出す箇所で渡します。今回は、Languageコンポーネントにnameとimageという2つのpropsを渡しています。
mapメソッドの戻り値はJSXなので、引数であるfruitItemは中括弧{}で囲むことに注意
変数に代入するJSXが複数行の場合、下図のようにJSXを()で
Reactでフォームを作る場合、stateと入力値を紐づける必要
フォームの入力や削除が行われたときに処理を実行するには、onChangeイベントを用います。
