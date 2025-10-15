## User story 5: Route
### I. What is it?
#### Định nghĩa: 
Routing là một quy tắc được thiết lập trong ứng dụng để xác định cách hệ thống xử lý một yêu cầu HTTP dựa trên đường dẫn (URL) và phương thức (GET, POST, PUT, DELETE, ...). 
#### Mục đích:
Điều khiển/ định tuyến bộ điều khiển (Controller) thực hiện gửi dữ liệu (Model) ra bộ hiển thị (View).
![Route demo](https://raw.githubusercontent.com/ntpm2004/Myweb/main/demo/route.png)

## II. Code
```php
<?php

use App\Http\Controllers\DiemThiController;
use App\Http\Controllers\StudentController;
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\apiController;

Route::get('/', function () {
    return view('welcome');
});

Route::get('/test', function () {
    return view('test');
});

Route::get('students', [StudentController::class, 'displayStudent']);
```

## User story 6: Controllers(Hàm điều khiển).
### I. Định nghĩa:
Là nơi chứa các hàm dùng để xử lý yêu cầu từ người dùng. Nó nhận request → xử lý (có thể gọi Model để lấy dữ liệu) → trả kết quả (thường là View hoặc JSON) cho trình duyệt. Controller là “cầu nối” giữa dữ liệu (Model) và giao diện (View), giúp tách riêng logic điều khiển khỏi dữ liệu và giao diện để ứng dụng dễ bảo trì.
### II. Code

StudentController.php
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class StudentController extends Controller
{
    public function index()
    {
        $students = [
            ['id' => 1, 'name' => 'Ninh Phương Mai', 'age' => 20],
            ['id' => 2, 'name' => 'Mai Phương Ninh', 'age' => 21]
        ];

        return view('Student', compact('students'));
    }
}
```


## User story 7: View.
### I.Định nghĩa
View trong Laravel là tệp giao diện (HTML/Blade) dùng để hiển thị dữ liệu và nội dung ra màn hình cho người dùng.
### II. Code
Student.blade.php
``` php
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Danh sách sinh viên</title>
</head>
<body>
    <h1>Danh sách sinh viên</h1>
    <ul>
        @foreach($students as $st)
            <li>{{ $st['name'] }} – Tuổi: {{ $st['age'] }}</li>
        @endforeach
    </ul>
</body>
</html>
```

### III. Review
* Student.blade.php
<img width="490" height="225" alt="image" src="https://github.com/user-attachments/assets/d9ae1faa-ff9a-476a-a601-0b9f59101882" />
