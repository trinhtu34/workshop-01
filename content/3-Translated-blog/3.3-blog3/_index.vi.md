---
title: "Bài 3"
date: "2025-06-17"
weight: 3
chapter: false
pre: " <b> 3.3 </b> "
---

# Tối ưu hóa quá tình khắc phục sự cố DevOps : Tích hợp các điều tra CloudWatch cùng với Slack 

**Tác giả :** Paige Broderick , Dalier Garcia Leyva, và Shauna Wynn

**Ngày đăng:** 21 tháng 07 năm 2025

**Danh mục:** AWS DevOps & Developer Productivity Blog

---

Cảnh báo cơ sở hạ tầng đặt ra thách thức cho đội DevOps , đặc biệt là khi chúng phát sinh ngoài giờ làm việc thông thường . Sự phức tạp không chỉ nằm ở việc tiếp nhận thông báo , mà còn ở việc nhanh chóng đánh giá mức độ nghiêm trọng và xác định nguyên nhân gốc rễ . Thách thức này càng trở nên nghiêm trọng hơn khi sự gián đoạn dịch vụ ở đầu nguồn lan rộng thanh nhiều cảnh báo ở đầu nguồn , tạo ra sự nhầm lẫn về thông báo , che giấu nguồn gốc thực sự của vấn đề . Các đội DevOps thấy mình đang làm việc ngược lại trong một mạng lưới phức tạp các dịch vụ kết nối với nhau , không chắc chắn nên bắt đầu điều tra ở cấp độ ứng udngj , mạng hay cơ sở hạ tầng . 

Để giảm thời gian giải quyết và phân tích nguyên nhân gốc rễ của cảnh báo , AWS đã giới thiệu [CloudWatch Investigations](https://aws.amazon.com/vi/about-aws/whats-new/2025/06/ga-accelerate-troubleshooting-amazon-cloudwatch-investigations/) , một khả năng được tạo ra bởi AI tạo sinh bên trong Amazon CloudWatch . Được tăng cường bởi [Amazon Q Developer](https://aws.amazon.com/vi/q/developer/) , một trợ lý AI tạo sinh tông rhopwj dành cho phát triển phần mềm , CloudWatch Investigations phân tích nhiều số liệu , logs , và sự kiện deployment để đưa ra đề xuất khắc phục và phân tích nguyên nhân gốc rễ , giúp giảm thời gian giải quyết cảnh báo . Một lợi thế quan trọng của tính năng này là khả năng tích hợp những phát hiện nfy trực tiếp vào Microsoft Teams và Slack , đảm bảo các nhà phát triển và các bên liên quan nhận được cảnh báo ngay lập tức khi sự cố phát sinh . Phương pháp cộng tác tập trung này cho phép các nhóm làm việc hiệu quả cùng nhau , giảm thiểu các nỗ lực trùng lặp và tạo điều kiện giải quyết vấn đề nhất quán trên toàn tổ chức . 

Trong bài đăng trên blog này , chúng tôi sẽ hướng dẫn cách tích hợp CloudWatch Investigations với các kênh Slack và trình bày cách tương tác với các điều tra trong Slack . 

## Tổng quan về giải pháp 

CloudWatch Investigations có thể được bắt đầu theo [nhiều cách](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Investigations.html) , chẳng hạn như từ thông tin chi tiết về logs , metrics , hoặc alarms hiện có của CloudWatch . Để minh họa các chức năng của CloudWatch Investigations , chúng tôi sẽ sử dụng [CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) trong [một trang web mẫu](https://github.com/aws-samples/one-observability-demo/tree/main) có sẵn trong GitHub [aws-samples](https://github.com/aws-samples) . Các bước triển khai ứng dụng web này trong môi trường AWS của bạn thông qua một CloudFormation Template , có thể tìm thấy [ở đây](https://github.com/aws-samples/one-observability-demo/tree/main) . Bạn có thể tìm hiểu thêm về kiến trúc của resource được triển khai trong [AWS One Observability workshop](https://catalog.workshops.aws/observability/en-US) . Nếu bạn chọn triển khai ứng dụng web mẫu , bạn sẽ chịu trách nhiệm cho tất cả các khoản phí dịch vụ liên quan đến việc triển khai CloudFormation Template . Ngoài ra , bạn có thể sử dụng các CloudWatch Alarms hiện có trong môi trường của mình . Ví dụ về các CloudWatch Alarm phổ biến bao gồm : MemoryUtilization , CPUUtiliziation , 5xxErrors , 4xxErrors . Danh sách đầy đủ của các cảnh báo có sẵn được tìm thấy [tại đây](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Best_Practice_Recommended_Alarms_AWS_Services.html#S3)

Trong bài viết này , chúng ta sẽ sử dụng một alarm được cấu hình sẵn để theo dõi thời gian phản hồi bất thường của một trong cách dịch vụ website , được hỗ trở bởi Application Load Balancer . Khi alarm được kích hoạt , CloudWatch Investigations tự động thêm 1 điều tra , phân tích cả hai trạng thái alarm hiện tại và lịch sử event trong vòng 90 ngày của CloudTrail để đưa ra giả thuyết và xác định nguyên nhân gốc rễ tiềm ẩn . Thông tin chi tiết về điều tra sẽ được công bố lên kênh Slack thông qua [Amazon Q Developer trong ứng dụng Chat](https://docs.aws.amazon.com/chatbot/) và [Simple Notification Service(SNS)](https://aws.amazon.com/sns/)

![image1](/images/3-blog/3.3-blog3/blog-3-i1.png)
_Hình 1 . Sơ đồ kiến trúc của các dịch vụ liên quan đến tích hợp điều tra trong Slack_

## Điều kiện tiên quyết 

1. Khởi chạy Amazon CloudFormation Template được liên kết với một Observability lab được nêu trong [AWS Samples GitHub.](https://github.com/aws-samples/one-observability-demo/tree/main)

2. Thiết lập một Standard Amazon SNS topic bằng cách làm theo hướng dẫn [tại đây](https://docs.aws.amazon.com/sns/latest/dg/sns-create-topic.html) . Để cho phép CloudWatch investigations gửi thông báo đến Slack , bạn phải thêm access policy vào Amazon SNS topic , một ví dụ có thể tìm thấy [ở đây](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Investigations-Integrations.html#Investigations-Integrations-Chat-policy)

3. Khi cấu hình SNS topic hoàn tất , hãy điều hướng tới Amazon Q Developer trong Chat Application (trước đây là AWS Chatbot) để cấu hình tích hợp giữa Amazon Q và Slack bằng cách làm theo hướng dẫn được nêu [tại đây](https://docs.aws.amazon.com/chatbot/latest/adminguide/slack-setup.html) . Để cho phép thành viên kênh tương tác với điều tra trong Slack , hãy thêm các permission template sau vào Channel role settings : Notification Permission , Amazon Q Permission , và Amazon Q Operations assistant permissions . Chi tiết về các permissions có thể được tìm thấy [tại đây](https://docs.aws.amazon.com/chatbot/latest/adminguide/understanding-permissions.html#role-settings) .

## Thiết lập điều tra CloudWatch 

Để bắt đầu , hãy điều hướng tới [Amazon CloudWatch console](https://us-east-1.console.aws.amazon.com/cloudwatch/?ca-oauth-flow-id=NsQn&region=us-east-1#) . Chọn **AI Operations** và sau đó là **Configuration** .

![image1](/images/3-blog/3.3-blog3/blog-3-i2.png)
_Hình 2. Nút cấu hình cho tài khoản này trong AWS Console_

Trước khi chúng ta có thể thiết lập investigation , chúng ta cần tạo một investigation group . Đây là cấu trúc tổ chức để quản lý các thuộc tính chung của cuộc điều tra , chẳng hạn như yêu cầu lưu giữ , mã hóa , quyền truy cập và SNS topic được liên kết . Nhấn vào **Configure for this account** và làm theo hướng dẫn trong bảng điều khiển để thiết lập investigation group . Giải thích chi tiết cho từng hướng dẫn có trong tài liệu [tại đây](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Investigations-GetStarted.html#Investigations-GetStarted-Group) . Trong bản demo này , chúng tôi đã giữ nguyên các tùy chọn mặc định cho bước 1 và 2 của hướng dẫn . Ở bước 3 , vui lòng chọn SNS topic hiện có đã tạo trong phần điều kiện tiên quyết . 

![image1](/images/3-blog/3.3-blog3/blog-3-i3.png)
_Hình 3. Chọn SNS topic cho Q Developer Operational Insights_

Đối với investigation trigger , chúng ta sẽ sử dụng một alarm hiện có được tạo bởi CloudFormation đã đề cập ở đầu bài viết . Cảnh bảo mẫu có tên là :

```ApplicationInsights/Services/AWS/ApplicationELB/TargetResponseTime/app/Servic-lista-... ```

và nó chuyển sang trạng thái **ALARM** khi một trong các dịch vụ web được hỗ trợ bởi Application Load Balancer gặp phải thời gian phản hồi bất thường . 

Để cấu hình alarm này để tự động bắt đầu điều tra khi nó chuyển sang trạng thái ALARM
1. Vào CloudWatch console , chọn **Alarms** , **All alarms**
2. Tìm kiếm tên alarm và click vào 
3. Chọn **Actions** , **Edit**
4. Chọn **Next** một lần để bỏ qua phần metrcis và conditión 
5. Chọn **Add investigation action** và sau đó chọn investigation group của bạn như được nêu trong hình 4 
6. Chọn **Skip to Preview and create** , sau đó chọn **Update alarm**

![image1](/images/3-blog/3.3-blog3/blog-3-i4.png)
_Cấu hình alarm để tự động bắt đầu investigations_

## Thử nghiệm giải pháp 

Ở thời điểm này , chúng ta đã sẵn sàng để thử nghiệm giải pháp . Để mô phỏng tình trạng quá tải lưu lượng truy cập trang web và kích hoạt alarm , chúng ta sẽ sử dụng các tác vụ Amazon ECS được triển khai như một phân của ứng dụng web mẫu . Mở CloudShell và chạy lệnh như sau : 
```bash
PETLISTADOPTIONS_CLUSTER=$(aws ecs list-clusters | jq '.clusterArns[]|select(contains("PetList"))' -r)

TRAFFICGENERATOR_SERVICE=$(aws ecs list-services --cluster $PETLISTADOPTIONS_CLUSTER | jq '.serviceArns[]|select(contains("trafficgenerator"))' -r)

aws ecs update-service --cluster $PETLISTADOPTIONS_CLUSTER --service $TRAFFICGENERATOR_SERVICE --desired-count 5
```

Lệnh này sẽ khởi chạy 5 task tạo lưu lượng truy cập Amazon ECS . Khi các tasks đang chạy (sau khoảng 5 phút), ALB sẽ bị quá tải với các yêu cầu , buộc alarm chuyển sang trạng thái ALARM như minh họa bên dưới . Bạn cũng sẽ thấy một investigation mới được tạo ra . 

![image1](/images/3-blog/3.3-blog3/blog-3-i5.png)
_Hình 5. CloudWatch Alarm trong trạng thái ALARM_

## Tương tác với các điều tra thông qua Slack 

Khi alarm được kích hoạt , một investigation sẽ được bắt đầu . Vì chúng ta đã liên kết một investigation với một Amazon SNS topic và đã đăng ký Slack là subscriptions với topic đó , chúng ta có thể thấy một thông báo từ Amazon Q trong kệnh Slack của mình như trong hình 6 . 

![image1](/images/3-blog/3.3-blog3/blog-3-i6.png)
_Hình 6. Slack thông báo cho investigation đang mở_

Trong Slack , các thành viên kênh có thể chấp nhận các giả thuyết hữu ích và loại bỏ các giả thuyết không hữu ích bằng cách nhấp vào nút **Accept** hoặc **Discard** . Họ cũng có thể thêm ghi chú dạng văn bản về các quan sát hoặc bằng chứng vào investigation bằng cách nhấp vào nút **Add Note** . Amazon Q sẽ phản hồi các tin nhắn trong cùng một chuỗi với tin nhắn investigation ban đầu . Các thành viên kênh csex có thể theo dõi ai đã chấp nhận hoặc loại bỏ tin nhắn , cũng như các ghi chú được tạo về investigation . Điều này nhấn mạnh sức mạnh của việc tích hợp Slack , vì các nhóm có thể cộng tác trong investigation và theo dõi ai đang tích cực làm việc trên đó . Điều quan trọng cần lưu ý là CloudWatch Investigations sử dụng AI tạo sinh và có thể đưa ra các đề xuất khác với những đề xuất bên dưới dựa trên môi trường tài khoản cụ thể của bạn . 

![image1](/images/3-blog/3.3-blog3/blog-3-i7.png)
_Hình 7. Chấp nhận hoặc loại bỏ các đề xuất investigation từ Slack_

Khi được tích hợp với Slack , CloudWatch Investigation có thể cung cấp các đề xuất và giả thuyết nguyên nhân gốc rễ . Các thành viên kênh có quyền phù hợp có thể truy cập số liệu , biểu đồ và thông tin bổ sung liên quan đến investigation bằng cách ấn vào tiêu đề màu xanh lam ở đầu thông báo investigation . Liên kết này sẽ chuyển hướng người dùng đến nguồn cấp dữ liệu CloudWatch Investigations trong bảng điều khiển AWS như minh họa trong hình 8 bên dưới . 

![image1](/images/3-blog/3.3-blog3/blog-3-i8.png)
_Hình 8. CloudWatch Investigations trong bảng điều khiển CloudWatch_

Việc tích hợp CloudWatch Investigations với các kênh Slack hoặc Teams giúp các developers dễ dàng theo dõi các vấn đề phát sinh và đưa ra các khuyến nghị cụ thể để giảm thời gian giải quyết cảnh báo . Các nút **Accept** hoặc **Discard** giúp dễ dàng theo dõi ai đang tích cực điều tra , từ đó thúc đẩy văn hóa hợp tác . Điều tuyệt vời nhất ? Việc tích hợp rất nhanh chóng , đặc biệt là với các cảnh báo hiện có .

## Dọn dẹp

Nếu bạn đã khởi chạy CloudFormation template được đề cập ở đầu bài viết này , các dịch vụ sẽ tiếp tục chạy trừ khi bạn xóa chúng . Để đảm bảo bạn không bị tính phí sử dụng tài nguyên sau bản demo , vui lòng làm theo các bước dưới đây để xoa các tài nguyên đã tạo trong các bước thực hiện trên bài viết này . 

1. Xóa Amazon Q trong tích hợp Slack của ứng dụng Chat bằng cách ấn vào **Remove Workspace Integration** và chính sách được giải thích [tại đây](https://docs.aws.amazon.com/chatbot/latest/adminguide/delete-org-pol.html)
2. Xóa SNS topic và subscription được giải thích [tại đây](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html)
3. Loại bỏ CloudWatch Investigations được giải thích [tại đây](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Investigations-Manage.html)
4. Xóa images ở ECR Repository có tên là ```cdk-…-container-assets…``` được giải thích [tại đây](https://docs.aws.amazon.com/AmazonECR/latest/userguide/delete_image.html)
5. Mở CloudShell console hoặc AWS CLI và thực thi 2 lệnh bên dưới : 
```bash
curl https://raw.githubusercontent.com/aws-samples/one-observability-demo/main/PetAdoptions/cdk/pet_stack/resources/destroy_stack.sh | bash

aws cloudformation delete-stack –stack-name CDKToolkit
```

Sau khi thực thi các lệnh bên trên , tài nguyên của demo nên bị hủy . Vui lòng kiểm tra bảng điều khiển của CloudFormation để phòng trường hợp có lỗi tiềm ẩn . 

## Tổng kết 

Tính năng CloudWatch Investigations mới giúp giảm thời gian xử lý cảnh báo cho các nhóm phát triển bằng cách cung cấp thông tin chi tiết và khuyến nghị hữu ích . Việc kết nối các cuộc điều tra với hình thức giao tiếp chính của nhóm , chẳng hạn như Teams hoặc Slack , rất dễ dàng để cải thiện khả năng nhận biết và tương tác với thông báo . Để tìm hiểu thêm về các tính năng của CluodWatch Investigations , hãy xem [thông báo tính năng](https://aws.amazon.com/vi/blogs/aws/investigate-and-remediate-operational-issues-with-amazon-q-developer/)  và [tài liệu hướng dẫn sử dụng](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Investigations.html) . 

## Về các tác giả 

![image1](/images/3-blog/3.3-blog3/blog-3-i9.png)
_Paige Broderick_

Paige Broderick là một Solution Architect tại AWS , chuyên làm việc với khách hàng doanh nghiệp để giúp họ đạt được các mục tiêu AWS . Cô ấy chuyên về vận hành đám mây , tập trung vào quản trị và vận dùng AWS để phát triển các giải pháp sản xuất thông minh . Ngoài giờ làm việc , Paige là một người đam mê chạy bộ và có thể đang tập luyện cho cuộc đua marathon tiếp theo của mình . 

![image1](/images/3-blog/3.3-blog3/blog-3-i10.png)
_Dalier Garcia Leyva_

Dalier gia nhập đội ngũ Solution Architecture vào giữa năm 2024 sau vài năm cung cấp các giải pháp kỹ thuật phức tạp cho bộ phận hỗ trợ doanh nghiệp . Anh ấy đam mê vận hành và quản trị đám mây , đồng thời giúp khách hàng dễ dàng quản lý đám mây hàng ngày . Ngoài công việc , anh ấy còn là một người làm vườn nhiệt huyết .

![image1](/images/3-blog/3.3-blog3/blog-3-i11.png)
_Shauna Wynn_

Shauna Wynn là Solution Architect tại AWS , chuyên hỗ trwoj khách hàng áp dụng các giải pháp đám mây . Cô tâm huyết với việc hướng dẫn các Solution Architects , giúp họ phát triển các kỹ năng cơ bản cần thiết để thành thạo trong lĩnh vực đám mây . Trọng tâm của cô trong việc xây dựng nền tảng kỹ thuật vững chắc đã góp phần định hình thế hệ Solutions Architects tiếp theo .