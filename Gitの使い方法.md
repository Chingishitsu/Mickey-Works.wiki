# Gitリポジトリをダンロード又はクローンする。  
①GITリポジトリを保存したいフォルダにGit Bashする。  
②GITリポジトリのウェブページを開く。  
③ページ右側のClone or downloadをクリックする。  
④HTTP又はSSHの方法から一つを選び、コピーボタンをクリックする。（お勧めはHTTP方法）  
⑤git cloneと　HTTP又はSSHのペスト 　というコマンドでリポジトリをクローンする。  
⑥git pullでGITリポジトリから情報をダンロードができる。  
⑦CONFLICT があった場合　CONFLICT (content): Merge conflict in app/....php　などのメッセージが見える。  
⑧提示されるファイル名やパスにより、CONFLICTがあったファイルを直して、git add する。  
⑨git commit　-m　”コメント”　で変更をコミットする。  
（”コメント”とは毎回commitの説明のようなタグである。適切に編集しなさい。）
# Gitリポジトリを立ち上げる  
①GITリポジトリにしたいフォルダにGit Bashする。  
②git add . で全てのファイルやフォルダをフォローする。  
③git status でフォローしたかどうかという状態を確認する。  
④git push でフォローしたファイルやフォルダをGitリポジトリに送る。  

# Gitリポジトリのにローカルの更新情報を送る　push  
①ローカルリポジトリにGit Bash。  
②git status でローカルリポジトリの変更を確認する。   
③git add . 又はgit add ファイル名　で更新した情報をフォローする。    
④git commit　-m　”コメント”　ローカルリポジトリの変更をコミットする。   
（”コメント”とは毎回commitの説明のようなタグである。適切に編集しなさい。）   
⑤git push でGItリポジトリに更新した情報を送る。  
失敗した場合は  
　* git pull でローカリポジトリの情報を更新する。  
　　共同開発のため、基本的にGITリポジトリに更新した情報を送る前にgit pullは常にやる。  
　　CONFLICT があった場合は必ずチェックする。  
　　CONFLICT (content): Merge conflict in app/....php　などのメッセージが見える。  
　　提示されるパスやファイル名により、ローカルリポジトリの情報を編集する。  
　* ②番git statusからやり直す。