---
title: "Bài 2"
date: "2025-06-17"
weight: 2
chapter: false
pre: " <b> 3.2 </b> "
---

# Triển khai liên tục GitOps với ArgoCD và EKS sử dụng ngôn ngữ tự nhiên 

**Tác giả :** Jagdish Komakula , Aditya Ambati và Anand Krishna Varanasi

**Ngày đăng:** 17 tháng 07 năm 2025

**Danh mục:** AWS DevOps & Developer Productivity Blog

---

## Giới thiệu 

ArgoCD là một công cụ GitOps hàng đầu , cho phép các nhóm quản lý việc triển khai Kubenetes một cách rõ ràng , sử dụng Git làm nguồn dữ liệu đáng tin cậy duy nhất . Bộ tính năng mạnh mẽ của ArgoCD , bao gồm đồng bộ hóa tự động , hỗ trợ khôi phục dữ liệu (rollback) , phát hiện drift , chiến lược triển khai nâng cao , tích hợp RBAC và hỗ trợ multi-cluster , khiến ArgoCD trở thành giải pháp hàng đầu cho việc triển khai ứng dụng Kubenetes . Tuy nhiên , khi các tổ chức mở rộng quy mô , một số điểm yếu và thách thức vận hành sẽ xuất hiện . 

## Những điểm khó khăn khi sử dụng ArgoCD truyền thống

- Giao diện người dùng và CLI của ArgoCD được thiết kế dành cho người dùng có nền tảng kỹ thuật sâu rộng . Việc tương tác với các YAML manifests , hiểu các mối quan hệ tài nguyên Kubenetes và xử lý sự cố đồng bộ hóa đòi hỏi kiến thức chuyên môn . Điều này hạn chế quyền truy cập vào GitOps workflow cho các bên liên quan ít am hiểu kỹ thuật và làm tăng sự phụ thuộc vào kỹ sư DevOps . 

- Việc quản lý ArgoCD trên nhiều cluster hoặc môi trường ( sử dụng mô hình hub-spoke , theo cluster hoặc theo group ) làm tăng đáng kể độ phức tạp trong vận hành . Các nhóm phải xử lý nhiều ArgoCD instances , duy trì cấu hình nhất quán và phối hợp triển khai , điều này có thể trở thành nút thắt cổ chai khi quy mô dịch vụ tăng lên .  

- ArgoCD vượt trội trong việc đồng bộ hóa và giám sát tài nguyên Kubenetes nhưng lại thiếu cơ chế tích hợp cho các tác vụ trước khi triển khai ( ví dụ : Quét hình ảnh ) hoặc sau khi triển khai ( ví dụ : kiểm tra tải ) . Điều này buộc các nhóm phải dựa vào các công cụ bên ngoài hoặc tập lệnh tùy chỉnh , làm phân mảnh quy trình triển khai và tăng cường nỗ lực bảo trì .  

- Việc lập ứng dụng trên nhiều môi trường ( Dev -> Test -> Production ) không được đơn giản hóa . Các nhóm phải tự tay dàn dựng hoặc viết kịch bản cho các hoạt động lập này , làm chậm quá trình sửa lỗi khẩn cấp và làm phức tạp quá trình release . 

- Khi tổ chức áp dụng chiến lược multi-cluster , việc quản lý quyền truy cập , RBAC và khả năng hiển thị tài nguyên của ArgoCD trên nhiều môi trường trở nên pức tạp , thường dẫn đến quy trình làm việc bị phân mảnh và các lỗ hổng bảo mật tiềm ẩn . 

## Cách ArgoCD MCP Server cùng với Amazon Q CLI giải quyết các thách thức này : 

- Việc tích hợp của máy chủ ArgoCD MCP ( Model Context Protocol ) với [Amazon Q CLI](https://docs.aws.amazon.com/amazonq/latest/qdeveloper-ug/command-line.html) về cơ bản sẽ chuyển đổi trải nhiệm người dùng bằng cách giới thiệu tương tác ngôn ngữ tự nhiêu cho các hoạt động GitOps . 

- Với MCP , người dùng có thể quản lý việc triển khai , theo dõi trạng thái ứng dụng và thực hiện các thao tác đồng bộ hoặc khôi phục bằng ngôn ngữ hội thoại thông thường thay vì các lệnh kỹ thuật hoặc YAML . Ví dụ , một người dùng chỉ cần hỏi : " Ứng dụng nào không đồng bộ trong môi trường Production ?" hoặc "Đồng bộ hóa ứng dụng api-service , " và hệ thống sẽ thực thi các lệnh gọi ArgoCD API phù hợp ở chế độ nền . 

- Điều này dân chủ hóa quyền truy cập vào GitOps , cho phép các thành viên nhóm ít am hiểu kỹ thuật hơn ( chẳng hạn như QA , quản lý sản phẩm hoặc support engineers) tương tác an toàn với quy trình triển khai .  

- Giao diện ngôn ngữ tự nhiên giúp đơn giản hóa sự phức tạp của việc quản lý đa cụm và đa môi trường . Người dùng có thể truy vấn hoặc thao tác trên các tài nguyên trên nhiều cluster mà không cần ghi nhớ tên tài nguyên , không gian tên hoặc API endpoints . 

- MCP server xử lý xác thực , quản lý session và xử lý lỗi mạnh mẽ , giảm nhu cầu khắc phục sự cố thủ công và viết tập lệnh tùy chỉnh 

- Việc tích hợp cung cấp phản hồi chi tiết , xử lý endpoint thông minh và thông báo lỗi toàn diện , giúp chuẩn đoán và giải quyết sự cố dễ dàng hơn . Kiểm tra kiểu tĩnh đầy đủ và cấu hình dựa trên môi trường giúp nâng cấp độ tin cậy và khả năng bảo trì . 

- Bằng cách tận dụng khả năng mở rộng của Amazon Q CLI , người dùng có thể truy cập vào các tích hợp được xây dựng sẵn và lời nhắc theo ngữ cảnh , giúp đẩy nhanh quy trình phát triển và triển khai .

- MCP server cho phép trợ lý AI và mô hình ngôn ngữ tự động hóa các tác vụ thường lệ , đề xuất hành động và thậm chí gỡ lỗi , hoạt động như một kỹ sư DevOps ảo . Điều này có thể giảm đáng kể công sức thủ công và tăng tốc độ phản hồi sự cố . 

## Máy chủ ArgoCD truyền thống so với ArgoCD MCP với Amazon Q CLI

| Feature/Challenge | Traditional ArgoCD | MCP Server + Amazon Q CLI |
|---|---|----|
|Giao diện người dùng |yêu cầu UI / CLI kỹ thuật , YAML | Natural language , conversational |
|Truy cập khi không phải là các Engineers |Giới hạn |Rộng rãi , ai cũng tiếp cận được |
|Quản lý Multi-cluster |Phức tạp , thủ công | Đơn giản , trừu tượng hóa |
|Task triển khai trước và sau | Công cụ bên ngoài / cần có scripts | Vẫn bên ngoài , nhưng dễ invoke hơn |
|Nâng cấp ứng dụng | thủ công hoặc theo script | ngôn ngữ tự nhiên , dễ điều phối |
|Xử lý sự cố | Kỹ thuật , dễ xảy ra lỗi | phản hồi chi tiết , có hướng dẫn và được hỗ trợ bởi AI |
|Tự động hóa | Yêu cầu script | Được điều khiển bởi AI / tác nhân , chủ động |

Bạn có thể thực hiện theo các [hành động](https://github.com/akuity/argocd-mcp?tab=readme-ov-file#available-tools) sau sử dụng ngôn ngữ tự nhiên khi tích hợp Amazon Q CLI với máy chủ ArgoCD MCP 

- Quản lý ứng dụng : Liệt kê , tạo , cập nhật và xóa ứng dụng ArgoCD 
- Hoạt động đồng bộ : Trigger hoạt động đồng bộ và giám sát trạng thái của chúng
- Hiện thực hóa Resource Tree : xem hệ thống phân cấp tài nguyên được quản lý bởi ứng dụng 
- Giám sát trạng thái sức khỏe : Kiểm tra tình trạng sức khỏe của các ứng dụng và tài nguyên của chúng . 
- Theo dõi sự kiện: xem sự kiện liên quan tới ứng dụng và tài nguyên 
- Truy cập nhật ký : truy xuất nhật ký từ workloads của ứng dụng 
- Thao tác với tài nguyên : thực hiện các thao tác trên các tài nguyên được quản lý bởi ứng dụng

## Thiết lập môi trường của bạn 

### Điều kiện tiên quyết

Sau đây là các điều kiện tiên quyết để thiết lập môi trường EKS của bạn được ArgoCD quản lý bằng Amazon Q CLI 
- Một tài khoản AWS cùng với Quyền phù hợp 
- AWS CLI phiên bản 2.13.0 hoặc cao hơn 
- Node.js phiên bản 18.0.0 hoặc cao hơn 
- npm phiên bản 9.0.0 hoặc cao hơn 
- Amazon Q CLI phiên bản 1.0.0 hoặc cao hơn (npm install -g @aws/amazon-q-cli)
- Một EKS Cluster (phiên bản 1.27 hoặc cao hơn) cùng với ArgoCD phiên bản 2.8 hoặc cao hơn được tải xuống 

### Kết nối với EKS Cluster của bạn 

1. Sử dụng AWS CLI để cập nhật kubeconfig của bạn 

```aws eks update-kubeconfig --name <cluster_name> --region <region> --role-arn <iam_role_arn>```

2. Xác minh các Pod ArgoCD đang chạy đúng cách trong namespace trên ArgoCD

```kubectl get pods -n argocd```

3. Truy cập ArgoCD server ở local sử dụng lệnh Port Forwarding 

```kubectl port-forward svc/blueprints-addon-argocd-server -n argocd 8080:443```

#### Tạo ArgoCD API Token

1. Truy cập giao diện ArgoCD ở  https://localhost:8080
2. Đăng nhập với credentials của admin
3. Điều hướng tới User Setting > API Tokens
4. Click "Generate New" để tạo một token
5. Tạo một file cấu hình Amazon Q CLI MCP tại ```.amazonq/mcp.json``` và cập nhật **ARGOCD_BASE_URL** và **ARGOCD_API_TOKEN** theo thiết lập môi trường của bạn 

#### Tích hợp với Amazon Q CLI

```json
{ 
  "mcpServers": {
    "argocd-mcp-stdio": { 
      "type": "stdio", 
      "command": "npx", 
      "args": [ 
         "argocd-mcp@latest", 
         "stdio" 
      ], 
      "env": { 
        "ARGOCD_BASE_URL": "<ARGOCD_BASE_URL>",
        "ARGOCD_API_TOKEN": "<ARGOCD_API_TOKEN>", 
        "NODE_TLS_REJECT_UNAUTHORIZED": "0" 
      } 
    } 
  }
}
```

Sau khi cấu hình xong một lần , bạn có thể bắt đầu sử dụng các lệnh ngôn ngữ tự nhiên với Amazon Q CLI để tương tác với ứng dụng ArgoCD 

### Quản lý các ứng dụng ArgoCD bằng ngôn ngữ tự nhiên

Danh sách được liệt kê bên dưới là một số prompts ví dụ để tương tác với ứng dụng ArgoCD trong EKS Cluster của bạn .  

#### Liệt kê ứng dụng ArgoCD

Prompt : "List all ArgoCD applications in my cluster"

![image1](/images/3-blog/3.2-blog2/blog-2-i1.png)
_Amazon Q sẽ sử dụng ArgoCD MCP server để lấy và hiển thị tất cả ứng dụng_

#### Tạo ứng dụng ArgoCD mới

Prompt : Create new argocd application using App name: game-2048   Repo: https://github.com/aws-ia/terraform-aws-eks-blueprints  Path: patterns/gitops/getting-started-argocd/k8s. Branch: main  Namespace: argocd

![image1](/images/3-blog/3.2-blog2/blog-2-i2.png)
_Amazon Q sẽ tạo một ứng dụng mới từ thông tin được cung cấp ở GitRepo_

#### Xem trạng thái triển khai

Prompt : "Show me the resource tree for team-carmen app"

![image1](/images/3-blog/3.2-blog2/blog-2-i3.png)
_Amazon Q sẽ hiển thị cây của tài nguyên được quản lý bởi kubenetes bằng ứng dụng_

#### Đồng bộ hóa các ứng dụng 

Prompt : Show me the applications that’s out of sync

![image1](/images/3-blog/3.2-blog2/blog-2-i4.png)
_Amazon Q sẽ hiển thị các ứng dụng không đồng bộ_

![image1](/images/3-blog/3.2-blog2/blog-2-i5.png)
_Amazon Q đang đồng bộ ứng dụng_

Amazon Q sẽ : 
- Tại một hoạt động đồng bộ ban đầu cho các ứng dụng được chỉ định 
- Giám sát quá trình đồng bộ
- Báo cáo trạng thái cuối cùng của hoạt động đồng bộ 

#### Health check và monitoring

Prompt : Check the health of all resources in the team-geordie application

![image1](/images/3-blog/3.2-blog2/blog-2-i6.png)
_Amazon Q đang show trạng thái health của tất cả tài nguyên trong ứng dụng_

Amazon Q sẽ : 
- Lấy tất cả trạng thái health của tất cả tài nguyên
- Xác thực tất cả các thành phần unhealthy
- Cung cấp lời khuyên giải quyết các vấn đề

Prompt : Show me the logs for the failing pod in the team-platform application

![image1](/images/3-blog/3.2-blog2/blog-2-i7.png)
_Amazon Q đang hiển thị nhật ký của các pod có vấn đề_ 

Amazon Q sẽ : 
- Xác thực vấn đề của các pod
- Lấy và hiển thị các log có liên quan
- Làm nổi bật các thông báo lỗi tiềm ẩn 

## Kết luận 

Việc tích hợp của Amazon Q CLI cùng với ArgoCD thoogn qua MCP server đánh dấu một sự tiến bộ mang tính chuyển đổi trong việc quản lý Kubenetes , kết hợp khả năng GitOps của ArgoCD với xử lý ngôn ngữ tự nhiên của Amazon Q . Bằng việc chuyển đổi các hoạt động phức tạp của Kubenetes thành các tương tác đàm thoại đơn giản , giải pháp này cho phép các nhóm tập trung vào điều thực sự quan trọng - là tạo ra giá trị cho donh nghiệp . Thay vì tốn thời gian ghi nhớ các lệnh hoặc xử lý các vấn đề kỹ thuật phức tạp , giờ đây các nhóm có thể quản lý cơ sở hạ tầng đám mây của mình thông qua đối thoại tự nhiên , giúp hành trình chuyển đổi sang Cloud-native trở nên dễ dàng và hiệu quả hơn cho mọi người . Bạn đã sẵn sàng để chuyển đổi trải nhiệm EKS và ArgoCD của mình chưa ? Chúng tôi thực sự khuyến khích bạn thử tích hợp Amazon Q CLI với ArgoCD MCP và khám phá lý do tại sao các nhóm DevOps lại coi đây là một phần thiết yếu trong bộ công cụ của họ . 

### Về các tác giả 

![image1](/images/3-blog/3.2-blog2/blog-2-i8.png)
_Jagdish Komakula_

Jagdish Komakula là một chuyển gia tư vấn triển khai cấp cao đầy nhiệt huyết , làm việc tại AWS Professtional Service . Cugf với hơn hai thập kỷ kinh nhiệm trong lĩnh vực Công nghệ thông tin , ông đã giúp nhiều khách hàng doanh nghiệp định hướng thành công hành trình chuyển đổi số và các sáng kiến ứng dụng công nghệ đám mây . 

![image1](/images/3-blog/3.2-blog2/blog-2-i9.png)
_Aditya Ambati_

Aditya Ambati là một DevOps Engineer giàu kinh nhiệ với hơn 12 năm trong lĩnh vực Công nghệ thông tin . Anh có uy tín xuất sắc trong việc giải quyết vấn đề , cải thiện sự hài lòng của khách hàng , và thúc đẩy cải tiến vận hành tổng thể . 

![image1](/images/3-blog/3.2-blog2/blog-2-i10.png)
_Anand Krishna Varanasi_

Anand Krishna Varanasi là một AWS Builder và kiến trúc sư AWS giàu kinh nhiệm , đã bắt đầu sự nghiệp của mình hươn 16 năm trước . Anh hướng dẫn khách hàng bằng các chiến lược chuyển đổi công nghệ đám mây tiên tiến [7 Rs](https://docs.aws.amazon.com/prescriptive-guidance/latest/migration-retiring-applications/apg-gloss.html#apg.migration.terms) và hiện đại hóa . Anh ấy rất tâm huyết với vai trò của công nghệ trong việc kết nối hiện tại với tất cả các khả năng cho tương lai . 

