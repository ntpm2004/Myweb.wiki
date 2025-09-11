# Sprint review
- Review user stories of Sprint on 22 August 2025 OK

## The 2nd Sprint Tasks

### User story 1
php syntax(cú pháp PHP)

```php
$mai = "Mai";
        echo $Mai . "<br>";

        $age = 21;
        if ($age > 18) {    
            echo "Du tuoi bau cu<br>";
        } else {
            echo "Khong du tuoi<br>";
        }

        $a = 4;
        $b = 9;
        $sum = $a + $b;
        echo "sum = $sum<br>";
```
**
**
<img width="319" height="136" alt="image" src="https://github.com/user-attachments/assets/94d611e7-e0fb-49d3-8a7e-d7508875d047" />

## User story 2:Php programmig control
Tập trung vào các cấu trúc điều khiển trong PHP như if-else, switch-case, vòng lặp (for, while, foreach), giúp điều hướng luồng chương trình theo điều kiện và lặp lại công việc.
## User story 3:Methods
Giới thiệu về phương thức (methods) trong PHP, tức là các hàm bên trong class để thực thi hành động cụ thể hoặc trả về dữ liệu, giúp tổ chức code theo hướng đối tượng (OOP).
## User story 4:Php in advanced devolopment
Các kiến thức nâng cao trong phát triển PHP như xử lý lỗi nâng cao, sử dụng namespaces, traits, lập trình hướng sự kiện, tối ưu hiệu năng, bảo mật, và làm việc với framework (như Laravel).

# Sprint Meeting 3: <Module & Review>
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
Diemthi.blade.php
### III. Ảnh 
Student.blade.php
Diemthi.blade.php
