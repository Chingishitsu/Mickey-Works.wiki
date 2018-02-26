# Gitリポジトリをダンロード又はクローンする。  
①GITリポジトリを保存したいフォルダにGit Bashする。  
②GITリポジトリのウェブページを開く。  
③ページ右側のClone or downloadをクリックする。  
④HTTPSを選び、コピーボタンをクリックする。  
⑤git cloneと　HTTPSのペスト 　というコマンドでリポジトリをクローンする。  

# ローカルリポジトリの更新情報をgithubリポジトリに送る　push  
①ローカルリポジトリのルートフォルダにGit Bashする。  
②git status でローカルリポジトリの変更を確認する。   
③git add . 又はgit add ファイル名　で更新した情報をフォローする。   
* git add .　はローカルリポジトリの編集した全てのファイルをフォローする。  
* git add　ファイル名　は指定したファイルをフォローする。  

④git commit　-m　”コメント”　ローカルリポジトリの変更をコミットする。   
* ”コメント”とは毎回commitの説明である、適切に編集しなさい。
* ”コメント”にissueの後ろの＃ナンバー（例：＃１）を加えると、issueから今回のコミット内容を見ることもできる。   

⑤git push でGItリポジトリに更新した情報を送る。  
##  成功した場合以下のメッセージが提示される。  
$ git push  
Counting objects: 6, done.  
Delta compression using up to 8 threads.  
Compressing objects: 100% (6/6), done.  
Writing objects: 100% (6/6), 506 bytes | 506.00 KiB/s, done.  
Total 6 (delta 5), reused 0 (delta 0)  
remote: Resolving deltas: 100% (5/5), completed with 5 local objects.  
To https://github.com/hipapa/new.git  
   b7de67c..35efca7  master -> master  

## 失敗した場合以下のメッセージが提示される。  
$ git push  
To https://github.com/Chingishitsu/Mickey-Works.git  
 ! [rejected]        master -> master (fetch first)  
error: failed to push some refs to 'https://github.com/Chingishitsu/Mickey-Works.git'  
hint: Updates were rejected because the remote contains work that you do  
hint: not have locally. This is usually caused by another repository pushing  
hint: to the same ref. You may want to first integrate the remote changes  
hint: (e.g., 'git pull ...') before pushing again.  
hint: See the 'Note about fast-forwards' in 'git push --help' for details.  
  
以下の操作に従う。  
①git pull でローカリポジトリの情報を更新する。    
 ### CONFLICT があった場合以下のメッセージが提示される。  

Auto-merging res_list.text  
CONFLICT (content): Merge conflict in templates/test/res_list.text  
Automatic merge failed; fix conflicts and then commit the result.  

②CONFLICT (content): Merge conflict in templates/test/res_list.text に注目する。（後ろにファイル名とパスが提示されている）    
③提示されるファイル名やパスにより、CONFLICTがあったファイルを見つける。  
　
<<<<<<< HEAD  
あまみはるか 17  
きさらぎちはや 16  
ほしいみき 16  
はぎわらゆきほ 17  
きくちまこと 17  
がなはひびき 16  
（<<<<<<< HEAD から=======まではGItリポジトリの内容）  
=======　（GItリポジトリとローカルリポジトリの内容分割する記号）  
（=======から>>>>>>>まではローカルリポジトリの内容）  
あまみはるか 乙女よ大志を抱け  
きさらぎちはや 蒼い鳥  
ほしいみき Relations  
はぎわらゆきほ First Stage  
きくちまこと 自転車  
がなはひびき ｓだｆ  
 />>>>>>>     　　

④GItリポジトリまたはローカルリポジトリのどちらかの内容を選ぶ。または、二つの内容を結合し、新たな内容を作ることもできる。  
⑤pushの②番からやり直せば、成功できる。

# ローカルリポジトリの情報を更新する　pull  
①ローカルリポジトリのルートフォルダにGit Bashする。  
②git status でローカルリポジトリの変更状況を確認する。　
### 変更があった場合以下のようなメッセージが提示される。  
$ git status  
On branch master  
Your branch is up to date with 'origin/master'.  
Changes not staged for commit:  
  (use "git add <file>..." to update what will be committed)  
  (use "git checkout -- <file>..." to discard changes in working directory)  

        modified:   laravelapp/database/migrations/2018_02_20_020632_create_mst_degrees_table.php  

no changes added to commit (use "git add" and/or "git commit -a")  
  
①git add . 又はgit add ファイル名　で更新したファイルをフォローする。  
* git add .　はローカルリポジトリの編集した全てのファイルをフォローする。  
* git add　ファイル名　は指定したファイルをフォローする。  

②git commit　-m　”コメント”　ローカルリポジトリの変更をコミットする。   
* ”コメント”とは毎回commitの説明である、適切に編集しなさい。  
* ”コメント”にissueの後ろの＃ナンバー（例：＃１）を加えると、issueから今回のコミット内容を見ることもできる。   

③git push でローカルリポジトリのコミットをgitリポジトリに送る。  
* push の⑤番を参考し、成功までやりなさい。  
  
④git pullでローカルリポジトリを更新する。  
　ローカルリポジトリに変更情報がなければそのままgit pullしても大丈夫だ。  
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
がなはひびき 16  
（<<<<<<< HEAD から=======まではGItリポジトリの内容）  
=======　（GItリポジトリとローカルリポジトリの内容分割する記号）  
（=======から>>>>>>>まではローカルリポジトリの内容）  
あまみはるか 乙女よ大志を抱け  
きさらぎちはや 蒼い鳥  
ほしいみき Relations  
はぎわらゆきほ First Stage  
きくちまこと 自転車  
がなはひびき ｓだｆ  
 />>>>>>>     　　

③GItリポジトリまたはローカルリポジトリのどちらかの内容を選ぶ。または、二つの内容を結合し、新たな内容を作ることもできる。  
④pullの②番からやり直せば、成功できる。
# git エラー発生時の対応
## VI/VIMにに入ってしまった場合  
①enterキーで　アンダーラインコマンドモードからコマンドモードに移動する。  
②i/a/o　でコマンドモードから入力モードに移動する。  
③:wq を入力して、VI/VIMモードから出る。  
## git add した時に出る改行コードのwarning対応  
以下のようにメッセージが提示される。  
$ git add .  
warning: LF will be replaced by CRLF in app/MstCsub.php.  
The file will have its original line endings in your working directory.  
対応  
$ git config --global core.autoCRLF false　コマンドで解消できる。  
