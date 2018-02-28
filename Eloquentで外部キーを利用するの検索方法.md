$items = Match::whereHas("student", function($query) use ($student_name) {  
$query->where('name', 'like',"%". $student_name ."%");
})    
外部キーを繋がっている関テーブルの因数を検索条件として、元表を検索したら、DB方法とEloquent方法二つがあります。以下はEloquent方法を説明しています。  
1. 二つ表のリレーションを確認してください。  
2. 検索したい表のモデルの中に、関連テーブルのリレーションファンクションを追加してください。  
以下は例です。    
// belongsTo リレーション  
public function person()  
{  
  return $this->belongsTo('App\Person');  
}    
// hasMany リレーション  
public function people()    
{  
  return $this->hasMany('App\Person');    
}  
3.  