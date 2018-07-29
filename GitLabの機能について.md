- Markdownの方言について  
基本的にGitHub Flavored Markdownと同じっぽい？  
https://gitlab.com/help/user/markdown.md

- Board  
「課題」の中にある、Trelloみたいなカンバンツール。  
ここに追加すると即Issueにも追加される。  
TodoとかDoingとかにカードを移動すると、それらのラベルが貼られたり剥がされたりする。  
Closedに移動するとIssueも閉じられる。  
→PGチームについてはTrello使わずにGitLabのBoardだけで完結させるのもアリかも？

- Issueの親子関係  
これができるとBoardと併せて便利なのだけれど、残念ながらIssueの説明部分やコメントでリンクを貼るくらいしかできない模様。  
リンクを貼られた側は、どのIssueから参照されたかわかるようにはなっている。  
Markdownでチェックリストも書ける。(#1 参照)  
つまり、この辺りの機能はGitHubと同程度の模様。(#2 参照)

- Todos  
個人用にチェックリストのようなToDo管理ができるっぽい。  
Issueの右上の方にある「Todoを追加」ボタンを押すと、アカウントアイコンの左にある「Todos」のリストに追加される。  
追加するとボタンが「Mark todo as done」に変わる。
完了させるにはそのボタンをクリックするか、Todosリストから操作する。  
→使いどころがイマイチわからん…  
→`@username` でメンションされても自動的にTodosに追加されるみたいなので(#3 参照)自分からTodosに追加するよりは、ガンガン自動で追加されていくTodosをポチポチDoneにして消化していくイメージか？

- 時間トラッキング  
Issueのコメント記入欄で時間関係のコマンドが打てる。  
`/spend 1h30min` と打てば1時間半作業したことが記録できる。  
`/estimate 3h` だと「見積工数:3時間」という情報を追加できる。  
参考:[GitLabのIssueで作業時間の記録がとても楽だった](http://takuya-1st.hatenablog.jp/entry/2018/05/16/010110)

- その他コマンド  
時間トラッキング以外にも色々コマンドがあるみたい。  
参考:[スラッシュコマンド活用術](https://qiita.com/ijoji/items/9a9cbddd4751eb7cd448)