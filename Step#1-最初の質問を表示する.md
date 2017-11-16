# 修正するファイル
## js/question.js

# initQ() 最初に呼ばれる関数
このアプリでは、最初に`initQ`という関数が呼ばれます。まずこの関数を作りましょう。  
関数は下記のようにします。

```javascript
let initQ = () => {
};
```

この`initQ`がすることは、質問1を表示することです。  
質問1を表示するには、`gotoQ1`という関数を実行します。

```javascript
let initQ = () => {
	// 質問1を表示する
	gotoQ1();
};
```
２行足しました。1つずつ見ていきましょう。
```javascript
// 質問1を表示する
```
これはコメント文といって、処理を分かりやすくするためのものです。実際には処理されません。
JavaScriptでは下記の２パターンあります。
```javascript
// １行コメント

/* 
複数行のコメント
ここにもかけます。
*/
```

そしてもう１行足したのが、質問１を表示する`gotoQ1`関数を実行する書き方です。
```javascript
gotoQ1();
```


# gotoQ1() １問目を表示する関数
1問目の問題を表示する関数は、`gotoQ1`とします。`initQ`と同様に、まず関数を作成しましょう。
```javascript
let gotoQ1 = () => {
};
```

この関数のなかでは、3つの変数を使います。変数を最初に使うときは、`let`をつけます。
### qnum // 質問の番号
```javascript
// 質問の番号（質問1なので、1をセット）
let qnum = 1;
```

### title // 質問の見出し
```javascript
// 質問の見出しを設定する
let title = "（問題文の表示）";
```

### choices // それぞれの選択肢
```javascript
// 選択肢の文章
let choices = [
	"(選択肢1)",
	"(選択肢2)",
	"(選択肢3)"
];
```
### 質問を表示する関数の実行
変数を3つ定義できたら、実際に質問を表示する関数`ars.showTextQ`を実行します。  
`ars.showTextQ`は、引数を3つ取ります。  
順番に、質問番号、質問の見出し、選択肢の文章です。
```javascript
// 質問を表示する関数を実行
ars.showTextQ(qnum, title, choices);
```

ここまでで下記のようになります。

```javascript
let gotoQ1 = () => {
	// 質問の番号（質問1なので、1をセット）
	let qnum = 1;

	// 質問の見出し
	let title = "（問題文の表示）";

	// 選択肢の文章
	let choices = [
		"(選択肢1)",
		"(選択肢2)",
		"(選択肢3)"
	];

	// 質問を表示する関数を実行
	ars.showTextQ(qnum, title, choices);
};
```

画面を表示してみましょう。下記のようになれば成功です。  
<img src="img/diagnosis_step1_last.jpg" style="width:200px;">
<img src="img/diagnosis_step1_last.jpg" width="50%">
<img src="img/diagnosis_step1_last.jpg" width="200">
<img src="https://user-images.githubusercontent.com/2345271/32879297-cbe52dc6-caec-11e7-98bb-57ed38f0b7ed.jpg" width="60">
