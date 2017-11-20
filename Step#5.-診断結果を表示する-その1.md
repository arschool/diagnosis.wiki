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
1. 診断結果を取得（診断結果が何番か）
2. 診断結果ページに移動

では1つずつ見ていきます。
1. 診断結果を取得（診断結果が何番か）
これは、この後で作る`getResult`で計算するようにします。関数`getResult`は、診断結果`result`が取れるように後で作ります。
```
// 診断結果を取得（診断結果が何番か）
let result = getResult();
```

2. 診断結果ページに移動
これは少し難しいので、下記をそのまま書いてください。
```
// ページを移動する
location.href = "result.html?r="+result;
```

全部で下記のようになっていればOKです。
```
let gotoResult = () => {
	// 診断結果を取得（診断結果が何番か）
	let result = getResult(answers);

	// ページを移動する
	location.href = "result.html?r="+result;
};
```

ではこのステップの最後に、診断結果を計算する関数`getResult`を作りましょう。

## getResult // 診断結果を計算する
`getResult`は`gotoResult`でやったように、`計算結果を返します。  
なので、そこまで作ります。
```
let getResult = () => {
	//結果
	let result = 0;

	return result;
}
```
これで、とりあえず常に診断結果が0ですが、関数`getResult`ができました。  
では、回答結果に合わせて診断結果を変えましょう。  

まず回答結果ですが、質問1の答えを変数`q1`に入れましょう。回答結果は下記のようにとれます。  
```
//質問1の回答は下記で取れる。
let q1 = ars.getAnswer(1);
```
`ars.getAnswer()`という関数は、質問番号を引数で渡すと、その回答結果を返してくれます。  

ではその回答結果によって、診断結果を変えましょう・
```
	if(q1 == 0){
		result = 1;
	}
	else if(q1 == 1){
		result = 2;
	}
	else if(q1 == 2){
		result = 3;
	}
```
質問1の選択肢が0の場合は診断結果result=1, 選択肢が1の場合は診断結果result=2,選択肢が2の場合は診断結果result=3 になるようにしました。

```
let getResult = (answers) => {
	//質問1の回答は下記で取れる。
	let q1 = ars.getAnswer(1);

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
