JSXとJS ( JavaScript ) の記述部分は分かれて
renderメソッドのreturn内のみ、JSXで記述する必要があります。JSXで記述された要素はブラウザに表示
イベント名={() => { 処理 }}と書くことで、指定したタイミングで処理を実行
ユーザーの動きに合わせて変わる値のことを、Reactではstate
stateは、constructorの中で、オブジェクトとして定義
this.setState({プロパティ名: 変更する値})とすることで、指定されたプロパティに対応するstateの値が変更されます。その結果、「this.state.name」で表示できる値も変更