# Welcome to the elec-circuit-docs wiki!
## github 使い方
githubの概要は以下のページ参照  
[github概要](https://note.com/mg_rry/n/n73deb23d0e74)  
まあ要はサーバ上のデータをGitを使ってローカルにダウンロード(**pull**)したり  
アップロード(**push**)して履歴を残す(**commit**),大人数でコード編集するためのツール。  　　   
今回は簡単なページ作成だけなので別のブランチを作成することなく  
Github上でmainのブランチで編集することを基本とする。  
ローカルで作業したい場合は使い方を教えるので嵯峨に連絡。  
## elec -circuit-docs使い方  
ホームページ自体はマークダウンで作成可能。  
研究室wikiと一緒である。  
書き方不明な場合はwikiまたは検索して調べよ。 
### ディレクトリの構造  
**file**,**img**,**pages**のフォルダと**READ.md**からなる。  
**READ.md**がホームページのトップページ(Home)である。  
**file**フォルダにはspice等の配布fileを入れる。  
**img**フォルダにはホームページ内説明に使用する画像を入れる。  
**pages**はトップページ以下のページを置いている。
### 編集方法  
面倒なので文字ベースで書く。  
1. githubにログイン  
2. **iskrlab/elec-circuit-docs**ディレクトリを開く。
3. 左上のタブ`<>code`を開く
4. 編集したいフォルダ、ファイルを開く
5. 右上のペンマーク`Edit this file`で編集。
6. コミットメッセージを残して` Commit directly to the main branch`のままcommit changes。
### comiitメッセージの書き方
commitは誰が何のファイルを変えたか履歴を残すもの。  
運用を簡単にするためメッセージは以下の形で統一する。  
`作業内容`+`ファイル名orフォルダ名`  
例: `Update READ.md`
#### 作業内容の書き方
* Add：新規ファイルorフォルダ追加
* Update：ファイル修正
* Remove：削除