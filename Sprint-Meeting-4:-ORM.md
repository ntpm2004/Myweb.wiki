## User story 8: Model
### I. What it is?
#### 1. Định nghĩa
Model là lớp (class) hoặc thành phần đại diện cho dữ liệu và các quy tắc xử lý dữ liệu trong hệ thống.
Nó chịu trách nhiệm làm việc với cơ sở dữ liệu hoặc nguồn dữ liệu khác (API, file…). Đại diện cho 1 bảng trong cơ sở dữ liệu và tương tác với các bảng dữ liệu đó với phương thức Eloquent /EF / Hiberate/ Manual.

<img width="374" height="241" alt="image" src="https://github.com/user-attachments/assets/04c20b19-11de-4b41-9400-7081e7dff5df" />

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
use Illuminate\Database\Eloquent\Factories\HasFactory;

use Illuminate\Notifications\Notifiable;

class StudentModel extends Model
{
    use HasFactory, Notifiable;
    protected $table = 'students';

    protected $fillable = ['name', 'age', 'class'];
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
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\StudentModel;

class StudentSeeder extends Seeder
{
    public function run(): void
    {
        StudentModel::create(['name' => 'Ninh Mai', 'age' => 20, 'class' => 'CNTT_1']);
        StudentModel::create(['name' => 'Hong Duong', 'age' => 21, 'class' => 'CNTT_5']);
        StudentModel::create(['name' => 'Dang Nhung', 'age' => 20, 'class' => 'CNTT_2']);
    }
}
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
<img width="561" height="140" alt="image" src="https://github.com/user-attachments/assets/f869ed2c-6920-4f92-9234-0581b6dad6fc" />

### 2. Create

#### Code

```php
public function create()
    {
        return view('add_student');
    }

    public function store(Request $request)
    {
        StudentModel::create([
            'name' => $request->input('name'),
            'age' => $request->input('age'),
            'class' => $request->input('class'),
        ]);

        return redirect('students')->with('success', 'Đã thêm học sinh mới thành công!');
    }
```
#### Route

```php
Route::get('students/add', [StudentController::class, 'create']);
Route::post('students/store', [StudentController::class, 'store']);
```
### 3. Read

#### Code

```php
public function read($id)
    {
        $student = StudentModel::find($id);

        if (!$student) {
            return redirect()->back()->with('error', 'Không tìm thấy sinh viên!');
        }

        return view('student_detail', compact('student'));
    }
```

#### Route 

```php
Route::get('/students/{id}', [StudentController::class, 'read']);
```
### 4. Update
#### Code

```php
public function saveStudent(Request $request)
    {
        $id = $request->input('id');
        $name = $request->input('name');
        $age = $request->input('age');
        $class = $request->input('class');

        $student = StudentModel::findOrFail($id);

        $student->update([
            'name' => $name,
            'age' => $age,
            'class' => $class,
        ]);

        $students = StudentModel::all();
        return view('student', compact('students'));
    }
```
#### Route

```php
Route::post('/students/save', [StudentController::class, 'saveStudent']);
```
### 5. Delete
#### Code

```php
public function deleteStudent($id)
    {
        $student = StudentModel::findOrFail($id);
        $student->delete();

        $students = StudentModel::all();
        return view('student', compact('students'));
    }
```
#### Route

```php
Route::delete('/students/{id}', [StudentController::class, 'deleteStudent']);
```
### 6.Review

#### Create
<img width="1916" height="909" alt="image" src="https://github.com/user-attachments/assets/fd2c4b45-c4b9-441c-958f-289f61cfaa55" />

#### Read + Update
<img width="1919" height="907" alt="image" src="https://github.com/user-attachments/assets/a2d61462-a57d-461f-ac59-a17961abfbb6" />

#### Delete
<img width="1910" height="913" alt="image" src="https://github.com/user-attachments/assets/04c50eb8-ad38-4ac8-bc92-0e781972cf84" />
