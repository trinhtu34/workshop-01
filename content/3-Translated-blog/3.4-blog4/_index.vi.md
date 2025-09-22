---
title: "Bài 4"
date: "2025-06-17"
weight: 4
chapter: false
pre: " <b> 3.4 </b> "
---

# AWS .NET Distributed Cache Provider cho Amazon DynamoDB hiện tại đã khả dụng rộng rãi

**Tác giả :** Garrett Beatty

**Ngày đăng:** 03 tháng 07 năm 2025

**Danh mục:** AWS Developer Tools Blog

---

Hôm nay , chúng tôi vui mừng thông báo về việc tính khả dụng chung của [AWS .NET Distributed Cache Provider](https://github.com/aws/aws-dotnet-distributed-cache-provider) cho [Amazon DynamoDB](https://aws.amazon.com/vi/dynamodb/) . Đây là giải pháp bộ nhớ đệm liền mạch , giải pháp serverless caching cho phép .NET developers quản lý hiệu quả nhu cầu bộ nhớ đệmcủa họ trên các hệ thống phân tán . 

Bộ nhớ đệm nhất quản là một vấn đề khó khăn trong kiến trúc phân tán , nơi việc duy trì tính toàn vẹn và hiệu suất dữ liệu trên nhiều instance của ứng dụng có thể phức tạp . AWS .NET Distributed Cache Provider cho Amazon DynamoDB giải quyết thách thức này bằng cách tận dụng cơ sở hạ tầng mạnh mẽ và phân tán toàn cầu của DynamoDB để cung cấp cơ chế bộ nhớ đệm đáng tin cậy và có khả năng mở rộng . 

## AWS .NET Distributed Cache Provider for DynamoDB là gì ? 

Nhà cung cấp này triển khai giao diện ASP.NET Core [IDistributedCache](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/distributed?view=aspnetcore-9.0#idistributedcache-interface) , cho phép bạn tích hợp cơ sở hạ tầng được quản lý toàn diện và bền vững của DynamoDB vào lớp bộ nhớ đệm với những thay đổi Code tối thiểu . Một bộ nhớ đệm phân tán có thể cải thiện hiệu suất và khả năng mở rộng của ứng dụng ASP.NET Core , đặc biệt khi ứng dụng được lưu trên dịch vụ đám mây hoặc một cụm máy chủ . 

## Sử dụng Distributed Cache Provider

Hãy xem xét một ứng dụng web ASP.NET Core giả định hiển thị dự báo thời tiết địa phương . Việc tạo dữ báo có thể tốn kém mặt tính toán so với việc hiển thị trang , vì vậy bạn muốn lưu trữ dự báo thời tiết hiện tại trong 24 giờ và chia sẻ dự báo đã lưu trên nhiều máy chủ lưu trữ của bạn . 

Để bắt đầu , hãy tải xuống gói [AWS.AspNetCore.DistributedCacheProvider](https://www.nuget.org/packages/AWS.AspNetCore.DistributedCacheProvider/) từ NuGet.org . Sau đó cấu hình nhà cung cấp bộ nhớ đệm trong file Program.cs của bạn như sau : 

```
builder.Services.AddAWSDynamoDBDistributedCache(options =>
{
    options.TableName = "weather_cache";
    options.PartitionKeyName = "id";
    options.TTLAttributeName = "cache_ttl";
});
```

Trong trang web của bạn , hãy tận dụng giao diện **IDistributedCache** đã được chèn để truy xuất dự báo thời tiết đã lưu trong bộ nhớ đệm . Nếu không có dự báo nào được lưu trong bộ nhớ đệm , ứng dụng sẽ tạo một dự báo mới và lưu trữ trong bộ nhớ đệm để sử dụng sau này . 

```
// WeatherForecast.razor
@page "/weatherforecast"
@inject IDistributedCache DistributedCache

<h1>Weather Forecast</h1>

@if (CurrentForecast != null)
{
    // Display your forecast data here
}

@code {
    private WeatherForecast CurrentForecast;

    protected override async Task OnInitializedAsync()
    {
        // Load the previous weather forecast from the cache
        var cachedForecastBytes = await DistributedCache.GetAsync("weatherForecast");
    
        // If there was a cache entry, convert it from the cached bytes
        if (cachedForecastBytes != null)
        {
            CurrentForecast = ForecastConverter.FromBytes(cachedForecastBytes);
        }
        else
        {
            // Compute a new forecast
            CurrentForecast = WeatherPredictor.GenerateNewForecast();
            
            var options = new DistributedCacheEntryOptions()
            {
                AbsoluteExpiration = DateTimeOffset.UtcNow.AddHours(24)
            };
            
            // Store the new forecast in the cache
            await DistributedCache.SetAsync("weatherForecast", 
                ForecastConverter.ToBytes(CurrentForecast), 
                options);    
        }
    }
}
```

Sau khi tải trang web này bạn có thể thấy mục DynamoDB trong bảng . Thuộc tính **value**chứa dự báo thời tiết được tuần tự hóa . Các thuộc tính **cache_ttl** , **ttl_deadline** và **ttl_window** đucợ sử dụng nội bộ để hỗ trợ các thiết lập hết hạn khác nhau có sẵn trong đối tượng **DistributedCacheEntryOptions**

_Hình_
_Hình 1: Một hình chụp màn hình hiển thị mục weatherForecast trong bảng DynamoDB_

### Cấu hình 

Đối với các ứng dụng trên Production , chúng tôi khuyên bạn nên cấu hình nhà cung cấp bộ nhớ đệm bằng các tùy chọn sau : 
- **TableName** - Tên của bảng DynamoDB được sử dụng để lưu trữ dữ liệu bộ nhớ đệm .
- **PartitionKeyName** - Tên của partition key của bảng DynamoDB . Nếu tùy chọn này không được thiết lập , một lệnh gọi dịch vụ **DescribleTable** sẽ được thực hiện khi khởi động để xác định tên của partition key .  
- **TTLAttributeName** - Tính năng [Time To Live (TTL)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) của DynamoDB được sử dụng để xóa các mục bộ nhớ đệm đã hết hạn khỏi bảng . Tùy chọn **TTLAttributeName** chỉ định tên thuộc tính được sử dụng để lưu trữ dấu thời gian TTL . Nếu lựa chọn này không được thiết lập , một lệnh gọi dịch vụ **DescribleTimeToLive** sẽ được thực hiện để xác định tên của thuộc tính TTL . 

Bảng phải sử dụng một [partition key](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html#HowItWorks.CoreComponents.PrimaryKey) kiểu **string** và không sử dụng sort key , nếu không sẽ xảy ra ngoại lệ trong thao tác bộ nhớ đệm đầu tiên . Tính năng Time To Live của DynamoDB phải được bật cho bảng , nếu không các mục đã lưu trong bộ nhớ đệm hết hạn sẽ không bị xóa . 

Partition key của các mục được lưu trong bộ nhớ đệm luôn bắt đầu với 'dc:' và có thể được thêm tiền tố PartitionKeyPrefix có thể cấu hình bổ sung . Điều này có thể giúp tránh xung đột nếu các mục bộ nhớ đệm bị lẫn lộn với các mục khác trong bảng , đồng thời cho phép bạn sử dụng các [IAM policy conditions for fine-grained access control](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/specifying-conditions.html) để kiểm soát truy cập chi tiết nhằm giới hạn quyền truy cập chỉ vào các mục bộ nhớ đệm . 

Bạn có thể đặt **CreateTableIfNotExists** thành **true** để cho phép thư viện tự động tạo bảng nếu bảng đó chưa tồn tại . Điều này chỉ được khuyến nghị cho mục đích phát triển hoặc thử nghiệm vì nó yêu cầu thêm quyền và làm tăng độ trễ cho thao tác bộ nhớ đệm đầu tiên . 

Tham khảo [Configuration section](https://github.com/aws/aws-dotnet-distributed-cache-provider#configuration) trong file README của dự án để biết toàn bộ các tùy chọn và [Permission section](https://github.com/aws/aws-dotnet-distributed-cache-provider#permissions) để biết các quyền IAM tối thiểu cần thiết cho các tình huống khác nhau . 

## Sử dụng Distributed Cache Provider cùng với Hybird Cache 

Điều thậm chí còn thú vị hơn là khả năng tích hợp nhà cng cấp bộ nhớ đệm phân tán này với [.NET 9 HybirdCache](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/hybrid?view=aspnetcore-9.0) , cung cấp giải pháp bộ nhớ đệm trong và ngoài quy tình thống nhất cho các ứng dụng .NET .

Vì việc tính toán dự báo thời tiết có thể tốn nhiều tài nguyên , chúng tôi muốn lưu trữ dự báo trong 15 phút trong DynamoDB . Để tối ưu hóa hiệu suất và giảm tải cho DynamoDB , chúng tôi sẽ cấu hình **HybirdCache** để duy trì một in-memory cache trong 1 phút trên mỗi máy chủ . Cấu hình nhà cung cấp bộ nhớ đệm và hybird cache trong file Program.cs của bạn như sau : 
```
builder.Services.AddHybridCache(options =>
{
    options.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        // Sets the DDB TTL entry to expire in 15 minutes
        Expiration = TimeSpan.FromMinutes(15),
        // Local cache expires after 1 minute
        LocalCacheExpiration = TimeSpan.FromMinutes(1)
    };
});

builder.Services.AddAWSDynamoDBDistributedCache(options =>
{
    options.TableName = "weather_cache";
    options.PartitionKeyName = "id";
    options.TTLAttributeName = "cache_ttl";
});
```
Trong page model , hãy tận dụng HybirdCache được chèn để truy xuất dự báo thời tiết đã lưu trong bộ nhớ đệm . Nếu không có dự báo nào được lưu trong bộ nhớ đệm , ứng dụng sẽ tạo một dự báo mới và lưu trữ trong bộ nhớ đệm để sử dụng trong tương lai .

```
// WeatherForecast.razor
@page "/weatherforecast"
@inject HybridCache Cache

<h1>Weather Forecast</h1>

@if (CurrentForecast != null)
{
    // Display your forecast data here
}

@code {
    private WeatherForecast CurrentForecast;

    protected override async Task OnInitializedAsync()
    {
        // Try to get the cached forecast from the HybridCache
        CurrentForecast = await Cache.GetOrCreateAsync(
            "weatherForecast",
            async (token) =>
            {
                // If the forecast is not cached, generate a new one
                return WeatherPredictor.GenerateNewForecast();
            },
            cancellationToken: CancellationToken.None
        );
    }
}
```

Trong đoạn code này , chúng tôi sử dụng **HybirdCache** để quản lý hiệu quả dữ liệu dự báo thời tiết . Khi **GetOrCreateAsync** được gọi , trước tiên nó sẽ kiểm tra bộ nhớ đệm trong bộ nhớ cục bộ ( được cấu hình thời lượng duy trì 1 phút ) để truy cập nhanh nhất có thể . Nếu dự báo không được tìm thấy ở cục bộ , nó sẽ kiểm tra bộ nhớ đệm phân tán ở DynamoDB ( được cấu hình thời gian duy trì 15 phút) . Nếu dự báo không được tìm thấy trong bất kỳ bộ nhớ đệm nào , phương thức gốc được cung cấp sẽ tạo ra một dự báo mới , sau đó được tự động lưu trữ trong cả bộ nhớ đệm cục bộ và bộ nhớ đệm phân tán . Phương pháp lưu trữ đệm phân tầng này tối ưu hóa hiệu suất bằng cách giảm cả các lệnh gọi API để tạo dự báo mới và các yêu cầu DynamoDB , đồng thời đảm báo rằng tất cả các máy chủ ứng dụng đều duy trì dữ liệu thời tiết tương đối mới .  

## Sử dụng Distributed Cache Provider cho ASP.NET Core Session State 

Một ứng dụng phổ biến của một triển khai **IDistributedCache** là lưu trữ [session state](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/app-state?view=aspnetcore-9.0#session-state) trong ứng dụng ASP.NET Core . Không giống như ví dụ trước , các mục bộ nhớ đệm này được thiết lập riêng cho người dùng và gắn với session ID do ASP.NET Core duy trì . Ngoài ra , dấu thời gian hết hạn của tất cả các mục bộ nhớ đệm giờ đây được kiểm soát bởi tùy chọn **IdleTimeout** trên cấu hình session , thay vì tạo đối tượng **DistributedCacheEntryOptions** cho mỗi mục bộ nhớ đệm như đã thực hiện trong ví dụ trước .

Để bắt đầu , hãy cài đặt gói [AWS.AspNetCore.DistributedCacheProvider](https://www.nuget.org/packages/AWS.AspNetCore.DistributedCacheProvider/) từ NuGet.org . Sau đó , cấu hình nhà cung cấp bộ nhớ đệm và session state behavior trong file **Program.cs** của bạn : 

```
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAWSDynamoDBDistributedCache(options =>
{
    options.TableName = "session_cache_table";
    options.PartitionKeyName = "id";
    options.TTLAttributeName = "ttl_date";
});

builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromSeconds(90);
    options.Cookie.IsEssential = true;
});

var app = builder.Build();
app.UseSession();
...
app.Run();
```

Bây giờ các lệnh gọi phương thức trên giao diện **Iession** có thể truy cập được từ **HttpContext** như **Get/Set** và **GetString/SetString** sẽ tải và lưu dữ liệu vào DynamoDB . Sau đây là một trang giả định lưu trữ toàn bộ đếm lượt truy cập trang cụ thể của người dùng : 

```
// PageCount.razor
@page "/pagecount"
@inject IHttpContextAccessor HttpContextAccessor

<div class="text-center">
    Number of page views: @PageCount
</div>

@code {
    private int PageCount;
    private const string PageCountKey = "pageCount";

    protected override void OnInitialized()
    {
        // Load the old page count for this session, or start at 0
        // if there isn't an existing entry in the cache
        PageCount = HttpContextAccessor.HttpContext.Session.GetInt32(PageCountKey) ?? 0;

        PageCount += 1;

        // Save the incremented count in the cache
        HttpContextAccessor.HttpContext.Session.SetInt32(PageCountKey, PageCount);
    }
}
```

Sau khi tải trang này một lần , bạn có thể thấy mục DynamoDB trong bảng . Không giống như ví dụ đầu tiên được hiển thị trước đó , các thuộc tính **id** và TTL được quản lý bởi phần session middleware của ASP.NET Core . Bạn chỉ cần thiết lập và lấy giá trị .

_Hình_
_Hình 2: Một ảnh chụp màn hình hiển thị mục session state trong bảng DynamoDB_

## Kết luận 

Trong bài viết này , chúng tôi đã trình bày cách AWS .NET Distributed Cache Provider dành cho Amazon DynamoDB đơn giản hóa việc lưu trữ đệm phân tán cho các nhà phát triển .NET . Bằng cách tận dùng cơ sở hạ tầng không máy chủ của DynamoDB , giờ đây bạn có thể dễ dàng triển khai lưu trữ đệm hiệu suất cao , có khả năng mở rộng trên khắp các ứng dụng của mình . 

Bước tiếp theo : 
- Khám phá các [ứng dụng mẫu trên github](https://github.com/aws/aws-dotnet-distributed-cache-provider/tree/main/SampleApp) của chúng tôi 
- Tải xuống gói [AWS.AspNetCore.DistributedCacheProvider](https://www.nuget.org/packages/AWS.AspNetCore.DistributedCacheProvider) từ NuGet.org để dùng thử và tham khảo [README](https://github.com/aws/aws-dotnet-distributed-cache-provider/blob/main/README.md) để biết thêm tài liệu . 
- Đừng ngần ngại tạo ra [issue](https://github.com/aws/aws-dotnet-distributed-cache-provider/issues) hoặc một [pull request](https://github.com/aws/aws-dotnet-distributed-cache-provider/pulls) nếu bạn có ý tưởng cải tiến . 

## Về tác giả 

_Hình_
_Garrett Beatty_

Garrett là một kỹ sư phát triển phần mềm thuộc nhóm .NET SDK tại AWS . Anh ấy đang làm việc trên các dự án và công cụ nhằm cải thiện trải nghiệm của nhà phát triển .NET trên AWS . Bạn có thể tìm tháy anh ấy trên Github @GarrettBeatty và LinkedIn @garrett-beatty