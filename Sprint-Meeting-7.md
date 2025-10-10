# Sprint Meeting 7

## User story 14: Restful API (Get)
### I. Định nghĩa:
Dùng để truy xuất dữ liệu từ máy chủ mà không làm thay đổi dữ liệu trên server. Không có body trong request và dữ liệu thường được trả về dạng JSON hoặc XML.

### II. Code
```
 public function index()
    {
        $students = StudentModel::all();
        return response()->json($students);
    }
```
### III. Demo
<img width="1907" height="109" alt="image" src="https://github.com/user-attachments/assets/7b4b2ef8-af5e-4f00-afca-c862f91d00e2" />


## User story 15: Restful API (Post)
### I. Định nghĩa:
Phương thức này tạo thêm dữ liệu trên máy chủ và gửi dữ liệu từ client qua server thông qua request body.
#### Post Body HTTP
Đây là phần chứa dữ liệu gửi lên server.

#### Post Header
Cung cấp thông tin về định dạng dữ liệu và quyền truy cập.

#### Post Params
Đây là các dữ liệu được gửi từ client đến server khi thực hiện HTTP POST request. Hay nói cách khác, khi gửi form hoặc API request để tạo mới hoặc cập nhật dữ liệu thì các thông tin đó được gọi là Post Params.