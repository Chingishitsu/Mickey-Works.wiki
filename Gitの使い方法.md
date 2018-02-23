# Gitリポジトリをダンロード又はクローンする。  
①GITリポジトリを保存したいフォルダにGit Bashする。  
②GITリポジトリのウェブページを開く。  
③ページ右側のClone or downloadをクリックする。  
④HTTPSを選び、コピーボタンをクリックする。  
⑤git cloneと　HTTPSのペスト 　というコマンドでリポジトリをクローンする。  

# ローカルリポジトリの情報を更新する　pull
①ローカルリポジトリのルートフォルダにGit Bashする。  
②git pullでGITリポジトリから情報をダンロードができる。  
### 成功した場合
$ git pull  
Already up to date.　　メッセージが現れる。  

### エラーの場合以下のメッセージが提示される。  
$ git pull  
remote: Counting objects: 24, done.  
remote: Compressing objects: 100% (5/5), done.  
remote: Total 24 (delta 19), reused 24 (delta 19), pack-reused 0  
Unpacking objects: 100% (24/24), done.  
From https://github.com/Chingishitsu/Mickey-Works  
   e010d1c..6b221b2  master     -> origin/master  
error: Your local changes to the following files would be overwritten by merge:  
        サイトのページ/管理者/管理画面.html  
Please commit your changes or stash them before you merge.  
Aborting  
Updating e010d1c..6b221b2  

①git add . 又はgit add ファイル名　で更新したファイルをフォローする。  
* git add .　はローカルリポジトリの全てのファイルをフォローする。  
* git add　ファイル名　は指定したファイルをフォローする。  

②git commit　-m　”コメント”　ローカルリポジトリの変更をコミットする。   
* ”コメント”とは毎回commitの説明である、適切に編集しなさい。  
* ”コメント”にissueの後ろの＃ナンバーを加えると、issueから今回のコミット内容を見ることもできる。   

③git pullをも一回執行する。  
### CONFLICT があった場合以下のメッセージが提示される。  

Auto-merging res_list.text  
CONFLICT (content): Merge conflict in templates/test/res_list.text  
Automatic merge failed; fix conflicts and then commit the result.  

①CONFLICT (content): Merge conflict in templates/test/res_list.text に注目する。（後ろにファイル名とパスが提示されている）    
②提示されるファイル名やパスにより、CONFLICTがあったファイルを見つける。  
　
<<<<<<< HEAD  
あまみはるか 17  
きさらぎちはや 16  
ほしいみき 16  
はぎわらゆきほ 17  
きくちまこと 17  
がなはひびき 16　　（GItリポジトリのres_list.text内容はここまで）  
=======　　　　　　（以下はローカルリポジトリの内容）  
あまみはるか 乙女よ大志を抱け  
きさらぎちはや 蒼い鳥  
ほしいみき Relations  
はぎわらゆきほ First Stage  
きくちまこと 自転車  
がなはひびき ｓだｆ  
 />>>>>>> songs    　　

③訂正をしてから、保存。git add する。    
④git commit　-m　”コメント”　ローカルリポジトリの変更をコミットする。     
* ”コメント”とは毎回commitの説明である、適切に編集しなさい。  
* ”コメント”にissueの後ろの＃ナンバーを加えると、issueから今回のコミット内容を見ることもできる。  

⑤もう一回git pull する。  

# ローカルリポジトリの更新情報を送る　push  
①ローカルリポジトリのルートフォルダにGit Bashする。  
②git status でローカルリポジトリの変更を確認する。   
③git add . 又はgit add ファイル名　で更新した情報をフォローする。   
* git add .　はローカルリポジトリの全てのファイルをフォローする。  
* git add　ファイル名　は指定したファイルをフォローする。  

④git commit　-m　”コメント”　ローカルリポジトリの変更をコミットする。   
* ”コメント”とは毎回commitの説明である、適切に編集しなさい。
* ”コメント”にissueの後ろの＃ナンバーを加えると、issueから今回のコミット内容を見ることもできる。   

⑤git push でGItリポジトリに更新した情報を送る。  
### 成功した場合以下のメッセージが見える  
$ git push  
Counting objects: 6, done.  
Delta compression using up to 8 threads.  
Compressing objects: 100% (6/6), done.  
Writing objects: 100% (6/6), 506 bytes | 506.00 KiB/s, done.  
Total 6 (delta 5), reused 0 (delta 0)  
remote: Resolving deltas: 100% (5/5), completed with 5 local objects.  
To https://github.com/hipapa/new.git  
   b7de67c..35efca7  master -> master  

### 失敗した場合は  
⑥git pull でローカリポジトリの情報を更新する。  
⑦git status　コマンドで②番からやり直す。