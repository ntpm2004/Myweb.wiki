## User story 5: Route
### I. What is it?
#### Định nghĩa: 
Routing là một quy tắc được thiết lập trong ứng dụng để xác định cách hệ thống xử lý một yêu cầu HTTP dựa trên đường dẫn (URL) và phương thức (GET, POST, PUT, DELETE, ...). 
#### Mục đích:
Điều khiển/ định tuyến bộ điều khiển (Controller) thực hiện gửi dữ liệu (Model) ra bộ hiển thị (View).
<img width="547" height="330" alt="image" src="https://github.com/user-attachments/assets/ca0accc3-d7ce-4378-9c1b-29c8bbc2d9ec" />
## II. Code
<img width="587" height="158" alt="image" src="https://github.com/user-attachments/assets/036f977c-1ab4-4881-9869-beeed0d0c0fa" />

## User story 6: Controllers(Hàm điều khiển).
### I. Định nghĩa:
Là nơi chứa các hàm dùng để xử lý yêu cầu từ người dùng. Nó nhận request → xử lý (có thể gọi Model để lấy dữ liệu) → trả kết quả (thường là View hoặc JSON) cho trình duyệt. Controller là “cầu nối” giữa dữ liệu (Model) và giao diện (View), giúp tách riêng logic điều khiển khỏi dữ liệu và giao diện để ứng dụng dễ bảo trì.
### II. Code
StudentController.php
```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class DiemThiController extends Controller
{
    public function index()
    {
        $marks = [
            ['student_id' => 1, 'subject' => 'Toán',  'score' => 8],
            ['student_id' => 1, 'subject' => 'Văn',   'score' => 7],
            ['student_id' => 2, 'subject' => 'Toán',  'score' => 9],
            ['student_id' => 3, 'subject' => 'Anh',   'score' => 8],
        ];

        return view('Diemthi', compact('marks'));
    }
}
```

DiemthiController.php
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
Diemthi.blade.php
```php
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Bảng điểm thi</title>
</head>
<body>
    <h1>Bảng điểm thi</h1>
    <table border="1" cellpadding="5">
        <thead>
            <tr>
                <th>Sinh viên</th>
                <th>Môn học</th>
                <th>Điểm</th>
            </tr>
        </thead>
        <tbody>
            @foreach($marks as $mk)
                <tr>
                    <td>{{ $mk['student'] }}</td>
                    <td>{{ $mk['subject'] }}</td>
                    <td>{{ $mk['score'] }}</td>
                </tr>
            @endforeach
        </tbody>
    </table>
</body>
</html>
```
### III. Review
* Student.blade.php
<img width="490" height="225" alt="image" src="https://github.com/user-attachments/assets/d9ae1faa-ff9a-476a-a601-0b9f59101882" />

* Diemthi.blade.php
<img width="429" height="296" alt="image" src="https://github.com/user-attachments/assets/5599aec9-48a2-4884-bc45-4aa1b874966b" />