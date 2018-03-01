http://blog.csdn.net/amazingdyd/article/details/78538293
みてください。
* configフォルダを設定した後、必ずguard関連のモデルを以下のように修正してください。    

namespace App;  

// use Illuminate\Database\Eloquent\Model; //注意这里要改变，因为我们用的是Auth的  
use Illuminate\Foundation\Auth\User as Authenticatable;  

class Daili extends Authenticatable //继承从Model改成 Auth这个  
{  
&nbsp;&nbsp;&nbsp;&nbsp;protected $table = 'adds'; //表名  
&nbsp;&nbsp;&nbsp;&nbsp;protected $fillable = ['name','mobile','password'];//例    
&nbsp;&nbsp;&nbsp;&nbsp;protected $hidden = ['password'];//例    
}