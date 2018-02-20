# DBの一覧
## 管理者テーブル　admins
ID:id int pk/autoIncreament  
ユーザー名：username varchar(255) not null  
暗証番号：password varchar(255) not null    
管理者の名前：name varchar(255) not null  
権限レベル:level int not null default:0   
作成時間:created_at timestamp  
更新時間:updated_at timestamp  
ソフト削除:deleted_at timestamp       

## 留学生テーブル students
ID:id int pk/autoIncreament  
ユーザー名：username varchar(255) not null  
暗証番号：password varchar(255) not null  
Email:email varchar(255) not null  
名前：name varchar(255) not null  
携帯：tel varchar(255) not null  
誕生日：birth date not null  
最高学位：mst_degree_id int not null fk(mst_degrees'id')    
専門：mst_ssub_id varchar(255) not null fk(mst_ssubs'id')  
アピール：message longtext  
作成時間:created_at timestamp  
更新時間:updated_at timestamp  
ソフト削除:deleted_at timestamp  
## 会社テーブル companies  
ID:id int pk/autoIncreament    
ユーザー名：username varchar(255) not null    
暗証番号：password varchar(255) not null    
Email:email varchar(255) not null    
会社名前：name varchar(255) not null  
本社所在地：address longtext  
分野： mst_csub_id int fk(subs'id')  
アピール：message longtext  
給料:money int       
作成時間:created_at timestamp    
更新時間:updated_at timestamp    
ソフト削除:deleted_at timestamp    
## マッチングテーブル　matching  
ID:id int pk/autoIncreament  
留学生番号：student_id int fk(students'id')  not null    
会社番号: company_id int fk(companies'id') not null  
留学生アピール：student_comment longtext    
会社コメント:company_comment longtext    
マッチング結果:mst_result_id int not null fk(results'id')  
作成時間:created_at timestamp      
更新時間:updated_at timestamp      
ソフト削除:deleted_at timestamp  

***
   
## 学位テーブル　mst_degrees  
ID:id int pk/autoIncreament  
学位：name varchar(255) not null  
ソート：rank int  not null      
シード　seeder (rank,degree)   
1 小学  
2 中学  
3 高校    
4 専門学校  
5 大学  
6 修士  
7 博士        
## 分野テーブル mst_csubs  
ID:id int pk/autoIncreament   
分野：name varchar(255) not null  
ソート：rank int not null     
シード　seeder (id,rank,sub)     
1 1 IT    
2 2 経済    
3 3 販売      
4 4 飲食    
5 5 看護    
6 6 運送         
## 結果テーブル mst_results  
ID:id int pk/autoIncreament     
結果：name varchar(255) not null  
ソート：rank int  not null       
シード　seeder (id,rank,result)  
1 1 未読  
2 2 合格  
3 3 未定  
4 4 不合格    
## 専攻テーブル mst_ssubs    
ID:id int pk/autoIncreament     
分野：name varchar(255) not null    
ソート：rank int  not null       
シード　seeder (id,rank,sub)       
1 1 IT      
2 2 経済      
3 3 販売        
4 4 飲食      
5 5 看護      
6 6 運送     





  






