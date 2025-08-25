# PHP Programming
## 1.1. Giới thiệu .

Phần này cung cấp cái nhìn tổng quan về ngôn ngữ lập trình PHP. Bạn sẽ tìm hiểu về lịch sử ra đời, mục đích phát triển và vai trò quan trọng của PHP trong việc tạo ra các trang web động.

PHP là một ngôn ngữ mã nguồn mở chạy phía máy chủ (server-side scripting language), giúp xử lý yêu cầu của người dùng và tạo ra mã HTML trả về trình duyệt. Khái niệm này sẽ được giải thích rõ trong phần này để bạn hiểu được cơ chế hoạt động cơ bản của PHP trên nền web.

## 1.2. Cú pháp PHP cơ bản .

Đây là phần nền tảng, giới thiệu các quy tắc viết mã PHP:

Thẻ PHP: Cách bắt đầu và kết thúc một khối mã PHP:

<?php
  // Code PHP ở đây
?>


Biến (Variables): Cách khai báo và sử dụng biến bằng ký hiệu $:

$ten = "Minh";
$tuoi = 20;


Kiểu dữ liệu (Data Types):

Số nguyên (int)

Số thực (float)

Chuỗi (string)

Mảng (array)

Boolean (true/false)

Đối tượng (object)

Toán tử (Operators):

Số học: +, -, *, /, %

So sánh: ==, !=, >, <, >=, <=

Logic: &&, ||, !

Cú pháp câu lệnh: Mỗi câu lệnh trong PHP phải kết thúc bằng dấu chấm phẩy ;.

## 1.3. Cấu trúc điều khiển (Control Structures) .

Phần này giúp bạn xây dựng logic và luồng điều khiển cho chương trình:

Câu lệnh điều kiện:

if ($tuoi >= 18) {
    echo "Bạn đủ tuổi.";
} else {
    echo "Bạn chưa đủ tuổi.";
}


Vòng lặp:

for – lặp với điều kiện xác định:

for ($i = 1; $i <= 5; $i++) {
    echo $i;
}


while – lặp khi điều kiện còn đúng

foreach – dùng với mảng, rất phổ biến trong PHP

## 1.4. Hàm (Functions) .

Hàm là các khối mã có thể tái sử dụng, giúp chương trình rõ ràng, dễ bảo trì:

Định nghĩa và gọi hàm:

function chao($ten) {
    return "Xin chào, " . $ten;
}

echo chao("Minh");


Truyền tham số: Hàm có thể nhận một hoặc nhiều giá trị đầu vào

Trả về giá trị: Dùng từ khóa return để trả lại kết quả từ hàm

## 1.5. Vai trò của PHP trong phát triển ứng dụng web .

PHP là “bộ não” xử lý logic phía máy chủ, giúp website trở nên tương tác và thông minh hơn:

Tạo nội dung động: Nội dung thay đổi tùy theo người dùng, thời gian hoặc dữ liệu từ cơ sở dữ liệu.

Xử lý biểu mẫu: Thu thập và xử lý dữ liệu từ các form như đăng nhập, đăng ký, liên hệ,...

Tương tác với cơ sở dữ liệu: PHP có thể kết nối với MySQL, PostgreSQL,... để lưu trữ và truy xuất thông tin.

Quản lý phiên (session) và người dùng: Giúp kiểm soát trạng thái đăng nhập, phân quyền, và bảo mật người dùng.