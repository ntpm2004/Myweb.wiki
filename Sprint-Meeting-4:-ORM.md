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