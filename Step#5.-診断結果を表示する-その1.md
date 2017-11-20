質問は本当は何問かあると思いますが、とりあえず、まずは**1問答えたら診断する**ようにします。  
後で質問を増やします。

# js/
## selectAnswer // 質問に答えたときの処理
質問に答えたときは、`selectAnswer`が呼ばれますので、関数を作成しましょう。`selectAnswer`は引数が2つあります。  
1. qnum 答えた質問番号（何問目か）
例えば、1問目で回答2を選んだ場合は、`qnum = 1` です。
```
let selectAnswer = (qnum) => {
};
```
今は、質問1を答えたら診断結果に行くので、診断結果にいく関数`gotoResult`を呼びます。  
(`gotoResult`はこの後で作ります)
```
let selectAnswer = (qnum) => {
	// 診断結果に行く
	gotoResult();
};
```

では続いて、`gotoResult`を作りましょう。

## gotoResult // 診断結果ページへ移動する処理
`gotoResult`は引数はありません。下記のように、今まで同様作成します。
```
let gotoResult = () => {
};
```
`gotoResult`でやることは3つです。
1. 今まで答えた回答を取得
2. 診断結果を取得（診断結果が何番か）
3. 診断結果ページに移動

1. 今まで答えた回答を取得
これは、`ars.getAnswers()`を呼ぶと取得できます。  
戻ってきた値を、変数`answers`に入れましょう。  
```
// 今まで答えた回答を取得
let answers = ars.getAnswers();
```

2. 診断結果を取得（診断結果が何番か）
これは、この後で作る`getResult`で計算するようにします。関数`getResult`に、変数`answers`を渡すと、診断結果`result`が取れるようにしましょう。
```
// 診断結果を取得（診断結果が何番か）
let result = getResult(answers);
```

3. 診断結果ページに移動
これは少し難しいので、下記をそのまま書いてください。
```
// ページを移動する
location.href = "result.html?r="+result;
```

全部で下記のようになっていればOKです。
```
let gotoResult = () => {
	// 今まで答えた回答を取得
	let answers = ars.getAnswers();

	// 診断結果を取得（診断結果が何番か）
	let result = getResult(answers);

	// ページを移動する
	location.href = "result.html?r="+result;
};
```

ではこのステップの最後に、診断結果を計算する関数`getResult`を作りましょう。

## getResult // 診断結果を計算する
`getResult`は`gotoResult`でやったように、`answers`を引数として、計算結果を返します。  
なので、そこまで作ります。
```
let getResult = (answers) => {
	//質問1の回答は下記で取れる。
	let q1 = answers.q1;

	//結果
	let result = 0;

	if(q1 == 0){
		result = 1;
	}
	else if(q1 == 1){
		result = 2;
	}
	else if(q1 == 2){
		result = 3;
	}
	
	return result;
}
```
