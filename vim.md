# vim に関する操作一覧

## ファイル操作

|key|内容|
|:-|:-|
|ZZ	|上書き保存し、viを終了|
|:w	|内容を保存|
|:q!|保存せずに終了|
|:wq|保存終了|

## モード

|key|	内容|
|:-|:-|
|i|	挿入モードへ|
|o|	新しい行を追加し挿入モードへ|
|R|	上書きモードへ|
|v|	ビジュアルモードへ|
|Ctrl + v|矩形選択のビジュアルモードへ|
|ESC|コマンドモードに戻る|
|ctrl + z|	vim を一時停止する|

## コピー＆ペースト

|key|	内容|
|:-|:-|
|yy|	今いる行をコピー (yank)|
|p|	カーソルの場所に、ペースト|
|yy5p|	現在の行をコピーし、下に5行追加する|
|gv	|直前の選択範囲を再選択|  

## 行移動

|key|	内容|
|:-|:-|
|gg|	最初の行|
|88G|	88行目|
|G|	最終行|
|H|	画面上の最初の行 (Home)|
|M|	画面上の中央の行 (Middle)|
|L|	画面上の最後の行 (Last)|

## カーソル移動

|key|	内容|
|:-|:-|
|w	|次の単語 (Word)|
|b	|前の単語|
|f(文字)|	カーソルがある行の(文字)に移動 (Find)|
|F(文字)|	カーソルがある行の(文字)に移動(逆向き)|
|0|	行頭|
|＾|	行頭|
|$	|行末|
|%	|対応する括弧に移動|
|Ctrl + u|	半画面上 (Up)|
|Ctrl + d|	半画面下 (Down)|
|zz|	カーソルが画面中央になるようにスクロール|
|Ctrl + o|	古いカーソル位置に戻る。 (Old)|
|Ctrl + i|	新しいカーソル位置に進む。|

***
# Git に関する操作一覧


## ブランチについて
```
$ git branch --merged [branchname]       # マージ済みブランチの一覧
$ git branch --no-merged                 # マージされていないブランチ一覧
$ git branch -d [branchname]             # マージ済みブランチの削除
$ git branch -D [branchname]             # 強制的なブランチの削除
$ git fetch -p                           # リモートブランチの最新状態を取得（リモートブランチの削除も同期）
$ git for-each-ref refs/remotes --merged # マージ済みリモートブランチの一覧
$ git push --delete                      # リモートブランチの削除
```

#### エラーについて
```
error: Cannot delete branch 'ブランチ名' checked out at '作業パス'
```
チェックアウト中のブランチは削除できません。別のブランチをチェックアウトしてから削除してください。  
```
error: branch 'ブランチ名' not found.
```
指定した名前のブランチがありません

## タグについて

```
$ git tag [TagName]                    # 現在のブランチの最新のコミットに対してtagを作成
$ git tag [TagName] [branch]           # 指定したブランチの最後のコミットに対してtagを作成
$ git tag [TagName] [commit]           # 指定したコミットに対してtagを作成
$ git tag -a [TagName]                 # エディタが表示されメッセージを編集することができる
$ git tag -a [TagName] -m [comment]    # メッセージもコマンド内で付けられる
$ git show [TagName]                   # Tagの情報を表示
$ git tag -d [TagName]                 # Tagを削除
$ git tag                              # Tag一覧の表示

```

### タグの名前の変更

```
$ git tag newTag oldTag 
```
oldTagと同じコミットにnewTagというタグが新しく作る

```
$ git tag -d oldTag      
```
もともと存在したタグを削除する

## コミット整理について

#### git log --graph --oneline でlog の確認(SourceTreeならしなくてもいい)

```
// コマンド
$ git log --graph --oneline

// 選択しているブランチのlog
* 978615a :art: Heroクラス以外にも対応するように引数の変更
* 719e53d :art: enum を アッパーに変更
* b25f593 :art: 入った値の比率が同じ時の処理を追加
* e1efc10 :art: 座標を修正する関数を新規に作成
* d48b32b :bug: バグりそうなコードを修正
* 2f03733 :poop: 各頂点が斜めから入った時の座標修正の追加(#5)
* 997c1a1 :construction: 当たり判定クラスの作成
* 21c8b6e :sparkles: Collision.cpp Collision.h の追加
* 63d8dbc :art: classのメンバ変数を var に変更
* 89966cb :art: .cpp にクラスが書かれているのを .h に移動
* de119d3 当たり判定ファイルの追加

```

#### git rebase -i [CommitNumber] で開始地点を指定

```

// ここでは[de119d3]のコミットを選択しています
// 並び順が逆になっているので注意

pick 89966cb :art: .cpp にクラスが書かれているのを .h に移動
pick 63d8dbc :art: classのメンバ変数を var に変更
pick 21c8b6e :sparkles: Collision.cpp Collision.h の追加
pick 997c1a1 :construction: 当たり判定クラスの作成
pick 2f03733 :poop: 各頂点が斜めから入った時の座標修正の追加(#5)
pick d48b32b :bug: バグりそうなコードを修正
pick e1efc10 :art: 座標を修正する関数を新規に作成
pick b25f593 :art: 入った値の比率が同じ時の処理を追加
pick 719e53d :art: enum を アッパーに変更
pick 978615a :art: Heroクラス以外にも対応するように引数の変更
pick daae723 :pencil: Doxygen コメントの追加

# Rebase de119d3..daae723 onto de119d3 (11 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup <commit> = like "squash", but discard this commit's log message
# x, exec <command> = run command (the rest of the line) using shell
# b, break = stop here (continue rebase later with 'git rebase --continue')

```

**行指定**  

|指定|説明|日本語|
|:-|:-|:-|
|p, pick|use commit|コミットを利用する|
|r, reword|use commit, but edit the commit message|コミットを利用する、でもコミットメッセージを編集|
|e, edit|use commit, but stop for amending|コミットを利用する、でもコミットを修正する（ステージにあるが、git commit されていない状態）|
|s, squash|use commit, but meld into previous commit|コミットを利用する、でも直前のコミットに統合|
|f, fixup|like "squash", but discard this commit's log message|	squashと似ているが、コミットメッセージをを破棄する|
|x, exec|run command (the rest of the line) using shell|この行の末尾に指定したシェルコマンドを実行|
|d, drop|remove commit|	コミットを破棄する|


