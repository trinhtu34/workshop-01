---
title: "Bài 5"
date: "2025-06-17"
weight: 5
chapter: false
pre: " <b> 3.5 </b> "
---

# Từ tính linh hoạt đến Framework : Xây dựng máy chủ MCP với điều phối công cụ điều khiển 

**Tác giả :** Kevon Mayers 

**Ngày đăng:** 13 tháng 08 năm 2025

**Danh mục:** AWS DevOps & Developer Productivity Blog

---

[Giao thức MCP (Model Context Protocol)] là một giao thức được thiết kế để chuẩn hóa tương tác với các mô hình trí tuệ nhân tạo tạo sinh , giúp việc xây dựng và quản lý các ứng dụng AI trở nên dễ dàng hơn . MCP cung cấp một cách thống nhất để truyền tải ngữ cảnh tới các mô hình khác nhau , bất kể chúng được lưu trữ wor đâu hay được triển khai thế nào . Giao thức này đóng vai trò cầu nối giữa việc triển khai mô hình và phát triển ứng dụng bằng cách cung cấp một giao diện chung cho các tương tác với mô hình . Mặc dù giao thức này mang lại sự linh hoạt trong việc lựa chọn công cụ , nhưng việc kiểm soát thứ tự sử dụng công cụ vẫn là một thách thức lớn . Trong bài viết này , bạn sẽ tìm hiểu cách tôi thiết kế và tích hợp chức năng này vào máy chủ MCP của [AWS Cloud Control API (CCAPI)](https://awslabs.github.io/mcp/servers/ccapi-mcp-server/) .

## Thách thức - Kiểm soát thứ tự sử dụng công cụ trong MCP

Khi nhắc đến MCP , bạn có thể nghĩ ngay đến sự lựa chọn . Một trong những lý do chính khiến bạn muốn sử dụng máy chủ MCP là để cho phép một mô hình ngôn ngữ lớn (LLM) thông qua các agens để truy cập vào một nhóm công cụ như đọc dữ liệu từ cơ sở dữ lieuejj , gửi email , hoặc các tác vụ tương tự . Tuy nhiên , MCP Framework hiện tại không cung cấp cơ chế gốc để kiểm soát thứ tự gọi các công cụ .

Ví dụ , hãy xét hai công cụ : **fetch_weather_data()** và **send_email()** . Với việc LLM sử dụng máy chủ của bạn , có thể bạn sẽ muốn bắt buộc email được gửi phải bao gồm thông tin thời tiết hiện tại . Hoặc , một ví dụ khác , các công cụ **getOrderId()** và **getOrderDetail()** , trong đó **OrderId** sẽ được yêu cầu để sau đó lấy **OrderDetail** . Vì MCP hiện không có tùy chọn sắp xếp công cụ , nên việc áp dụng các phụ thuộc tuần tự này có thể gặp khó khăn . 

Các công cụ MCP được thiết kế để trở thành các hàm độc lập mà LLM có thể gọi khi cần . Không có khái niệm tích hợp nào về "workflow" hay "sequence" trong chính khuôn khổ MCP . Mỗi lệnh gọi công cụ được coi là một thao tác riêng biệt , không có kiến thức cố hữu về việc lệnh nào được thực hiện trước hoặc lệnh nào nên được thực hiện sau . Điều này có nghĩa là theo mặc định , LLM có thể gọi các công cụ của bạn theo bất kỳ thứ tự nào nó chọn , bất kể logical workflow nào mà bạn muốn . 

Mặc dù LLM nôi trội về khả năng ra quyết định linh hoạt , một số tình huống như quản lý cơ sở hạ tầng lại yêu cầu trình tự vận hành nghiêm ngặt . Điều này đặt ra một thách thức đặt biệt khi xây dựng máy chủ MCP : làm thế nào ddeer duy trì tính linh hoạt tự nhiên của LLM trong khi vẫn đảm bảo các phục thuộc tuần tự quan trọng ? 

Khi nghĩ về cơ sở hạ tầng dưới dạng Code (IaC) , bạn nghĩ đến khả năng lạp lại , tính nhất quản , quản lý phiên bản và CI/CD . Trong CI/CD bạn có một quy trình thiết lập : 
1. Tạo yêu cầu Pull Request
2. Kích hoạt pipline CI/CD
3. Chạy một loạt các bước như kiểm tra Code (linting) , kiểm tra bảo mật , kiểm tra đơn vị (unit test) , kiểm tra đầu cuối (end-to-end) , ...
4. Nếu bất kỳ bước nào thất bại , toàn bộ pipline sẽ dừng lại . 

Điều này đặt ra một thách thức với IaC và LLM . AI tạo sinh không mang tính xác định , nghĩa là cùng một câu hỏi không phải lúc nào cũng tạo ra cùng một phản hồi chính xác . Nếu kết quả sai lệch đáng kể so với mong đợi , nó được coi là ảo giác . Vậy , có thể làm gì để hướng dẫn LLM thực hiện những gì bạn muốn ? Hãy cùng tìm hiểu cách giải quyết vấn đề này trên máy chủ CCAPI MCP . 

## Hiểu về khám phá và khởi tạo công cụ trong MCP

Trước khi đi sâu vào giải pháp , điều quan trọng là phải hiểu cách máy chủ MCP giao tiếp với AI Agent . Trong quá trình khởi tạo , giao thức MCP tuân theo các giai đoạn vòng đời cụ thể , nơi các khả năng và công cụ được tìm ra .

Model Context Protocol định nghĩa một vòng đời có cấu trúc cho các kết nối client-server nhằm đảm bảo khả năng đàm phán và phản lý trạng thái phù hợp . 

_Hình_

Các giai đoạn này bao gồm : 

1. Khởi tạo : Đàm phán khả năng và thỏa thuận phiên bản giao thức 
2. Hoạt động : Giao tiếp giao thức bình thường
3. Tắt : Kết thức kết nối bình thường

Giai đoạn khởi tạo thiết lập khả năng tương thích giao thức và chia sẻ chi tiết triển khai . Đây là lúc một AI Agent tìm hiểu về các công cụ khả dụng thông qua định nghĩa lược đồ và nhận hướng dẫn sử dụng công cụ . Quá trình khưởi tạo này rất quan trọng đối với giải pháp , vì đây là nơi các AI Agent lần đầu tiên khám phá những công cụ khả dụng và cách sử dụng chúng . Trong giai ddaonj này ,client sẽ gửi thông tin về phiên bản giao thức , khả năng và chi tiết triển khai của mình . Đây là cách các công cụ như Amazon Q CLi nhận thông tin về phiên bản máy chủ MCP , các công cụ khả dụng và hướng dẫn sử dụng . 

_Note: để biết thêm thông tin về vòng đời của MCP , hãy xem [tài liệu này](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle)

## Giải pháp - Quản lý thứ tự công cụ dựa trên Token : Một mô hình mới cho AI Agent trong MCP

_Hình_

MCP đặt ra một thách thức cụ thể : các công cụ không thể giao tiếp trực tiếp với nhau để thực thi . Máy chủ MCP CCAPI giải quyết vấn đề này thông qua mô hình trình nhắn tin mã thông báo được hiển thị ở trên 

### Triển khai cốt lõi : 

1. Cải tiến chức năng - [mcp.tool() decorator](https://gofastmcp.com/servers/tools) biến đổi mỗi hàm thành một thực thể có khả năng hơn . Nó bao bọc hàm bằng một lược đồ xác định các đầu vào cần thiết và các quy tắc xác thực của chúng , đồng thời bảo toàn tài liệu chi tiết thông qua docstring . Mỗi hàm được cải tiến đều truyền đạt rõ ràng các yêu cầu của nó và cung cấp thông báo lỗi cụ thể khi các phụ thuộc không được đáp ứng . 
2. Khám phá sự phụ thuộc - Trong giai đoạn khởi tạo của vòng đời MCP , AI Agent (với tư cách là MCP Client ) nhận được bản đồ đầy đủ của tất cả các công cụ đã xác định và lược đồ của chúng từ máy chủ MCP . LLM , một phần của AI Agent , sử dụng các lược đồ này để hiểu các phụ thuộc thông qua cả mô tả tham số và các đối số đầu vào bắt buộc . Ví dụ , khi một công cụ yêu cầu một tham số được mô tả là " Kết quả từ **get_aws_session_info()**" và định nghĩa **security_scan_token** như là một tham số đầu vào bắt buộc trước khi tiếp tục . Sự kết hợp giữa văn bnr mô tả và các yêu cầu đầu vào rõ ràng này cho phép AI Agent thực thi các chuỗi như : 

**get_aws_session_info() -> generate_infrastructure_code() -> run_checkov() -> create_resource()**

3. Kiểm soát xác thực Token - Máy chủ tạo và kiểm soát tất cả workflow tokens thông qua hệ thống lưu trữ server-side (_workflow_store) . Mỗi công cụ trong workflow đều tạo ra các tokens bảo mật bằng mật mã , và các thông báo này được lưu trữ trên máy chủ cùng với dữ liệu liên quan . 

AI Agent duy trì các tokens trong ngữ cảnh hội thoại của nó trong suốt workflow , chuyển chúng giữa các lần gọi công cụ . Vì lsy do bảo mạt , mỗi token được AI Agent sử dụng phải được xác thực với bộ nhớ mã thông báo của máy chủ . Vì các token có thời gian tồn tại ngắn , chúng được lưu trư trong bộ nhớ (RAM) và được quản lý chủ động bởi máy chủ MCP , máy chủ này sẽ xóa các tokens sau khi sử dụng để duy trì độ mới của tokens . Bất kỳ tokens nào còn lại sẽ tự động bị xóa khi quy trình máy chủ kết thúc hoặc khởi động lại . Nếu mã thong báo không tồn tại trong bộ nhớ của máy chủ ( do không hợp lệ hoặc đã được sử dụng ) , thao tác se ngay lập tức thất bị với lỗi . Việc xác thực này được thực hiện thống nhất trên tất cả các loại token , đảm bảo AI Agent không thể tạo hoặc sửa đổi tokens . 

Khi workflow tiến triển , các công cụ tiêu thụ các token hiện có và tạo ra các token mới . Ví dụ , khi **explain()** nhận được một **properties_token** , nó trước tiên xác thực rằng token này tồn tại và khớp với dư liệu trong _workflow_store , sau đó tiêu thụ nó và tạo ra một **explained_properties_token** mới . Điều này tạo ra một chuỗi thao tác an toàn bằng token , đảm bảo thứ tự workflow ( tạo -> quét -> tạo tài nguyên ) , với ác thực server-side ở mỗi bước . 

Kết quả là một hệ thống workflow có thể dự đoán với các biện pháp kiểm soát bảo mật mạnh mẽ - các token phải được tạo bởi máy chủ ở mỗi bước , đảm bảo tính toàn vẹn của quá trình quản lý cơ sở hạ tầng . Phương pháp này cung cấp khả năng **thực thi workflow mạnh mẽ** trong phạm vi chức năng hiện tại của FastMCP framework . Mặc dù **các phụ thuộc được định nghĩa rõ ràng** giống như **@mcp.tool(depends_on=["run_checkov"]) như đã đề cập đến trong [GitHub Issue này](https://github.com/jlowin/fastmcp/issues/811) se là lý tưởng và hy vọng có thể được bổ sung vào các phiên bản FastMCP trong tương lai , phương pháp dựa trên token hiện tại với tên tham số mô tả và xác thực rõ ràng cung cấp thứ tự công cụ đáng tin cậy mà các LLM luôn tuân theo mfa không gây nhầm lẫn . 

### Hạn chế tiềm ẩn và giải pháp 

## Tương lai của MCP

## Kết luận 

## Tác giả 
