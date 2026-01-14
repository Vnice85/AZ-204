# Khám phá Azure Queue Storage

Azure Queue Storage là một dịch vụ để lưu trữ một số lượng lớn thông điệp. Bạn truy cập thông điệp từ bất cứ đâu trên thế giới thông qua các cuộc gọi được xác thực bằng HTTP hoặc HTTPS. Một thông điệp hàng đợi có thể có kích thước lên đến 64 KB. Một hàng đợi có thể chứa hàng triệu thông điệp, lên đến giới hạn tổng dung lượng của một tài khoản lưu trữ. Hàng đợi thường được sử dụng để tạo một danh sách công việc tồn đọng để xử lý không đồng bộ.

Dịch vụ hàng đợi chứa các thành phần sau:

![Image showing components of the queue service](https://learn.microsoft.com/en-us/training/wwl-azure/discover-azure-message-queue/media/queue-storage-service-components.png)

- **Định dạng URL**: Các hàng đợi có thể định địa chỉ bằng cách sử dụng định dạng URL `https://<tài khoản lưu trữ>.queue.core.windows.net/<hàng đợi>`. Ví dụ, URL sau định địa chỉ một hàng đợi trong sơ đồ trên `https://myaccount.queue.core.windows.net/images-to-download`
- **Tài khoản lưu trữ**: Tất cả quyền truy cập vào Azure Storage được thực hiện thông qua một tài khoản lưu trữ.
- **Hàng đợi**: Một hàng đợi chứa một tập hợp các thông điệp. Tất cả các thông điệp phải nằm trong một hàng đợi. Tên hàng đợi phải là tất cả chữ thường.
- **Thông điệp**: Một thông điệp, ở bất kỳ định dạng nào, có kích thước lên đến 64 KB. Đối với phiên bản 2017-07-29 trở lên, thời gian tồn tại tối đa có thể là bất kỳ số dương nào, hoặc -1 cho biết thông điệp không hết hạn. Nếu tham số này bị bỏ qua, thời gian tồn tại mặc định là bảy ngày.

## Tạo và quản lý Azure Queue Storage và các thông điệp bằng cách sử dụng .NET

Trong đơn vị này, chúng tôi sẽ đề cập đến cách tạo hàng đợi và quản lý thông điệp trong Azure Queue Storage bằng cách hiển thị các đoạn mã từ một dự án .NET.

Các ví dụ mã dựa vào các gói NuGet sau:

- [Thư viện Azure.Core cho .NET](https://www.nuget.org/packages/azure.core/): Gói này cung cấp các nguyên thủy, trừu tượng và các hàm trợ giúp được chia sẻ cho các thư viện máy khách Azure SDK .NET hiện đại.
- [Thư viện máy khách Azure.Storage.Common cho .NET](https://www.nuget.com/packages/azure.storage.common/): Gói này cung cấp cơ sở hạ tầng được chia sẻ bởi các thư viện máy khách Azure Storage khác.
- [Thư viện máy khách Azure.Storage.Queues cho .NET](https://www.nuget.com/packages/azure.storage.queues/): Gói này cho phép làm việc với Azure Queue Storage để lưu trữ các thông điệp được truy cập bởi một máy khách.
- [Thư viện System.Configuration.ConfigurationManager cho .NET](https://www.nuget.org/packages/system.configuration.configurationmanager/): Gói này cung cấp quyền truy cập vào các tệp cấu hình cho các ứng dụng máy khách.

### Tạo máy khách dịch vụ hàng đợi

Lớp `QueueClient` cho phép bạn truy xuất các hàng đợi được lưu trữ trong Queue storage. Dưới đây là một cách để tạo máy khách dịch vụ:

```csharp
QueueClient queueClient = new QueueClient(connectionString, queueName);
```

### Tạo một hàng đợi

Ví dụ này cho thấy cách tạo một hàng đợi nếu nó chưa tồn tại:

```csharp
// Get the connection string from app settings
string connectionString = ConfigurationManager.AppSettings["StorageConnectionString"];

// Instantiate a QueueClient which will be used to create and manipulate the queue
QueueClient queueClient = new QueueClient(connectionString, queueName);

// Create the queue
queueClient.CreateIfNotExists();
```

### Chèn một thông điệp vào một hàng đợi

Để chèn một thông điệp vào một hàng đợi hiện có, hãy gọi phương thức `SendMessage`. Một thông điệp có thể là một chuỗi (ở định dạng UTF-8) hoặc một mảng byte. Đoạn mã sau tạo một hàng đợi (nếu nó chưa tồn tại) và chèn một thông điệp:

```csharp
// Get the connection string from app settings
string connectionString = ConfigurationManager.AppSettings["StorageConnectionString"];

// Instantiate a QueueClient which will be used to create and manipulate the queue
QueueClient queueClient = new QueueClient(connectionString, queueName);

// Create the queue if it doesn't already exist
queueClient.CreateIfNotExists();

if (queueClient.Exists())
{
    // Send a message to the queue
    queueClient.SendMessage(message);
}
```

### Xem trước thông điệp tiếp theo

Bạn có thể xem trước các thông điệp trong hàng đợi mà không cần xóa chúng khỏi hàng đợi bằng cách gọi phương thức `PeekMessages`. Nếu bạn không truyền giá trị cho tham số `maxMessages`, mặc định là xem trước một thông điệp.

```csharp
// Get the connection string from app settings
string connectionString = ConfigurationManager.AppSettings["StorageConnectionString"];

// Instantiate a QueueClient which will be used to manipulate the queue
QueueClient queueClient = new QueueClient(connectionString, queueName);

if (queueClient.Exists())
{
    // Peek at the next message
    PeekedMessage[] peekedMessage = queueClient.PeekMessages();
}
```

### Thay đổi nội dung của một thông điệp trong hàng đợi

Bạn có thể thay đổi nội dung của một thông điệp ngay tại chỗ trong hàng đợi. Nếu thông điệp đại diện cho một tác vụ công việc, bạn có thể sử dụng tính năng này để cập nhật trạng thái của tác vụ công việc. Đoạn mã sau cập nhật thông điệp hàng đợi với nội dung mới và đặt thời gian chờ hiển thị để kéo dài thêm 60 giây. Điều này lưu trữ trạng thái công việc liên quan đến thông điệp và cho máy khách thêm một phút để tiếp tục làm việc trên thông điệp.

```csharp
// Get the connection string from app settings
string connectionString = ConfigurationManager.AppSettings["StorageConnectionString"];

// Instantiate a QueueClient which will be used to manipulate the queue
QueueClient queueClient = new QueueClient(connectionString, queueName);

if (queueClient.Exists())
{
    // Get the message from the queue
    QueueMessage[] message = queueClient.ReceiveMessages();

    // Update the message contents
    queueClient.UpdateMessage(message[0].MessageId,
            message[0].PopReceipt,
            "Updated contents",
            TimeSpan.FromSeconds(60.0)  // Make it invisible for another 60 seconds
        );

}
```

### Loại bỏ thông điệp tiếp theo khỏi hàng đợi

Loại bỏ một thông điệp khỏi hàng đợi trong hai bước. Khi bạn gọi `ReceiveMessages`, bạn nhận được thông điệp tiếp theo trong một hàng đợi. Một thông điệp được trả về từ `ReceiveMessages` trở nên vô hình đối với bất kỳ mã nào khác đọc thông điệp từ hàng đợi này. Theo mặc định, thông điệp này vẫn vô hình trong 30 giây. Để hoàn tất việc xóa thông điệp khỏi hàng đợi, bạn cũng phải gọi `DeleteMessage`. Quá trình xóa thông điệp hai bước này đảm bảo rằng nếu mã của bạn không xử lý được thông điệp do lỗi phần cứng hoặc phần mềm, một phiên bản khác của mã của bạn có thể nhận được cùng một thông điệp và thử lại. Mã của bạn gọi `DeleteMessage` ngay sau khi thông điệp đã được xử lý.

```csharp
// Get the connection string from app settings
string connectionString = ConfigurationManager.AppSettings["StorageConnectionString"];

// Instantiate a QueueClient which will be used to manipulate the queue
QueueClient queueClient = new QueueClient(connectionString, queueName);

if (queueClient.Exists())
{
    // Get the next message
    QueueMessage[] retrievedMessage = queueClient.ReceiveMessages();

    // Process (i.e. print) the message in less than 30 seconds
    Console.WriteLine($"Dequeued message: '{retrievedMessage[0].Body}'");

    // Delete the message
    queueClient.DeleteMessage(retrievedMessage[0].MessageId, retrievedMessage[0].PopReceipt);

}
```

### Lấy độ dài hàng đợi

Bạn có thể ước tính số lượng thông điệp trong một hàng đợi. Phương thức `GetProperties` trả về các thuộc tính hàng đợi bao gồm số lượng thông điệp. Thuộc tính `ApproximateMessagesCount` chứa số lượng thông điệp gần đúng trong hàng đợi. Con số này không thấp hơn số lượng thông điệp thực tế trong hàng đợi, nhưng có thể cao hơn.

```csharp
/// Instantiate a QueueClient which will be used to manipulate the queue
QueueClient queueClient = new QueueClient(connectionString, queueName);

if (queueClient.Exists())
{
    QueueProperties properties = queueClient.GetProperties();

    // Retrieve the cached approximate message count.
    int cachedMessagesCount = properties.ApproximateMessagesCount;

    // Display number of messages.
    Console.WriteLine($"Number of messages in queue: {cachedMessagesCount}");

}
```

### Xóa một hàng đợi

Để xóa một hàng đợi và tất cả các thông điệp chứa trong đó, hãy gọi phương thức `Delete` trên đối tượng hàng đợi.

```csharp
/// Get the connection string from app settings
string connectionString = ConfigurationManager.AppSettings["StorageConnectionString"];

// Instantiate a QueueClient which will be used to manipulate the queue
QueueClient queueClient = new QueueClient(connectionString, queueName);

if (queueClient.Exists())
{
    // Delete the queue
    queueClient.Delete();
}
```
