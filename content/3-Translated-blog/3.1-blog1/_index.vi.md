---
title: "Bài 1"
date: "2025-06-17"
weight: 1
chapter: false
pre: " <b> 3.1 </b> "
---

# Đo lường năng suất của Developer với Amazon Q Developer và Jellyfish

<!-- Bởi Madhu Balaji và Austin Butler vào ngày 05 tháng 09 năm 2025  -->

**Tác giả :** Madhu Balaji và Austin Butler

**Ngày đăng:** 05 tháng 09 năm 2025

**Danh mục:** AWS DevOps & Developer Productivity Blog

---

Các nhóm phát triển phần mềm hiện đại đang phải đối mặt với áp lực ngày càng tăng trong việc cung cấp Code chất lượng cao nhanh hơn , trong khi việc quản lý càng ngày càng phức tạp . Các Developer thường tiêu tốn đáng kể thời gian cho việc cần thiết , nhưng không được định nghĩa rõ ràng hay còn gọi là "toil" . Toil thường lặp đi lặp lại và có giá trị lâu dài bị hạn chế , khiến nó trở thành một ứng cử viên sáng giá cho việc tự động hóa hoặc chuyển giao cho các công cụ AI tạo sinh . Phiên thảo luận tại re:Invent 2024 ["Unleashing generative AI: Amazon’s journey with Amazon Q Developer (DOP214)"](https://www.youtube.com/watch?v=XYpkuxprJcw) đã đề cập rằng năng suất và "toil" có mối quan hệ nghịch đảo . [Amazon Q Developer](https://aws.amazon.com/vi/q/developer/) có thể giúp giảm "toil" và giải phóng lập trình viên cho các tác vụ có năng suất cao hơn . Tuy nhiên , trước đây việc đo lường tác động này vẫn chưa rõ ràng 

Bài viết này hướng dẫn bạn cách tích hợp Amazon Q Developer với [Jellyfish](https://jellyfish.co/) để đo lường tác động của AI lên năng xuất của Developer . Bạn sẽ học cách thiết lập tích hợp ,  hiểu các số liệu chính và đưa ra quyết định sử dụng AI dựa trên dữ liệu đầu tư của chính bạn . 

#### Cải tiến trong việc do lường năng suất lập trình viên

[Bảng điều khiển ban đầu của Amazon Q Developer](https://aws.amazon.com/vi/blogs/devops/introducing-amazon-codewhisperer-dashboard-and-cloudwatch-metrics/) ra mắt vào tháng 10 năm 2023 , cung cấp dữ liệu cơ bản như số lượng đăng ký , thống kê tạo code và quét bảo mật . Trong khi các số liệu này cung cấp cho khách hàng khả năng hiển thị các mô hình sử dụng cơ bản , nhưng họ muốn có cái nhìn sâu hơn về cách các số liệu này được kết nối với năng suất của lập trình viên và kết quả kinh doanh . Kể từ đó , các bản cập nhật cho Amazon Q Developer Dashboard đã cung cấp thêm thông tin chi tiết ở cấp độ người dùng , với những thay đổi gần đây nhất được thảo luận trong bài đăng vào tháng 5 năm 2025 : [Metrics-driven strategies for better AI coding.](https://aws.amazon.com/vi/blogs/devops/unlocking-the-power-of-amazon-q-developer-metrics-driven-strategies-for-better-ai-coding/)

![image1](/images/3-blog/3.1-blog1/blog-1-i1.png)
_Hình 1 : Amazon Q Dashboard in AWS Console_

Nhiều tổ chức đối mặt với các thử thách khi đo lường tác động của AI tạo sinh do cấu trúc tổ chức phức tạp , chuỗi công cụ phân mảnh và khả năng AI phát triển nhanh chóng . 

Các nhà lãnh đạo có thể đưa ra quyết định sáng suốt hơn về các chỉ số bằng cách tính toán ngược từ kết quả kinh doanh mong muốn . Khi khách hàng bắt đầu sử dụng các công cụ AI tạo sinh , họ tập trung vào các chỉ số sử dụng cơ bản như số lượng đăng ký và người dùng đang hoạt động . Khi việc áp dụng AI tạo sinh ngày càng tăng trong một tổ chức , các nhóm muốn hiểu tác đọng của AI đến năng xuất và giá trị kinh doanh . Bằng cách thu thập dữ liệu phù hợp , các nhà lãnh đạo có thể đo lường cách AI tạo sinh ảnh hưởng đến quy trình phát triển và kết quả kinh doanh trong tổ chức của họ . 

#### Tại sao số liệu tích hợp lại quan trọng 

Bài viết tháng 4 năm 2025 [Cách AI tạo sinh đang chuyển đổi quy trình làm việc của developer tại Amazon](https://aws.amazon.com/vi/blogs/devops/how-generative-ai-is-transforming-developer-workflows-at-amazon/) đã chia sẻ rằng các chỉ số năng suất của developer phức tạp hơn bất kỳ các công cụ đo lường đơn lẻ nào . Điều này phù hợp với các khuôn khổ đã được thieesst lập như DORA và SPACE . Việc hiểu được tác động của AI đòi hỏi khả năng hiển thị trong toàn bộ vòng đời phát triển . Các tổ chức đang tìm cách để kết hợp dữ liệu từ nhiều nguồn dữ liệu để lấy được cái nhìn toàn diện . Một số đẫ tự tạo ra các công cụ và bảng điều khiển trong khi các tổ chức khác như Genesys , một công ty dẫn đầu về đám mây toàn cầu về AI-Powered Experience Orchestration , đã tận dụng các đối tác như Jellyfish .

**"Tại Jellyfish , khách hàng của chúng tôi đã yêu cầu chúng tôi tích hợp Amazon Q Developer để họ có thể hiểu được bức tranh toàn cảnh về cách AI tạo sinh đã được chuyển đổi , cải thiện và tăng tốc quy trình phát triển phần mềm của họ"** - Billy Robbins , Trưởng bộ phận quan hệ đối tác của Jellyfish .

#### Giải pháp Jellyfish

Jellyfish là một giải pháp quản lý kỹ thuật kết hợp các số liệu từ nhiều công cụ phát triển khác nhau . Khi được tích hợp với Amazon Q Developer , Jellyfish giúp bạn hiểu cách Amazon Q Developer ảnh hưởng đến năng suất phát triển của bạn bằng cách phân tích dữ liệu sử dụng AI cùng với các số liệu kỹ thuật . Jellyfish hiểu rõ phân loại tổ chức khách hàng , cho phép bạn có được thông tin chi tiết ở cấp độ tổ chức quan trọng đối với bạn . Sự tích hợp này giúp các nhà lãnh đạo kỹ thuật đo lường tác động của AI lên tốc độ phát triển , theo dõi các mô hình áp dụng và sử dụng , và tính toán lợi tức đầu tư từ chi tiêu cho AI . 

**"Tại Genesys , chúng tôi từ lâu đã cam kết áp dụng kỹ thuật dựa trên dữ liệu và đo từ xa chuyên sau trong suốt vòng đời phát triển phần mềm . Tuy nhiên , việc định lượng tác động của AI lên các nhóm phát triển của chúng tôi là một thách thức , vì thông tin chi tiết từ các công cụ riêng lẻ quá rời rạc , không thể mang lại cho chúng tôi một bức tranh tổng thể rõ ràng . Bằng cách hợp tác với AWS và Jellyfish , chúng tôi đã tích hợp bộ công cụ phát triển AI mà các kỹ sư của chúng tôi tin tưởng vào các nền tảng mà đội ngũ lãnh đạo của chúng tôi dựa vào để có được khả năng hiển thị và thống nhất . Góc nhìn thống nhất này cho phép chúng tôi vượt ra ngoài việc đo lường việc áp dụng AI và hướng đến các chỉ số vận hành như cải thiện năng suất và lời tức đầu tư , cho phép đưa ra quyết định sáng suốt hơn ở mọi cấp độ ."** - Craig Dahlinger , giám đốc cấp cao , bộ phận kỹ thuật nền tảng của Genesys . 

## Tổng quan giải pháp 

Tích hợp Amazon Q Developer và Jellyfish kết nối các số liệu phát triển được hỗ trợ bởi AI của bạn với các phân tích kỹ thuật rộng hơn . Thông qua lường dữ liệu tự động và an toàn , giải pháp cung cấp thông tin chi tiết về cách AI đang chuyển đổi quy trình phát triển của bạn . 

![image1](/images/3-blog/3.1-blog1/blog-1-i2.png)
_Hình 2 : Thiết lập thu thập dữ liệu nhật ký của Amazon Q Developer_

### Nó hoạt động thế nào 

Amazon Q Developer tự động thu thập dữ liệu sử dụng chi tiết và nhật ký nhắc nhở trong môi trường AWS của bạn . Dữ liệu này sẽ được chuyển đến [Amazon Simple Storage Service (Amazon S3)](https://aws.amazon.com/vi/s3/) bucket , mà Jellyfish truy cập an toàn thông qua các IAM roles . Jellyfish xử lý thông tin cùng với dữ liệu từ các công cụ phát triển khác của bạn , cung cấp thông tin chi tiết toàn diện thông qua hệ thống phân tích của họ . 

### Số liệu chính và thông tin chi tiết

[Bảng điều khiển tác động AI của Jellyfish](https://jellyfish.co/platform/jellyfish-ai-impact/) hiển thị một số số liệu quan trọng trong suốt vòng đời phát triển của bạn : 

#### Áp dụng kỹ thuật

Hãy hình dung số lượng kỹ sư đã áp dụng Amazon Q Developer trong toàn bộ tổ chức của bạn . Người dùng được phân loại theo nhóm : có quyền , thông thường , Rảnh rỗi và Mới , giúp bạn có cái nhìn rõ nét về việc áp dụng . Ảnh chụp màn hình sau đây hiển thị chi tiết theo nhóm người dùng : trong tổng số 77 kỹ sư , bạn thấy 22 người có quyền , 20 người dùng thông thường , 6 người dùng nhàn rỗi và 12 người dùng mới . Góc nhì này giúp bạn hiểu rõ mình đang thành công ở đâu trong việc thúc đẩy việc áp dụng và những điểm nào cần cải thiện .

![image1](/images/3-blog/3.1-blog1/blog-1-i3.png)
_Hình 3 : Bảng quản lý việc điều khiển áp dụng của JellyFish_

#### Mô hình sử dụng và xu hướng 

Thông qua biểu đồ trực quan , bạn có thể thấy dữ liệu sử dụng hàng ngày , xu hướng áp dngj và mô hình sử dụng theo thời gian . Góc nhìn theo thời gian này rất quan trọng để hiểu cách thức sử dụng phát triển và giúp bạn xác định các chiến lược áp dụng thành công cũng như các rào cản tiểm ẩn đối với việc sử dụng nhất quán . 

Bạn cũng có thể xem ngôn gữ lập trình nào được hưởng lợi nhiều nhất từ sự hỗ trợ của AI . Ví dụ , ảnh chụp màn hình bảng điều khiển Quản lý Áp Dụng ở trên cho thấy tỷ lệ chấp nhận đề xuất AI trong React cao hơn so với SQL ( 2.415 so với 54 ) , định hướng cho sự nỗ lực mở rộng ứng dụng AI trên các lĩnh vực phát triển khác nhau của bạn . 

#### Đo lường tác động 

Cõ lẽ quan trong nhất , sử tích hợp này cung cấp các số liệu tác động cụ thể . Giờ đây , bạn có thể đo lường mức giảm thời gian từ lần commit đầu tiên đến khi mở Pull Request . Ví dụ , ảnh chụp màn hình sau đây cho thấy mức giảm 24% với thời gian làm việc giảm từ 2 ngày 23 giờ xuống còn 2 ngày 6 giờ . Bạn cũng có thê rtheo dõi những thay đổi về thời gian review , có thể tăng nhẹ vì Code được hỗ trợ bởi AI thường yêu cầu xem xét kỹ lưỡng hơn . Cải thiện thông lượng cung có thể đo lườngđược , với một số nhóm ghi nhận mức tăng 142% trung bình hàng thnags về số Pull Request trên mỗi người dùng , từ 2.6 lên 6.3 Pull Request mỗi tháng .

![image1](/images/3-blog/3.1-blog1/blog-1-i4.png)
_Hình 4 : Bảng điều khiển tác động tối đa của JellyFish_

Bạn có thể sử dụng bảng điều khiển để xem tỷ lệ phần trăm Pull Request được Amazon Q Developer hỗ trợ theo thời gian và theo dõi việc áp dụng AI . Bạn cũng có thể hiểu tỷ lệ code do AI viết so với code do con người viết , từ đó hiểu rõ hơn về mức độ tích hợp AI trong quy trình phát triển của bạn . 

#### Phân tích đầu tư

Để hoàn thiện bức tranh , bạn có thể hình dung tác động của việc sử dụng công cụ đến đầu tư trên các lĩnh vực khác nhau như tăng trường , KTLO ( Keep The Lights On ) , và Support . Điều này giúp bạn hiểu cách đầu tư vào AI đang ảnh hưởng đến các khía cạnh khác nhu của vòng đời phát triển . 

## Hướng dẫn thực hiện 

### Điều kiện tiên quyết

Trước khi thực hiện việc tích hợp này , đảm bảo rằng bạn có : 
- Việc [đăng ký](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/q-admin-setup-subscribe-general.html) Amazon Q Developer Pro vẫn còn hạn sử dụng
- Truy cập vào [Jellyfish resources](https://jellyfish.co/)
- Một tài khoản AWS và các quyền AWS thích hợp cho việc : 
    - Cấu hình S3 buckets
    - Quản lý IAM roles 
    - Chuẩn bị CloudTrail logs ( tùy chọn )

### Quá trình chuẩn bị 

Việc thực hiện bao gồm 3 bước 

**Bước 1:** Bật tính năng thu thập dữ liệu Amazon Q Developer : làm theo quy trình thiết lập có trong [repository](https://github.com/aws-samples/sample-amazon-q-logging-stats) này , bao gồm các tập lệnh tự động hóa và hướng dẫn chi tiết . Trong bước nguyên AWS cần thiết để thu thập số liệu Amazon Q Developer .

Repository này bao gồm : 
- Các lệnh Python để chạy ở local
- AWS Lambda functions cho triển khai serverless
- Quy trình kiểm tra và tài liệu toàn diện 

**Bước 2:** S3  Access : để cấp quyền truy cập cho tài khoản / role JellyFish vào S3 bucket để ghi log , hãy cập nhật S3 bucket 

**Mẫu : Cung cấp cho JellyFish tên amazon-q-log-bucket của bạn**

S3 Bucket ARN: < your-amazon-q-log-bucket-arn >

**Update S3 bucket policy**

1. Đi tới bảng điều khiển AWS S3 -> chọn Amazon Q log bucket của bạn -> chọn tab Permissions .
2. Click vào **Edit Bucket Policy** và thêm vào :
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::0XXXXXXXX5:role/<AccessRoleName>"
            },
            "Action": ["s3:GetObject", "s3:ListBucket"],
            "Resource": [
                "arn:aws:s3:::<your-amazon-q-log-bucket>",
                "arn:aws:s3:::<your-amazon-q-log-bucket>/*"
            ]
        }
    ]
}
```

**Bước 3:** Xác minh thiết lập : Xác nhận rằng dữ liệu đang xuất hiện trong S3 bucket của bạn và kiểm tra với nhóm Jellyfish để xác thực rằng họ có quyền truy cập vào S3 bucket và đang nhận logs .

### Dọn dẹp 

Thực hiện theo các bước dọn dẹp tự động hoặc thủ công được cung cấp trong file [README.md](https://github.com/aws-samples/sample-amazon-q-logging-stats/blob/main/README.md)

## Phần kết luận 

Việc tích hợp Amazon Q Developer với Jellyfish là một bước tiến đáng kể trong khả nwang đo lường vf tối ưu hóa tác động của AI trong việc phát triển phần mềm . Bằng cách cung cáp cho các nhà lãnh đạo kỹ thuật những thông tin chi tiết mạnh mẽ vf thiết thức về việc áp dụng 
và tác động của AI , các tổ chức có thể đưa ra quyết định sáng suốt về đầu tư AI , tối ưu hóa quy trình làm việc của nhà phát triển và thúc đẩy hiệu quả cao hơn trong toàn bộ đội ngũ kỹ thuật . 

Để tìm hiểu thêm về sự tích hợp này , đi tới [Amazon Q Developer documentation](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/what-is.html) , liên hệ với đại diện Jellyfish của bạn , hoặc đi tới [Jellyfish website](https://jellyfish.co/) nếu bạn mới biết đến tài nguyên của họ . 

### Về tác giả 

![image1](/images/3-blog/3.1-blog1/blog-1-i5.png)
_Hình 5 : Tác giả Madhu Balaji_

Madhu là Senior Specialist Solutions Architect tại AWS , chuyên hỗ trợ khách hàng thiết kế và triển khai các giải pháp Cloud tiên tiến . Với hơn 20 năm kinh nhiệm trong lĩnh vực phát triển và kiến trúc ứng dụng , anh tập trung vào việc giúp khách hàng đẩy nhanh thời gian đưa sản phẩm ra thị trường và giải quyết các thách thức kinh doanh phức tạp bằng cách sử dụng các dịch vụ AWS 

![image1](/images/3-blog/3.1-blog1/blog-1-i6.png)
_Hình 6 : Tác giả Austin Butler_

Austin là Senior Go-To-Market Specialist tại AWS , tập trung vào AI tạo sinh trong suốt vòng đời phát triển phần mềm . Ông làm việc với các khách hàng và đối tác chiến lược để hiểu rõ các hoạt động phát triển của họ và cách các dịch vụ AWS như Amazon Q Developer có thể mang lại giá trị trong vòng đời phát triển phần mềm ( SDLC ) của họ . Trước khi gia nhập AWS , Austin đã có 10 năm kinh nhiệm làm việc trong lĩnh vực tài chính và kết toán . 