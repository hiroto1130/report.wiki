# std::cout
***
## std::cout の基本のコード?
stdについて簡単にまとめてみました。  
簡単に調べただけなので、指摘等お願いします。

以下は、 std::cout の基本的な書き方です。  

![](https://github.com/hiroto1130/image_preservation/blob/master/std/std%201.png?raw=true)  

## ヘッダについて  

使用するヘッダは
- #include \<iostream\> 入出力関連ヘッダ
- #include \<fstream\>  ファイル入出力関連ヘッダ  

の二種類です。  

## 書き方の違いについて

書き方の違いは以下の通りです。  

|std|C言語|基本？|
|:-|:-|:-|
|cout|console out|printf|
|endl|end of line|\n|

## 意味あいの違いについて

|std|記号|c言語|C++|
|:-|:-|:-|:-|
|出力演算子|<<|左シフト|演算子|
|入力演算子|>>|右シフト|演算子|

*** 
## using namespace を使用したコード

使用例が以下のコードになります。

![](https://github.com/hiroto1130/image_preservation/blob/master/std/std%202.png?raw=true)

using namespace std;
上記のコードで、std 名前空間をデフォルトで参照可能（可視状態）にすることが出来ます。

なので、基本は  
```php
#include <iostream>  
using namespace std;  

```
を使うのが一般的とか、サイトには書いてありました。  
***
## 変数について

変数を表示させたい場合、以下のコードの様に、 << HP << と書く必要があるみたいです。  
なので、「"体力は %d です",HP」と表記させていたのが、「"体力は" << HP << "です"」という風に書かないと駄目？みたいです。  

![](https://github.com/hiroto1130/image_preservation/blob/master/std/std%203.png?raw=true)

***
## 名前空間の汚染について
以下、殴り書きになりますがご了承ください。  
後で、検証Code等を追加するので許して...  
## using namespace stdの注意点  

上のusing namespace std を利用すると名前空間の汚染が発生するそうです。  

より具体的には  

- 多重定義(名前が被った)関数が呼ばれなくなる
- strct 等で作った構造体、クラス、等のユーザー定義型との区別が曖昧になる  

等があげられるみたいです

※分かりやすいようにここにcode追加します。  

## 解決案(暫定的)

これは主に下記の三種類あります。  

1. 出来る限り、ユーザー定義型と被らないようにするために小さい関数内で使用する  
2. ユーザー定義型と被る、もしくは曖昧になる場合、個別に using を使い、コメントを残して説明(補足)をする。  
3. そもそも using namespace std を使用しない  

### １つ目の解決案について  

これは、いたってシンプルで使用する範囲を狭めれば名前空間の汚染が少なくなると言う理論です。  
以下 test code
```php
#include <iostream>

void add(int a,int b)
{
	using namespace std;
	int answer;
	answer = a + b;
    cout << "表示：" << answer << endl;

}

int main()
{
	add(7,9);
	return 0;
}
```
上記の code では add 関数のみに using namespace std を使っています。  
global に宣言しているわけではないので、多少なり名前空間の汚染が減る... と、言う解決案です。

### ２つ目の解決案について

この解決案は、どうしても同じ変数名で使いたい場合の暫定的な解決案です。  
以下 global variable もある、くそ code ですが　test code です。  
```php
#include <iostream>

int cout;

void subtraction(int a,int b)
{
	using ::cout ;
	::cout = a - b;
}

void print()
{
	using std::cout ;

    cout << "表示：" << ::cout ;

}

int main()
{
	subtraction(7,9);
	print();
	return 0;
}
```
上記の code では、std のcout と、global の cout の２種類を using を使って使い分けています。  
code を見てもわかる通り、非常にめんどくさいですし、ややこしいのでオススメしません。

### ３つ目の解決案について

この解決案？は...個人的には一番いいと思います。  
std::cout は確かに冗長ですが、その分、 using namespace std を使った際の名前空間の汚染などの危険が減るので圧倒的に std::cout を使用するのが良いと思います。  



[参考サイト](https://marycore.jp/prog/cpp/de-using-namespace-std/)


***
# std::uniform_int_distribution

## std::uniform_int_distribution の基本code

以下の code が基本的な code になります。  
基本はこれをコピペで大丈夫？かなと思います。  
詳細はこの code の後に記述しています。    

```
#include <random>
#include <iostream>

int main()
{
	std::mt19937 mt{ std::random_device{}() };

	std::uniform_int_distribution<int> dist(1, 100);

	for (int i = 0; i != 10; ++i)
	{
		std::cout << dist(mt) << std::endl;
	}
}
```

## ヘッダについて

std::uniform_int_distribution のヘッダは
```
#include <random>
```
になります。  

## 書き方の違いについて


## 真の乱数について

C言語では srand でやっていましたが C++ では std::random_device で行けるそうです。  
見てわかる通り std::random_device はクラスなのでインスタンス化して使用します。
random_device は見た通り、読んだ通りの意味合いで、乱数を生成する機能です。

## 疑似乱数について

疑似乱数とは、最初乱数（初期シード）から乱数っぽい値を計算してくれるアルゴリズム的なものです。
そして、疑似乱数には...  

- minstd_rand0
- minstd_rand
- mt19937
- mt19937_64
- ranlux24_base
- ranlux48_base
- ranlux24
- ranlux48
- knuth_b
- default_random_engine

これだけの種類があります。  
※種類が多いので調べ次第コメント追加していきます。  
上記のcodeでは mt19937 を使用しています。  
使用方法は  
 std::疑似乱数選択 変数名
です。  
なんか、見たサイト大体これ使ってたのよね...   

## Distributionについて

さて、このまま乱数を引っ張てくると、どうなるのかと言うと...

![](https://github.com/hiroto1130/image_preservation/blob/master/std/std%204.png?raw=true)  

こうなります。はい、乱数ですね(白目) 
とまぁ、いつもは下記のcodeでやってる訳ですが C++ でも出てくる値を指定できるcodeがありました(歓喜)
```
int main(void)
{
        int i,j;

        for (i=1; i<=10; i++) {
                /* 乱数系列の変更 */
                printf("seed:10 %2d回目  ",i);
                srand(10);
                /* 1～100の擬似乱数を10個発生 */
                for (j=0; j<10; j++) {
                        printf("%3d ",rand()%100+1);
                }
                printf("\n");
        }
        return 0;
}
```
値を設定できるcodeの名前は ディストリビューション (Distribution) です!!  
意味は、「 配分、分配 」とかです。  
では実際に使用したコードが以下になります。  
```
std::uniform_int_distribution<int> dist(1, 100);
```
全体図は上記のcodeを参照。 
 
codeの説明として
- std::uniform_int_distribution は乱数を整数で返してくれる distribution です。  
- <int> は好きな整数型を記入してください。  
- dist(1, 100) は 変数名 (乱数として出す最小値 , 乱数として出す最高値) です。
になります。  

※浮動小数点は std::uniform_real_distribution<RealType> です。  







