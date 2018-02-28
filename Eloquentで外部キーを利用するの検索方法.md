$items = Match::whereHas("student", function($query) use ($student_name) {  
$query->where('name', 'like',"%". $student_name ."%");
})    
外部キーを繋がっている表の因数を検索条件として、元表を検索したら、DB方法とEloquent方法二つがあります。以下はEloquent方法を説明しています。  
* 二つ表のリレーションを確認してください。  
* 検索したい表のモデルの中に、
