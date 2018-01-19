# このステップで目指すゴール
診断アプリの質問を増やして、診断結果ももっと増やしましょう。　　
ゴールのイメージはこちらで確認できます。  
[デモページ](https://arschool.github.io/diagnosis/step2/index.html) （スマホで見てください）  

# このステップですること
1. 質問を増やす
1. 診断結果を増やす
1. 質問によって診断結果を出し分ける


# Step#2.1 増やす質問を考える

最初の企画で考えたのと同じように、2問目を何にするか考えましょう。  
質問2は、画像を選択するものにします。選択肢(画像)は4つにしましょう。  
画像を用意しておいてください。  

<br>
<br>

# Step#2.2 質問2を表示する関数を作る

質問2を追加します。

## 事前準備

選択肢に使う画像を、`lesson/img`フォルダにアップロードしましょう。  
この例では、  
situmon1.jpg, situmon2.jpg, situmon3.jpg, situmon4.jpg  
の4つの画像をアップロードします。


## 修正するファイル :  situmon.js
## gotoQ2() を作成

質問2を表示する関数`gotoQ2`を作りましょう。  
gotoQ1とほとんど同じなので、まずはgotoQ1をコピーして貼り付け(ペースト)します。

```javascript
let miseruQ1 = () => {
    // 質問を始めるときは new Situmon(?)する
    // 引数(?)は、質問の番号（質問1なので1をセット）
    let q = new Situmon(1);

    // 質問文
    q.bun('あなたが小学校から塾に通うとします。そのときに乗るとしたら、どの通勤電車に乗りたいですか？');

    // 選択肢が文章の場合はt, 画像の場合はiをセット
    q.syurui('t');

    // 選択肢を追加していく
    q.sentakusi('やっぱり、ぐるぐる回って楽しい山手線！');
    q.sentakusi('まっすぐ東西に伸びる、中野も通る中央線！');
    q.sentakusi('池袋から新宿まで、ぐるっと遠回りの丸ノ内線！');
    q.sentakusi('混んでるけどぐんぐん飛ばす湘南新宿ライン！');

};
```

貼り付けたところから1つずつ修正していきます。  
まずは関数名。miseruQ2に直します。
```javascript
let miseruQ1 = () => {
```
↓
```javascript
let miseruQ2 = () => {
```
2問目なので、`new Situmon()`に1ではなく2をセットしましょう。ついでなのでコメントも修正します。

```javascript
// 引数qnは、質問の番号（質問1なので1をセット）
let q = new Situmon(1);
```
↓
```javascript
// 引数qnは、質問の番号（質問2なので2をセット）
let q = new Situmon(2);
```
質問文を質問2のものに修正します。
```javascript
// 質問文
q.bun('あなたが小学校から塾に通うとします。そのときに乗るとしたら、どの通勤電車に乗りたいですか？');
```
↓
```javascript
// 質問の見出し
q.bun('あなたは電車旅行中です。駅ビルでレストランに入りました。お昼ごはんにどれを食べますか？');
```
今回は画像を選択する質問なので、`q.syurui()`では`t`ではなく`i`を渡します。

```javascript
// 選択肢が文章の場合はt, 画像の場合はiをセット
q.type('t');
```
↓
```javascript
// 選択肢が文章の場合はt, 画像の場合はiをセット
q.type('i');
```
選択肢を追加する `q.sentakusi()` では、今回は画像を選ぶ質問なので、選択肢それぞれの画像のパスを書きます。画像のパスは、それぞれ、アップロードした画像に合わせてください。

```javascript
// 選択肢を追加していく
q.sentakusi('やっぱり、ぐるぐる回って楽しい山手線！');
q.sentakusi('まっすぐ東西に伸びる、中野も通る中央線！');
q.sentakusi('池袋から新宿まで、ぐるっと遠回りの丸ノ内線！');
q.sentakusi('混んでるけどぐんぐん飛ばす湘南新宿ライナー！');
```
↓
```javascript
// 選択肢を追加していく
q.sentakusi('img/situmon1.jpg');
q.sentakusi('img/situmon2.jpg');
q.sentakusi('img/situmon3.jpg');
q.sentakusi('img/situmon4.jpg');
```

`miseruQ2()`全体だと下記のようになります。

```javascript
let miseruQ2 = () => {
    // 質問を始めるときは new Situmon(?)する
    // 引数(?)は、質問の番号（質問2なので2をセット）
    let q = new Situmon(2);

    // 質問文
    q.bun('あなたは電車旅行中です。駅ビルでレストランに入りました。お昼ごはんにどれを食べますか？');

    // 選択肢が文章の場合はt, 画像の場合はiをセット
    q.syurui('i');

    // 選択肢を追加していく
    q.sentakusi('img/situmon1.jpg');
    q.sentakusi('img/situmon2.jpg');
    q.sentakusi('img/situmon3.jpg');
    q.sentakusi('img/situmon4.jpg');

};
```
これで質問2を表示する関数`miseruQ2`は完成ですが、まだ表示されません。次に表示するように変更していきます。

<br>
<br>


# Step#2.3 質問1 → 質問2 → 診断結果となるようにする

2問目が表示されないのは、1問目に答えた後、2問目を表示せずに診断結果に行くようになっているからです。

- 1問目を答えたら2問目を表示
- 2問目を答えたら診断結果を表示

するように変更しましょう。これは、関数`eranda`でやっています。


## selectAnswerを修正

現状は下記のようになっています。qnは答えた質問番号です。
```javascript
let eranda = (bangou) => {
    // 1問目に答えたら
    if(bangou == 1){
        // 診断結果に行く
        miseruSindan();
    }
};
```
質問2に行く場合は、`gotoQ2()`を呼び出します。

- qnが1の場合は、`gotoQ2()`
- qnが2の場合は、`gotoResult()`

になるように変更します。

```javascript
let eranda = (bangou) => {
    // 1問目の回答後は次の質問（2問目）に行く
    if(bangou == 1){
        miseruQ2();
    }
    // 2問目の回答後は診断結果に行く
    else if(bangou == 2){
        miseruSindan();
    }
};
```

これで、質問1に答えたら質問2が表示され、質問2に答えたら診断結果が表示されるようになったはずです。プレビューで試してみましょう。  
(FIXME 画面のキャプチャ)

チェックポイント  
□ 質問1に答えたら質問2に行く  
□ 質問2の質問文が、企画のとおり表示される  
□ 質問2の画像の選択肢が、企画のとおり表示される  
□ 質問2を答えると、診断結果ページが表示される  


<br>
<br>

# Step#2.4 診断の関数を修正する

診断結果を出す関数は下記になっています。

```javascript
let keisan = () => {
    //質問1の回答は、ars.toruKotae(1)で取れる。引数は質問番号。
    let a1 = ars.toruKotae(1);

    let kekka = 0; //結果

    // 質問1の回答によって、結果を変える
    if(a1 == 0) {
        kekka = 2;
    }
    else if(a1 == 1) {
        kekka = 4;
    }
    else if(a1 == 2) {
        kekka = 1;
    }
    else if(a1 == 3) {
        kekka = 3;
    }
    return kekka;
};
```

これでは質問2で何を答えても診断結果が変わらないです。質問2の結果も診断結果に反映させます。

まず質問2の回答を、変数`a2`に入れます。
```javascript
//質問1の回答は、ars.toruKotae(1)で取れる。引数は質問番号。
let a1 = ars.toruKotae(1);
```
↓
```javascript
//質問1の回答は、ars.toruKotae(1)で取れる。引数は質問番号。
let a1 = ars.toruKotae(1);

//質問2の回答は、ars.toruKotae(2)で取れる。
let a2 = ars.toruKotae(2);
```
これで、質問2の回答によっても診断結果を変えられるようになります。  
例えば、質問1が 0、質問2が 1 の場合に診断結果を1にする場合は下記です。
```javascript
if(a1 == 0 && a2 == 1) {
    kekka = 1;
}
```
同様に、質問1が1、質問2が3の場合に診断結果を4にするには下記のように書きます。
```javascript
if(a1 == 1 && a2 == 3) {
    kekka = 4;
}
```
これで、全パターン（a1が0〜3, a2も0〜3）を書いてみましょう。  
それぞれでresult（診断結果）を何にするかは自由です。if文（if, else if）は下記のようになります。

```javascript
let keisan = () => {
    //質問1の回答は、ars.toruKotae(1)で取れる。引数は質問番号。
    let a1 = ars.toruKotae(1);

    //質問2の回答は、ars.toruKotae(2)で取れる。
    let a2 = ars.toruKotae(2);

    let kekka = 0; //結果

    // 質問1, 質問2の回答によって、結果を変える
    if(a1 == 0 && a2 == 0) {
        kekka = 1;
    }
    else if(a1 == 0 && a2 == 1) {
        kekka = 2;
    }
    else if(a1 == 0 && a2 == 2) {
        kekka = 3;
    }
    else if(a1 == 0 && a2 == 3) {
        kekka = 4;
    }
    else if(a1 == 1 && a2 == 0) {
        kekka = 2;
    }
    else if(a1 == 1 && a2 == 1) {
        kekka = 3;
    }
    else if(a1 == 1 && a2 == 2) {
        kekka = 4;
    }
    else if(a1 == 1 && a2 == 3) {
        kekka = 1;
    }
    else if(a1 == 2 && a2 == 0) {
        kekka = 3;
    }
    else if(a1 == 2 && a2 == 1) {
        kekka = 4;
    }
    else if(a1 == 2 && a2 == 2) {
        kekka = 1;
    }
    else if(a1 == 2 && a2 == 3) {
        kekka = 2;
    }
    else if(a1 == 3 && a2 == 0) {
        kekka = 4;
    }
    else if(a1 == 3 && a2 == 1) {
        kekka = 1;
    }
    else if(a1 == 3 && a2 == 2) {
        kekka = 2;
    }
    else if(a1 == 3 && a2 == 3) {
        kekka = 3;
    }

    return kekka;
};
```

<br>
<br>

# Step#2.5 期待通り動くか確かめる

ここまでできたら、質問に答えてみて、回答が期待どおりか試してみましょう。  
期待どおり動けばこのステップは完了です。

チェックポイント  
□ 質問1、質問2で選んだものに合わせて、診断結果が予想どおりのものになる。  
