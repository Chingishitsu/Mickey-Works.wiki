外部キーを繋がっている関連テーブルの因数を検索条件として、元テーブルを検索したら、DB方法とEloquent方法二つがあります。以下はEloquent方法を説明しています。  
1. 二つテーブルのリレーションを確認してください。  
2. 検索したいテーブルのモデルの中に、関連テーブルのリレーションメソッドを追加してください。  
以下は例です。    
* // belongsTo リレーション  
public function person()  
{  
  return $this->belongsTo('App\Person');  
}    
* // hasMany リレーション  
public function people()    
{  
  return $this->hasMany('App\Person');    
}  
3. コントローラーの中に以下の様に追加してください。  
* 上に　use App\\[探したいテーブルのモデル] ;を追加。   
* アクションにを以下を追加してください。  
＄変数名= [探したいテーブルのモデル]::whereHas("メソッド名", function($query) {    
$query->where('ファイル名', '演算子','値');  
})->後の処理。    
* もし検索の条件の値は変数の場合は、function($query)のあと、use (＄変数名)を追加してください。 
* 以下は例です。  
$items = Match::whereHas("student", function($query) use ($student_name) {  
            $query->where('name', 'like',"%". $student_name ."%");  
        })->get();  

***
* 今回の管理者のマッチング一覧の検索は以下を使っています。
$items = Match::whereHas("student", function($query) use ($student_name) {  
            $query->where('name', 'like',"%". $student_name ."%");  
        })->whereHas("company", function($query) use ($company_name) {  
            $query->where('name', 'like',"%". $company_name ."%");  
        })->paginate(5);  