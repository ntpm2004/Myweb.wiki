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

# Sprint 4: ORM
## User story 8: Model
### I. What it is?
#### 1. Định nghĩa
Model là lớp (class) hoặc thành phần đại diện cho dữ liệu và các quy tắc xử lý dữ liệu trong hệ thống.
Nó chịu trách nhiệm làm việc với cơ sở dữ liệu hoặc nguồn dữ liệu khác (API, file…). Đại diện cho 1 bảng trong cơ sở dữ liệu và tương tác với các bảng dữ liệu đó với phương thức Eloquent /EF / Hiberate/ Manual.
<img width="705" height="228" alt="image" src="https://github.com/user-attachments/assets/16e84a7a-da8b-4ae6-9822-046e469e1e62" />
#### 2. Vai trò
* Quản lý dữ liệu của ứng dụng.
* Giao tiếp với CSDL: đọc, ghi, cập nhật, xóa bản ghi.
* Định nghĩa mối quan hệ giữa các bảng dữ liệu (quan hệ 1-1, 1-n, n-n).
* Chứa business logic (quy tắc nghiệp vụ) liên quan đến dữ liệu.
#### 3. Đặc điểm
* Tách biệt hoàn toàn với giao diện (View) và điều khiển (Controller).
* Giúp ứng dụng dễ bảo trì, mở rộng và tái sử dụng.
* Dữ liệu và logic xử lý nằm tập trung trong Model, giúp Controller nhẹ hơn.
### II. Code
* StudentModel.php
php artisan make:model StudentModel
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class StudentModel extends Model
{
    protected $table = 'students';
    protected $primaryKey = 'id';
    public $fillable = [
        'name',
        'age',
    ];
}
```
* DiemthiModel.php
php artisan make:model DiemthiModel
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class DiemthiModel extends Model
{
    protected $table = 'diemthi';
    protected $primaryKey = 'id';
    public $fillable = [
        'student_id',
        'subject',
        'score',
    ];

    public function student()
    {
        return $this->belongsTo(StudentModel::class, 'student_id');
    }
}
```
## User story 9: ORM(Object–Relational Mapping)
### I. What is it?
#### 1. Định nghĩa
* Là kỹ thuật ánh xạ bảng trong cơ sở dữ liệu quan hệ thành class: Class (Model) - Table (Database) Mapping 

* Giúp thao tác dữ liệu bằng cú pháp hướng đối tượng thay vì viết SQL thuần:
<img width="916" height="133" alt="image" src="https://github.com/user-attachments/assets/f5f29f8d-ee19-455b-a644-b485e381a832" />
#### 2.Code


```
php artisan key:generate
php artisan migrate
php artisan db:seed

```

1. Student Model
Class Student extends Model {

}

```
php artisan key:generate
```
2. students_table

php artisan make:migration create_students_table


```
public function up(): void
    {
        Schema::create('cups', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table ->string('name');
            $table -> string('describe');
        });
    }
```
2 methods:
+ up 
+ down





```
php artisan migrate
```

3. cho du lieu vao trong DatabaseSeeder

tiếp đến
```
php artisan db:seed
```

Data:
```
Student::Create(
            [
                'studentID' => 's01',
                'studentName' => 'Nguyen Mai',
                'studentAddress' => 'Hanoi',


            ],
            [
                'studentID' => 's02',
                'studentName' => 'Tran Van',
                'studentAddress' => 'Ho Chi Minh',


            ]
        );

```
#### Review
![alt](https://github.com/ntpm2004/Myweb/blob/main/demo/ORM.png)
## User story 10: CRUD
### 1. Định nghĩa
Là viết tắt của 4 thao tác cơ bản khi làm việc với cơ sở dữ liệu hoặc một hệ thống lưu trữ dữ liệu.
* C - Create
* R - Read
* U - Update
* D - Delete
### 2. Read
Read StudentController

