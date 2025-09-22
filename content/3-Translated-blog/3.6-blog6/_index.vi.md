---
title: "Bài 6"
date: "2025-06-17"
weight: 6
chapter: false
pre: " <b> 3.6 </b> "
---

# Làm chủ Amazon Q Developer với các quy tắc 

**Tác giả :** Aurelien Plancque

**Ngày đăng:** 28 tháng 08 năm 2025

**Danh mục:** AWS DevOps & Developer Productivity Blog

---

Khi tôi bắt đầu làm việc với [Amazon Q Developer](https://aws.amazon.com/vi/q/developer/) , tôi đã rất ấn tượng với khả năng của nó , nhưng tôi nhanh chóng nhận ra mình đang ở trong một mô hình quen thuộc . Các nhóm phát triển sử dụng trở lý AI phải đối mặt với một thách thức chung : liên tục giải thích các tiêu chuẩn mã hóa , tùy chọn quy trình làm việc và các mô hình đã được thiết lập trong một cuộc trò chuyện . Thiết lập lặp đi lặp lại này làm giảm năng suất và tạo ra sự không nhất quán trong hướng dẫn AI giữa các thành viên trong nhóm . Nghe quen không ? 

Đó là lúc tôi khám phá ra sức mạnh của các quy tắc tùy chỉnh - và nó đã hoàn toàn thay đổi cách tôi làm việc với ự hỗ trợ của AI . 

##  Quy tắc dành cho Amazon Q Developer là gì ? 

Các quy tắc trong Amazon Q Developer là một cách để xây dựng thư viện các tiêu chuẩn mã hóa và phương pháp hay nhất được tự động sử dụng làm ngữ cảnh khi tương tác với trợ lý . 

Các quy tắc này được định nghĩa trong các tệp Markdown được lưu trữ trong mục **.amazonq/rules** của dự án . Sau khi được tạo , chúng sẽ tự động trở thành một phần của ngữ cảnh cho các nhà phát triển tương tác với Amazon Q Developer trong dự án của bạn , duy trì tính chất quán giữa các thàn viên trong nhóm bất kể trình độ kinh nhiệm của họ . Hiện tại , các quy tắc được hỗ trợ trong các tiện ích mở rộng IDE của Amazon Q Developer và trong Amazon Q Developer CLI . 

## Sức mạnh của sự hỗ trợ AI dựa trên quy tắc 

Điều tôi thấy hấp dẫn nhất về trợ lý AI dựa trên quy tắc là cách nó giảm thiểu việc thiết lập lặp đi lặp lại thường đi kèm với các tương tác AI . Thay vì liên tục hướng dẫn trợ lý AI về sở thích và tiêu chuẩn của bạn cho mỗi yêu cầu , bạn có thể định nghĩa chúng một lần dưới dạng quy tắc . Điều này tạo ra một trải nghiệm AI nhất quán , có thể dự đoán được , tự động tuân thủ các quy ước và phương pháp hay nhất của nhóm bạn . 

Điều thực sự thay đổi cuộc chơi đối với toi là tính nhất quán . Dù tôi đang phát triển một tính năng mới , gỡ lỗi hay xem lại code , Amazon Q Developer giờ đay đã hiểu rõ bối cảnh của tôi ngay từ đầu . Điều này có nghĩa là tôi có thể tập trung vào việc giải quyết vấn đề thực tế thay vì liên tục giải thích cách tôi muốn mọi thứ được thực hiện 

### Hiểu về vòng đời của quy tắc 

### Tại sao AI dựa trên quy tắc lại tạo nên sự khác biệt ? 

## Xây dựng các quy tắc hiệu quả : Một các tiếp cận thực tế 

### Định dạng và vị trí tệp quy tắc 

### Cấu trúc quy tắc thiết yếu 

### Các thành phàn quy tắc hoạt động 

### Xem các quy tắc trong hành động 

### Làm cho các quy tắc minh bạch : Một kỹ tuật hay đổi cuộc chơi 

#### Thêm mã định danh duy nhất để truy xuất nguồn gốc 

#### Tạo hành vi thừa nhận 

### Bắt đàu với ccs quy tắc của riêng bạn 

#### Ví dụ thực tế : Quy tắc trong hành động 

### Kịch bản 1 : Phân tích dữ liệu theo thời gian 

### Kịch bản 2 : Phát triển thành phần giao diện người dùng 

### Kịch bản 3 : Quy trình kiểm soát phiên bản 

## Bước ttieesp theo cho phát triển dựa trên quy tắc là gì 