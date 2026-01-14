# Danh tính được quản lý

## Triển khai danh tính được quản lý

Một thách thức chung đối với các nhà phát triển là việc quản lý các bí mật và thông tin xác thực được sử dụng để bảo mật giao tiếp giữa các thành phần khác nhau tạo nên một giải pháp. Danh tính được quản lý loại bỏ nhu cầu các nhà phát triển phải quản lý thông tin xác thực.

### Khám phá danh tính được quản lý

Trong khi các nhà phát triển có thể lưu trữ bí mật một cách an toàn trong Azure Key Vault, các dịch vụ cần một cách để truy cập Azure Key Vault. Danh tính được quản lý cung cấp một danh tính được quản lý tự động trong Microsoft Entra ID để các ứng dụng sử dụng khi kết nối với các tài nguyên hỗ trợ xác thực Microsoft Entra. Các ứng dụng có thể sử dụng danh tính được quản lý để lấy mã thông báo Microsoft Entra mà không cần phải quản lý bất kỳ thông tin xác thực nào.

#### Các loại danh tính được quản lý

Có hai loại danh tính được quản lý:

- Một **danh tính được quản lý do hệ thống gán** được bật trực tiếp trên một phiên bản dịch vụ Azure. Khi danh tính được bật, Azure tạo một danh tính cho phiên bản trong đối tượng thuê Microsoft Entra được tin cậy bởi đăng ký của phiên bản đó. Sau khi danh tính được tạo, thông tin xác thực được cấp phát cho phiên bản. Vòng đời của một danh tính do hệ thống gán được gắn trực tiếp với phiên bản dịch vụ Azure mà nó được bật. Nếu phiên bản bị xóa, Azure tự động dọn dẹp thông tin xác thực và danh tính trong Microsoft Entra ID.
- Một **danh tính được quản lý do người dùng gán** được tạo dưới dạng một tài nguyên Azure độc lập. Thông qua một quy trình tạo, Azure tạo một danh tính trong đối tượng thuê Microsoft Entra được tin cậy bởi đăng ký đang sử dụng. Sau khi danh tính được tạo, danh tính có thể được gán cho một hoặc nhiều phiên bản dịch vụ Azure. Vòng đời của một danh tính do người dùng gán được quản lý riêng biệt với vòng đời của các phiên bản dịch vụ Azure mà nó được gán.

Về mặt nội bộ, danh tính được quản lý là các hiệu trưởng dịch vụ có một loại đặc biệt, bị khóa để chỉ được sử dụng với các tài nguyên Azure. Khi danh tính được quản lý bị xóa, hiệu trưởng dịch vụ tương ứng sẽ tự động bị xóa.

#### Đặc điểm của danh tính được quản lý

Bảng sau làm nổi bật một số khác biệt chính giữa hai loại danh tính được quản lý.

| Thuộc tính                        | Danh tính được quản lý do hệ thống gán                                                                                                        | Danh tính được quản lý do người dùng gán                                                                                   |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Tạo                               | Được tạo như một phần của tài nguyên Azure (ví dụ: một máy ảo Azure hoặc Azure App Service)                                                   | Được tạo dưới dạng một tài nguyên Azure độc lập                                                                            |
| Vòng đời                          | Chia sẻ vòng đời với tài nguyên Azure mà danh tính được quản lý được tạo cùng. Khi tài nguyên cha bị xóa, danh tính được quản lý cũng bị xóa. | Vòng đời độc lập. Phải được xóa một cách rõ ràng.                                                                          |
| Chia sẻ giữa các tài nguyên Azure | Không thể chia sẻ, nó chỉ có thể được liên kết với một tài nguyên Azure duy nhất.                                                             | Có thể chia sẻ. Cùng một danh tính được quản lý do người dùng gán có thể được liên kết với nhiều hơn một tài nguyên Azure. |

Sau đây là các trường hợp sử dụng phổ biến cho danh tính được quản lý:

- Danh tính được quản lý do hệ thống gán

  - Khối lượng công việc chứa trong một tài nguyên Azure duy nhất.
  - Khối lượng công việc cần danh tính độc lập.
  - Ví dụ, một ứng dụng chạy trên một máy ảo duy nhất.

- Danh tính được quản lý do người dùng gán

  - Khối lượng công việc chạy trên nhiều tài nguyên và có thể chia sẻ một danh tính duy nhất.
  - Khối lượng công việc cần ủy quyền trước cho một tài nguyên an toàn, như một phần của quy trình cấp phép.
  - Khối lượng công việc nơi các tài nguyên được tái chế thường xuyên, nhưng các quyền phải nhất quán.
  - Ví dụ, một khối lượng công việc nơi nhiều máy ảo cần truy cập cùng một tài nguyên.

#### Khi nào nên sử dụng danh tính được quản lý

Hình ảnh sau đây cung cấp một cái nhìn tổng quan về các kịch bản hỗ trợ sử dụng danh tính được quản lý. Ví dụ, bạn có thể sử dụng danh tính được quản lý nếu bạn muốn xây dựng một ứng dụng sử dụng Azure App Services truy cập Azure Storage mà không cần phải quản lý bất kỳ thông tin xác thực nào.

![Image showing a list of sources that gain access to targets through Microsoft Entra ID.](https://learn.microsoft.com/en-us/training/wwl-azure/implement-managed-identities/media/managed-identities-use-case.png)

#### Các dịch vụ Azure nào hỗ trợ danh tính được quản lý?

Danh tính được quản lý cho tài nguyên Azure có thể được sử dụng để xác thực với các dịch vụ hỗ trợ xác thực Microsoft Entra. Để có danh sách các dịch vụ Azure hỗ trợ tính năng danh tính được quản lý cho tài nguyên Azure, hãy truy cập [Các dịch vụ hỗ trợ danh tính được quản lý cho tài nguyên Azure](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/services-support-msi).

Phần còn lại của mô-đun này sử dụng các máy ảo Azure trong các ví dụ, nhưng các khái niệm tương tự và các hành động tương tự có thể được áp dụng cho bất kỳ tài nguyên nào trong Azure hỗ trợ xác thực Microsoft Entra.

### Khám phá luồng xác thực của danh tính được quản lý

Trong đơn vị này, bạn sẽ tìm hiểu cách các danh tính được quản lý hoạt động với các máy ảo Azure. Dưới đây là các luồng chi tiết cách hai loại danh tính được quản lý hoạt động với một máy ảo Azure.

#### Cách một danh tính được quản lý do hệ thống gán hoạt động với một máy ảo Azure

1. Azure Resource Manager nhận một yêu cầu để bật danh tính được quản lý do hệ thống gán trên một máy ảo.

1. Azure Resource Manager tạo một hiệu trưởng dịch vụ trong Microsoft Entra ID cho danh tính của máy ảo. Hiệu trưởng dịch vụ được tạo trong đối tượng thuê Microsoft Entra được tin cậy bởi đăng ký.

1. Azure Resource Manager cấu hình danh tính trên máy ảo bằng cách cập nhật điểm cuối Azure Instance Metadata Service với ID máy khách và chứng chỉ của hiệu trưởng dịch vụ.

1. Sau khi máy ảo có một danh tính, hãy sử dụng thông tin hiệu trưởng dịch vụ để cấp quyền truy cập của máy ảo vào các tài nguyên Azure. Để gọi Azure Resource Manager, hãy sử dụng kiểm soát truy cập dựa trên vai trò trong Microsoft Entra ID để gán vai trò thích hợp cho hiệu trưởng dịch vụ của máy ảo. Để gọi Key Vault, hãy cấp quyền truy cập mã của bạn vào bí mật hoặc khóa cụ thể trong Key Vault.

1. Mã của bạn đang chạy trên máy ảo có thể yêu cầu mã thông báo từ điểm cuối dịch vụ Azure Instance Metadata, chỉ có thể truy cập từ bên trong máy ảo: `http://169.254.169.254/metadata/identity/oauth2/token`

1. Một lệnh gọi được thực hiện đến Microsoft Entra ID để yêu cầu mã thông báo truy cập (như được chỉ định trong bước 5) bằng cách sử dụng ID máy khách và chứng chỉ được cấu hình trong bước 3. Microsoft Entra ID trả về một mã thông báo truy cập JSON Web Token (JWT).

1. Mã của bạn gửi mã thông báo truy cập trong một lệnh gọi đến một dịch vụ hỗ trợ xác thực Microsoft Entra.

#### Cách một danh tính được quản lý do người dùng gán hoạt động với một máy ảo Azure

1. Azure Resource Manager nhận một yêu cầu để tạo một danh tính được quản lý do người dùng gán.

1. Azure Resource Manager tạo một hiệu trưởng dịch vụ trong Microsoft Entra ID cho danh tính được quản lý do người dùng gán. Hiệu trưởng dịch vụ được tạo trong đối tượng thuê Microsoft Entra được tin cậy bởi đăng ký.

1. Azure Resource Manager nhận một yêu cầu để cấu hình danh tính được quản lý do người dùng gán trên một máy ảo và cập nhật điểm cuối danh tính Azure Instance Metadata Service với ID máy khách và chứng chỉ của hiệu trưởng dịch vụ danh tính được quản lý do người dùng gán.

1. Sau khi danh tính được quản lý do người dùng gán được tạo, hãy sử dụng thông tin hiệu trưởng dịch vụ để cấp quyền truy cập của danh tính vào các tài nguyên Azure. Để gọi Azure Resource Manager, hãy sử dụng kiểm soát truy cập dựa trên vai trò trong Microsoft Entra ID để gán vai trò thích hợp cho hiệu trưởng dịch vụ của danh tính được gán người dùng. Để gọi Key Vault, hãy cấp quyền truy cập mã của bạn vào bí mật hoặc khóa cụ thể trong Key Vault.

   :information_source: Bạn cũng có thể thực hiện bước này trước bước 3.

1. Mã của bạn đang chạy trên máy ảo có thể yêu cầu mã thông báo từ điểm cuối danh tính Dịch vụ siêu dữ liệu phiên bản Azure, chỉ có thể truy cập từ bên trong máy ảo: `http://169.254.169.254/metadata/identity/oauth2/token`

1. Một lệnh gọi được thực hiện đến Microsoft Entra ID để yêu cầu mã thông báo truy cập (như được chỉ định trong bước 5) bằng cách sử dụng ID máy khách và chứng chỉ được cấu hình trong bước 3. Microsoft Entra ID trả về một mã thông báo truy cập JSON Web Token (JWT).

1. Mã của bạn gửi mã thông báo truy cập trong một lệnh gọi đến một dịch vụ hỗ trợ xác thực Microsoft Entra.

### Cấu hình danh tính được quản lý

Bạn có thể cấu hình một máy ảo Azure với một danh tính được quản lý trong hoặc sau khi tạo máy ảo. Các ví dụ CLI hiển thị các lệnh cho cả danh tính do hệ thống gán và do người dùng gán được sử dụng trong đơn vị này.

#### Danh tính được quản lý do hệ thống gán

Để tạo, hoặc bật, một máy ảo Azure với danh tính được quản lý do hệ thống gán, tài khoản của bạn cần vai trò **Người đóng góp máy ảo**. Không yêu cầu thêm vai trò thư mục Microsoft Entra nào khác.

##### Bật danh tính được quản lý do hệ thống gán trong quá trình tạo máy ảo Azure

Ví dụ sau tạo một máy ảo có tên myVM với một danh tính được quản lý do hệ thống gán, như được yêu cầu bởi tham số `--assign-identity`, với `--role` và `--scope` được chỉ định. Các tham số `--admin-username` và `--admin-password` chỉ định tên người dùng và mật khẩu quản trị viên để đăng nhập máy ảo. Cập nhật các giá trị này cho phù hợp với môi trường của bạn:

```sh
az vm create --resource-group myResourceGroup \
    --name myVM --image win2016datacenter \
    --generate-ssh-keys \
    --assign-identity \
    --role contributor \
    --scope mySubscription \
    --admin-username azureuser \
    --admin-password myPassword12
```

##### Bật danh tính được quản lý do hệ thống gán trên một máy ảo Azure hiện có

Sử dụng lệnh `az vm identity assign` để gán danh tính do hệ thống gán cho một máy ảo hiện có:

```sh
az vm identity assign -g myResourceGroup -n myVm
```

#### Danh tính được quản lý do người dùng gán

Để gán một danh tính do người dùng gán cho một máy ảo trong quá trình tạo của nó, tài khoản của bạn cần vai trò **Người đóng góp máy ảo** và **Người vận hành danh tính được quản lý**. Không yêu cầu vai trò thư mục Microsoft Entra nào khác.

Việc bật danh tính được quản lý do người dùng gán là một quy trình hai bước:

1. Tạo danh tính do người dùng gán
2. Gán danh tính cho một máy ảo

##### Tạo một danh tính do người dùng gán

Tạo một danh tính được quản lý do người dùng gán bằng cách sử dụng `az identity create`. Tham số `-g` chỉ định nhóm tài nguyên nơi danh tính được quản lý do người dùng gán được tạo và tham số `-n` chỉ định tên của nó.

```sh
az identity create -g myResourceGroup -n myUserAssignedIdentity
```

##### Gán một danh tính được quản lý do người dùng gán trong quá trình tạo máy ảo Azure

Ví dụ sau tạo một máy ảo được liên kết với danh tính do người dùng gán mới, như được chỉ định bởi tham số `--assign-identity`, với `--role` và `--scope` đã cho.

```sh
az vm create \
--resource-group <RESOURCE GROUP> \
--name <VM NAME> \
--image UbuntuLTS \
--admin-username <USER NAME> \
--admin-password <PASSWORD> \
--assign-identity <USER ASSIGNED IDENTITY NAME> \
--role <ROLE> \
--scope <SUBSCRIPTION>
```

##### Gán một danh tính được quản lý do người dùng gán cho một máy ảo Azure hiện có

Gán danh tính do người dùng gán cho máy ảo của bạn bằng cách sử dụng `az vm identity assign`.

```sh
az vm identity assign \
    -g <RESOURCE GROUP> \
    -n <VM NAME> \
    --identities <USER ASSIGNED IDENTITY>
```

#### Các SDK Azure với hỗ trợ danh tính được quản lý cho tài nguyên Azure

Azure hỗ trợ nhiều nền tảng lập trình thông qua một loạt các [SDK Azure](https://azure.microsoft.com/downloads). Một số trong số chúng đã được cập nhật để hỗ trợ danh tính được quản lý cho tài nguyên Azure và cung cấp các mẫu tương ứng để minh họa cách sử dụng.

| SDK     | Mẫu                                                                                                                                                                                |
| ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| .NET    | [Quản lý tài nguyên từ một máy ảo được bật danh tính được quản lý cho tài nguyên Azure](https://github.com/Azure-Samples/aad-dotnet-manage-resources-from-vm-with-msi)             |
| Java    | [Quản lý lưu trữ từ một máy ảo được bật danh tính được quản lý cho tài nguyên Azure](https://github.com/Azure-Samples/compute-java-manage-resources-from-vm-with-msi-in-aad-group) |
| Node.js | [Tạo một máy ảo với danh tính được quản lý do hệ thống gán được bật](https://azure.microsoft.com/resources/samples/compute-node-msi-vm/)                                           |
| Python  | [Tạo một máy ảo với danh tính được quản lý do hệ thống gán được bật](https://azure.microsoft.com/resources/samples/compute-python-msi-vm/)                                         |
| Ruby    | [Tạo máy ảo Azure với danh tính được gán hệ thống được bật](https://github.com/Azure-Samples/compute-ruby-msi-vm/)                                                                 |

### Lấy mã thông báo truy cập

Một ứng dụng máy khách có thể yêu cầu mã thông báo truy cập chỉ dành cho ứng dụng của danh tính được quản lý cho tài nguyên Azure để truy cập một tài nguyên nhất định. Mã thông báo dựa trên hiệu trưởng dịch vụ của danh tính được quản lý cho tài nguyên Azure. Phương pháp khuyến nghị là sử dụng `DefaultAzureCredential`.

Thư viện Azure Identity hỗ trợ loại `DefaultAzureCredential`. `DefaultAzureCredential` tự động cố gắng xác thực thông qua nhiều cơ chế, bao gồm các biến môi trường hoặc đăng nhập tương tác. Loại thông tin xác thực có thể được sử dụng trong môi trường phát triển của bạn bằng cách sử dụng thông tin xác thực của riêng bạn. Nó cũng có thể được sử dụng trong môi trường Azure sản xuất của bạn bằng cách sử dụng một danh tính được quản lý. Không cần thay đổi mã khi bạn triển khai ứng dụng của mình.

:information_source: `DefaultAzureCredential` nhằm mục đích đơn giản hóa việc bắt đầu với SDK bằng cách xử lý các kịch bản phổ biến với các hành vi mặc định hợp lý. Các nhà phát triển muốn kiểm soát nhiều hơn hoặc kịch bản của họ không được phục vụ bởi các cài đặt mặc định nên sử dụng các loại thông tin xác thực khác.

`DefaultAzureCredential` cố gắng xác thực thông qua các cơ chế sau, theo thứ tự này, dừng lại khi một cơ chế thành công:

1. **Môi trường** - `DefaultAzureCredential` đọc thông tin tài khoản được chỉ định thông qua các biến môi trường và sử dụng nó để xác thực.
1. **Danh tính được quản lý** - Nếu ứng dụng được triển khai đến một máy chủ Azure có bật Danh tính được quản lý, `DefaultAzureCredential` sẽ xác thực với tài khoản đó.
1. **Visual Studio** - Nếu nhà phát triển đã xác thực thông qua Visual Studio, `DefaultAzureCredential` sẽ xác thực với tài khoản đó.
1. **Azure CLI** - Nếu nhà phát triển đã xác thực một tài khoản thông qua lệnh `az login` của Azure CLI, `DefaultAzureCredential` sẽ xác thực với tài khoản đó. Người dùng Visual Studio Code có thể xác thực môi trường phát triển của họ bằng Azure CLI.
1. **Azure PowerShell** - Nếu nhà phát triển đã xác thực một tài khoản thông qua lệnh `Connect-AzAccount` của Azure PowerShell, `DefaultAzureCredential` sẽ xác thực với tài khoản đó.
1. **Trình duyệt tương tác** - Nếu được bật, `DefaultAzureCredential` sẽ tương tác xác thực nhà phát triển thông qua trình duyệt mặc định của hệ thống hiện tại. Theo mặc định, loại thông tin xác thực này bị tắt.

#### Ví dụ

Các ví dụ sau đây sử dụng Azure Identity SDK có thể được thêm vào một dự án bằng lệnh này:

```sh
dotnet add package Azure.Identity
```

##### Xác thực với DefaultAzureCredential

Ví dụ này minh họa việc xác thực `SecretClient` từ thư viện máy khách [Azure.Security.KeyVault.Secrets](https://github.com/Azure/azure-sdk-for-net/tree/Azure.Identity_1.8.2/sdk/keyvault/Azure.Security.KeyVault.Secrets) bằng cách sử dụng `DefaultAzureCredential`.

```csharp
// Create a secret client using the DefaultAzureCredential
var client = new SecretClient(new Uri("https://myvault.vault.azure.net/"), new DefaultAzureCredential());
```

##### Chỉ định danh tính được quản lý do người dùng gán với `DefaultAzureCredential`

Ví dụ này minh họa việc cấu hình `DefaultAzureCredential` để xác thực một danh tính do người dùng gán khi được triển khai đến một máy chủ Azure. Sau đó, nó xác thực một `BlobClient` từ thư viện máy khách [Azure.Storage.Blobs](https://github.com/Azure/azure-sdk-for-net/tree/Azure.Identity_1.8.2/sdk/storage/Azure.Storage.Blobs) bằng thông tin xác thực.

```csharp
// When deployed to an azure host, the default azure credential will authenticate the specified user assigned managed identity.

string userAssignedClientId = "<your managed identity client Id>";
var credential = new DefaultAzureCredential(new DefaultAzureCredentialOptions { ManagedIdentityClientId = userAssignedClientId });

var blobClient = new BlobClient(new Uri("https://myaccount.blob.core.windows.net/mycontainer/myblob"), credential);
```

##### Định nghĩa một luồng xác thực tùy chỉnh với `ChainedTokenCredential`

Trong khi `DefaultAzureCredential` thường là cách nhanh nhất để bắt đầu phát triển ứng dụng cho Azure, người dùng nâng cao hơn có thể muốn tùy chỉnh các thông tin xác thực được xem xét khi xác thực. `ChainedTokenCredential` cho phép người dùng kết hợp nhiều phiên bản thông tin xác thực để định nghĩa một chuỗi thông tin xác thực tùy chỉnh. Ví dụ này minh họa việc tạo một `ChainedTokenCredential` cố gắng xác thực bằng danh tính được quản lý, và quay lại xác thực thông qua Azure CLI nếu danh tính được quản lý không khả dụng trong môi trường hiện tại. Thông tin xác thực sau đó được sử dụng để xác thực một `EventHubProducerClient` từ thư viện máy khách [Azure.Messaging.EventHubs](https://github.com/Azure/azure-sdk-for-net/tree/Azure.Identity_1.8.2/sdk/eventhub/Azure.Messaging.EventHubs).

```csharp
// Authenticate using managed identity if it is available; otherwise use the Azure CLI to authenticate.

var credential = new ChainedTokenCredential(new ManagedIdentityCredential(), new AzureCliCredential());

var eventHubProducerClient = new EventHubProducerClient("myeventhub.eventhubs.windows.net", "myhubpath", credential);
```
