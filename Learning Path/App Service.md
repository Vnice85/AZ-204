# Azure App Service

## Khám phá Azure App Service

Tìm hiểu về các thành phần chính của Azure App Service và cách App Service có thể giúp bạn tạo, duy trì và triển khai các ứng dụng web hiệu quả hơn.

### Khám phá Azure App Service

Azure App Service là một dịch vụ dựa trên HTTP để lưu trữ các ứng dụng web, REST API và back end di động. Bạn có thể phát triển bằng ngôn ngữ lập trình hoặc framework yêu thích của mình. Các ứng dụng chạy và mở rộng dễ dàng trên cả môi trường dựa trên Windows và Linux.

#### Hỗ trợ tự động điều chỉnh tỷ lệ tích hợp sẵn

Khả năng scale up/down hoặc scale out/in được tích hợp sẵn trong Azure App Service. Tùy thuộc vào việc sử dụng ứng dụng web, bạn có thể scale up/down các tài nguyên của máy chủ lưu trữ ứng dụng web của bạn. Tài nguyên bao gồm số lượng core hoặc lượng RAM khả dụng. Scale out/in là khả năng tăng hoặc giảm số lượng phiên bản máy đang chạy ứng dụng web của bạn.

#### Hỗ trợ Container

Với Azure App Service, bạn có thể triển khai và chạy các ứng dụng web được container hóa trên Windows và Linux. Bạn có thể kéo các image container từ Azure Container Registry riêng tư hoặc Docker Hub. Azure App Service cũng hỗ trợ các ứng dụng đa container, Windows containers và Docker Compose để điều phối các phiên bản container.

#### Hỗ trợ tích hợp/triển khai liên tục

Azure portal cung cấp tích hợp và triển khai liên tục (continuous integration and deployment) sẵn có với Azure DevOps Services, GitHub, Bitbucket, FTP hoặc kho lưu trữ Git cục bộ trên máy phát triển của bạn. Kết nối ứng dụng web của bạn với bất kỳ nguồn nào ở trên và App Service sẽ thực hiện phần còn lại cho bạn bằng cách tự động đồng bộ hóa code và mọi thay đổi trong tương lai vào ứng dụng web. Tích hợp và triển khai liên tục cho các ứng dụng web được container hóa cũng được hỗ trợ bằng Azure Container Registry hoặc Docker Hub.

#### Deployment slots

Khi triển khai một ứng dụng web, bạn có thể sử dụng một deployment slot riêng biệt thay vì production slot mặc định khi bạn đang chạy ở App Service Plan tier Standard trở lên. Deployment slot là các ứng dụng đang hoạt động với các tên máy chủ riêng. Nội dung ứng dụng và các yếu tố cấu hình có thể được hoán đổi giữa hai deployment slot, bao gồm production slot.

#### App Service trên Linux

App Service cũng có thể lưu trữ các ứng dụng web nguyên bản trên Linux cho các ngăn xếp ứng dụng được hỗ trợ. Nó cũng có thể chạy các custom Linux containers (còn được gọi là _Web App for Containers_). App Service trên Linux hỗ trợ nhiều image tích hợp sẵn dành riêng cho ngôn ngữ. Chỉ cần triển khai code của bạn. Các ngôn ngữ và framework được hỗ trợ bao gồm: .NET Core, Java (Tomcat, JBoss EAP hoặc Java SE với một web server nhúng), Node.js, Python và PHP. Nếu runtime mà ứng dụng của bạn yêu cầu không được hỗ trợ trong các image tích hợp sẵn, bạn có thể triển khai nó bằng một custom container.

Các ngôn ngữ và các phiên bản được hỗ trợ của chúng được cập nhật thường xuyên. Bạn có thể truy xuất danh sách hiện tại bằng cách sử dụng lệnh sau trong Cloud Shell.

```sh
az webapp list-runtimes --os-type linux
```

##### Hạn chế

App Service trên Linux có một số hạn chế:

- App Service trên Linux không được hỗ trợ trên Shared pricing tier.
- Azure portal chỉ hiển thị các tính năng hiện đang hoạt động cho các ứng dụng Linux. Khi các tính năng được kích hoạt, chúng sẽ được kích hoạt trên portal.
- Khi được triển khai thành các image tích hợp sẵn, code và nội dung của bạn được cấp phát một storage volume cho nội dung web, được hỗ trợ bởi Azure Storage. Độ trễ đĩa của volume này cao hơn và thay đổi nhiều hơn so với độ trễ của filesystem của container. Các ứng dụng yêu cầu truy cập chỉ đọc nặng vào các tệp nội dung có thể hưởng lợi từ tùy chọn custom container, tùy chọn này đặt các tệp trong filesystem của container thay vì trên content volume.

#### App Service Environment

App Service Environment là một tính năng của Azure App Service cung cấp môi trường hoàn toàn biệt lập và chuyên dụng để chạy các ứng dụng App Service. Nó cung cấp bảo mật được cải thiện ở quy mô lớn.

Không giống như dịch vụ App Service, nơi hạ tầng hỗ trợ được chia sẻ, với App Service Environment, compute được dành riêng cho một khách hàng duy nhất. Để biết thêm thông tin về sự khác biệt giữa App Service Environment và App Service, hãy xem [bài so sánh](https://learn.microsoft.com/en-us/azure/app-service/environment/ase-multi-tenant-comparison).

### Khám phá các App Service plan của Azure

Trong App Service, một ứng dụng luôn chạy trong một _App Service plan_. Một App Service plan định nghĩa một tập hợp các tài nguyên tính toán để một ứng dụng web chạy. Một hoặc nhiều ứng dụng có thể được cấu hình để chạy trên cùng một tài nguyên tính toán (hoặc trong cùng một App Service plan).

Khi bạn tạo một App Service plan trong một region nhất định (ví dụ: West Europe), một tập hợp các tài nguyên tính toán được tạo cho plan đó trong region đó. Bất kỳ ứng dụng nào bạn đặt vào App Service plan này đều chạy trên các tài nguyên tính toán này như được định nghĩa bởi App Service plan của bạn. Mỗi App Service plan định nghĩa:

- Hệ điều hành (Windows, Linux)
- Region (West US, East US, v.v.)
- Số lượng VM instances
- Kích thước VM instances (Small, Medium, Large)
- Pricing tier (Free, Shared, Basic, Standard, Premium, PremiumV2, PremiumV3, Isolated, IsolatedV2)

_Pricing tier_ của một App Service plan xác định các tính năng App Service mà bạn nhận được và chi phí bạn phải trả cho plan. Có một vài loại pricing tier:

- **Shared compute**: **Free** và **Shared**, hai tier cơ bản, chạy một ứng dụng trên cùng một Azure VM như các ứng dụng App Service khác, bao gồm cả các ứng dụng của khách hàng khác. Các tier này cấp phát CPU quotas cho mỗi ứng dụng chạy trên các tài nguyên được chia sẻ và các tài nguyên không thể scale out.
- **Dedicated compute**: Các tier **Basic**, **Standard**, **Premium**, **PremiumV2** và **PremiumV3** chạy các ứng dụng trên các Azure VM chuyên dụng. Chỉ các ứng dụng trong cùng một App Service plan chia sẻ cùng tài nguyên tính toán. Tier càng cao, càng có nhiều VM instance khả dụng cho bạn để scale-out.
- **Isolated**: Các tier **Isolated** và **IsolatedV2** chạy các Azure VM chuyên dụng trên các Azure Virtual Networks chuyên dụng. Nó cung cấp khả năng cách ly mạng trên nền tảng cách ly tính toán cho các ứng dụng của bạn. Nó cung cấp khả năng scale-out tối đa.

:information_source: Các hosting plan App Service Free và Shared (preview) là các tier cơ bản chạy trên cùng các Azure virtual machine như các ứng dụng App Service khác. Một số ứng dụng có thể thuộc về các khách hàng khác. Các tier này chỉ được dùng cho mục đích phát triển và thử nghiệm.

#### Cách ứng dụng của tôi chạy và scale

Trong các tier **Free** và **Shared**, một ứng dụng nhận được CPU minutes trên một shared VM instance và không thể scale out. Trong các tier khác, một ứng dụng chạy và scale như sau:

- Một ứng dụng chạy trên tất cả các VM instance được cấu hình trong App Service plan.
- Nếu nhiều ứng dụng nằm trong cùng một App Service plan, tất cả chúng đều chia sẻ cùng các VM instance.
- Nếu bạn có nhiều deployment slot cho một ứng dụng, tất cả các deployment slot cũng chạy trên cùng các VM instance.
- Nếu bạn bật diagnostic logs, thực hiện backups hoặc chạy WebJobs, chúng cũng sử dụng CPU cycles và memory trên các VM instance này.

Theo cách này, App Service plan là **đơn vị scale** của các ứng dụng App Service. Nếu plan được cấu hình để chạy năm VM instance, thì tất cả các ứng dụng trong plan đều chạy trên tất cả năm instance. Nếu plan được cấu hình cho autoscaling, thì tất cả các ứng dụng trong plan được scale out cùng nhau dựa trên các cài đặt autoscale.

#### Điều gì xảy ra nếu ứng dụng của tôi cần nhiều khả năng hoặc tính năng hơn

App Service plan của bạn có thể được scale up và down bất cứ lúc nào. Điều đó đơn giản như việc thay đổi pricing tier của plan. Nếu ứng dụng của bạn nằm trong cùng một App Service plan với các ứng dụng khác, bạn có thể muốn cải thiện hiệu suất của ứng dụng bằng cách cách ly các tài nguyên tính toán. Bạn có thể thực hiện bằng cách di chuyển ứng dụng sang một App Service plan riêng biệt.

Bạn có thể tiết kiệm tiền bằng cách đặt nhiều ứng dụng vào một App Service plan. Tuy nhiên, vì các ứng dụng trong cùng một App Service plan đều chia sẻ cùng các tài nguyên tính toán, bạn cần hiểu dung lượng của App Service plan hiện có và tải dự kiến cho ứng dụng mới.

Cách ly ứng dụng của bạn vào một App Service plan mới khi:

- Ứng dụng tiêu tốn nhiều tài nguyên.
- Bạn muốn scale ứng dụng độc lập với các ứng dụng khác trong plan hiện có.
- Ứng dụng cần tài nguyên ở một geographical region khác.

Bằng cách này, bạn có thể cấp phát một tập hợp tài nguyên mới cho ứng dụng của mình và kiểm soát tốt hơn các ứng dụng của bạn.

### Triển khai lên App Service

Mỗi nhóm phát triển có những yêu cầu riêng có thể khiến việc triển khai một deployment pipeline hiệu quả trở nên khó khăn trên bất kỳ dịch vụ đám mây nào. App Service hỗ trợ cả triển khai tự động và thủ công.

#### Triển khai tự động

Triển khai tự động, hoặc continuous deployment, là một quy trình được sử dụng để đẩy các tính năng mới và sửa lỗi theo một mẫu nhanh chóng và lặp lại với tác động tối thiểu đến người dùng cuối.

Azure hỗ trợ triển khai tự động trực tiếp từ một số nguồn. Các tùy chọn sau có sẵn:

- **Azure DevOps Services**: Bạn có thể đẩy code của mình lên Azure DevOps Services, xây dựng code của mình trên đám mây, chạy các thử nghiệm, tạo một bản release từ code và cuối cùng, đẩy code của mình lên một Azure Web App.
- **GitHub**: Azure hỗ trợ triển khai tự động trực tiếp từ GitHub. Khi bạn kết nối kho lưu trữ GitHub của mình với Azure để triển khai tự động, mọi thay đổi bạn đẩy lên branch production trên GitHub sẽ tự động được triển khai cho bạn.
- **Bitbucket**: Tương tự như GitHub, bạn có thể cấu hình triển khai tự động với Bitbucket.

#### Triển khai thủ công

Có một vài tùy chọn mà bạn có thể sử dụng để đẩy code của mình lên Azure theo cách thủ công:

- **Git**: Các ứng dụng web App Service có một Git URL mà bạn có thể thêm làm remote repository. Đẩy lên remote repository sẽ triển khai ứng dụng của bạn.
- **CLI**: `webapp up` là một tính năng của command-line interface `az` đóng gói ứng dụng của bạn và triển khai nó. Không giống như các phương pháp triển khai khác, `az webapp up` có thể tạo một App Service web app mới cho bạn.
- **Zip deploy**: Sử dụng `curl` hoặc một tiện ích HTTP tương tự để gửi một tệp ZIP chứa các tệp ứng dụng của bạn tới App Service.
- **FTP/S**: FTP hoặc FTPS là một cách truyền thống để đẩy code của bạn lên nhiều môi trường lưu trữ, bao gồm App Service.

#### Sử dụng deployment slot

Bất cứ khi nào có thể, hãy sử dụng deployment slot khi triển khai một bản dựng production mới. Khi sử dụng Standard App Service Plan tier trở lên, bạn có thể triển khai ứng dụng của mình vào môi trường staging và sau đó hoán đổi staging và production slot. Thao tác hoán đổi sẽ làm ấm các worker instance cần thiết để phù hợp với quy mô production của bạn, do đó loại bỏ thời gian ngừng hoạt động.

##### Triển khai code liên tục

Nếu project của bạn chỉ định các branch để testing, QA và staging, thì mỗi branch đó nên được triển khai liên tục vào một staging slot. Điều này cho phép các bên liên quan của bạn dễ dàng đánh giá và kiểm tra branch đã triển khai.

##### Triển khai container liên tục

Đối với custom containers từ Azure Container Registry hoặc các container registry khác, hãy triển khai image vào một staging slot và hoán đổi vào production để ngăn chặn thời gian ngừng hoạt động. Tự động hóa phức tạp hơn so với triển khai code vì bạn phải đẩy image lên một container registry và cập nhật image tag trên webapp.

- **Build và gắn tag image**: Là một phần của build pipeline, hãy gắn tag image bằng git commit ID, timestamp hoặc thông tin nhận dạng khác. Tốt nhất là không sử dụng tag "latest" mặc định. Nếu không, rất khó để truy tìm code nào hiện đang được triển khai, điều này khiến việc gỡ lỗi trở nên khó khăn hơn nhiều.
- **Đẩy image đã gắn tag**: Sau khi image được build và gắn tag, pipeline sẽ đẩy image lên container registry của chúng tôi. Trong bước tiếp theo, deployment slot sẽ kéo image đã gắn tag từ container registry.
- **Cập nhật deployment slot bằng image tag mới**: Khi thuộc tính này được cập nhật, site sẽ tự động khởi động lại và kéo image container mới.

#### Sidecar containers

Trong Azure App Service, bạn có thể thêm tối đa chín sidecar containers cho mỗi sidecar-enabled custom container app. Sidecar containers cho phép bạn triển khai các dịch vụ và tính năng bổ sung cho ứng dụng container của mình mà không cần gắn chặt chúng với main application container của bạn. Ví dụ: bạn có thể thêm các dịch vụ monitoring, logging, configuration và networking dưới dạng sidecar containers.

Bạn có thể thêm sidecar container thông qua **Deployment Center** trong trang quản lý của ứng dụng.

### Khám phá xác thực và ủy quyền trong App Service

Azure App Service cung cấp hỗ trợ xác thực và ủy quyền tích hợp sẵn. Bạn có thể đăng nhập người dùng và truy cập dữ liệu bằng cách viết ít hoặc không cần code trong ứng dụng web, RESTful API, mobile back end hoặc Azure Functions của bạn.

#### Tại sao nên sử dụng xác thực tích hợp sẵn

Bạn không bắt buộc phải sử dụng App Service để xác thực và ủy quyền. Nhiều web framework được tích hợp các tính năng bảo mật và bạn có thể sử dụng chúng nếu muốn. Nếu bạn cần linh hoạt hơn so với những gì App Service cung cấp, bạn cũng có thể tự viết các tiện ích của riêng mình.

Tính năng xác thực tích hợp sẵn cho App Service và Azure Functions có thể giúp bạn tiết kiệm thời gian và công sức bằng cách cung cấp xác thực sẵn có với các federated identity providers, cho phép bạn tập trung vào phần còn lại của ứng dụng.

- Azure App Service cho phép bạn tích hợp nhiều khả năng xác thực khác nhau vào ứng dụng web hoặc API của mình mà không cần tự triển khai chúng.
- Xác thực được xây dựng trực tiếp vào nền tảng và không yêu cầu bất kỳ ngôn ngữ, SDK, chuyên môn bảo mật hoặc code cụ thể nào.
- Bạn có thể tích hợp với nhiều login providers. Ví dụ: Microsoft Entra ID, Facebook, Google, X.

#### Identity providers

App Service sử dụng federated identity, trong đó một third-party identity provider quản lý user identities và authentication flow cho bạn. Các identity providers sau đây có sẵn theo mặc định:

| Provider                    | Sign-in endpoint              | Hướng dẫn cách làm                                                                                                                        |
| --------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Microsoft Entra             | `/.auth/login/aad`            | [Đăng nhập Microsoft Entra của App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-aad)           |
| Facebook                    | `/.auth/login/facebook`       | [Đăng nhập Facebook của App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-facebook)             |
| Google                      | `/.auth/login/google`         | [Đăng nhập Google của App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-google)                 |
| X                           | `/.auth/login/x`              | [Đăng nhập X của App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-twitter)                     |
| Bất kỳ OpenID Connect provider nào | `/.auth/login/<providerName>` | [Đăng nhập OpenID Connect của App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-openid-connect) |
| GitHub                      | `/.auth/login/github`         | [Đăng nhập GitHub của App Service](https://learn.microsoft.com/en-us/azure/app-service/configure-authentication-provider-github)                 |

Khi bạn cấu hình tính năng này với một trong các providers này, sign-in endpoint của nó sẽ khả dụng để xác thực người dùng và để xác thực authentication tokens từ provider. Bạn có thể cung cấp cho người dùng của mình bất kỳ số lượng tùy chọn đăng nhập nào trong số này.

#### Cách hoạt động

Thành phần middleware xác thực và ủy quyền là một tính năng của nền tảng chạy trên cùng một VM với ứng dụng của bạn. Khi được bật, mọi HTTP request đến đều đi qua nó trước khi được ứng dụng của bạn xử lý.

Middleware của nền tảng xử lý một số điều cho ứng dụng của bạn:

- Xác thực người dùng và client với identity provider đã chỉ định
- Xác thực, lưu trữ và làm mới OAuth tokens do identity provider đã cấu hình cấp
- Quản lý phiên được xác thực
- Chèn thông tin danh tính vào HTTP request headers

Module chạy tách biệt khỏi application code của bạn và có thể được cấu hình bằng cách sử dụng cài đặt Azure Resource Manager hoặc bằng cách sử dụng một configuration file. Không yêu cầu SDK, ngôn ngữ lập trình cụ thể hoặc thay đổi đối với application code của bạn.

:information_source: Trong Linux và container, module xác thực và ủy quyền chạy trong một container riêng biệt, cách ly khỏi application code của bạn. Vì nó không chạy in-process, nên không thể tích hợp trực tiếp với các framework ngôn ngữ cụ thể.

##### Luồng xác thực

Luồng xác thực giống nhau cho tất cả các providers, nhưng khác nhau tùy thuộc vào việc bạn có muốn đăng nhập bằng SDK của provider hay không.

- Không có SDK của provider: Ứng dụng ủy quyền đăng nhập liên kết cho App Service. Việc ủy quyền này thường xảy ra với các ứng dụng trình duyệt, có thể hiển thị trang đăng nhập của provider cho người dùng. Code của server quản lý quá trình đăng nhập và được gọi là _luồng do server điều khiển_ hoặc _luồng server_.
- Với SDK của provider: Ứng dụng đăng nhập người dùng vào provider theo cách thủ công và sau đó gửi authentication token cho App Service để xác thực. Điều này thường xảy ra với các ứng dụng không có trình duyệt, không thể hiển thị trang đăng nhập của provider cho người dùng. Application code quản lý quá trình đăng nhập và được gọi là _luồng do client điều khiển_ hoặc _luồng client_. Điều này áp dụng cho REST API, Azure Functions, JavaScript browser clients và native mobile apps đăng nhập người dùng bằng SDK của provider.

Bảng sau đây cho thấy các bước của luồng xác thực.

| Bước                            | Không có SDK của provider                                                                            | Với SDK của provider                                                                                                                               |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Đăng nhập người dùng                    | Chuyển hướng client đến `/.auth/login/<provider>`                                                   | Client code đăng nhập người dùng trực tiếp bằng SDK của provider và nhận một authentication token. Để biết thông tin, xem tài liệu của provider. |
| Sau khi xác thực             | Provider chuyển hướng client đến `/.auth/login/<provider>/callback`                                 | Client code đăng token từ provider lên `/.auth/login/<provider>` để xác thực.                                                              |
| Thiết lập phiên xác thực | App Service thêm authenticated cookie vào response                                               | App Service trả về authentication token riêng cho client code                                                                                 |
| Cung cấp nội dung đã xác thực     | Client bao gồm authentication cookie trong các request tiếp theo (được trình duyệt tự động xử lý) | Client code trình bày authentication token trong `X-ZUMO-AUTH` header (được Mobile Apps client SDKs tự động xử lý)                            |

Đối với các trình duyệt client, App Service có thể tự động chuyển hướng tất cả người dùng chưa được xác thực đến `/.auth/login/<provider>`. Bạn cũng có thể hiển thị cho người dùng một hoặc nhiều liên kết `/.auth/login/<provider>` để đăng nhập vào ứng dụng của bạn bằng provider mà họ chọn.

##### Hành vi ủy quyền

Trong Azure portal, bạn có thể cấu hình App Service với nhiều hành vi khi một request đến không được xác thực.

- **Cho phép các request chưa được xác thực**: Tùy chọn này trì hoãn việc ủy quyền traffic chưa được xác thực cho application code của bạn. Đối với các request đã xác thực, App Service cũng chuyển thông tin xác thực trong các HTTP headers. Tùy chọn này cung cấp sự linh hoạt hơn trong việc xử lý các request ẩn danh. Nó cho phép bạn trình bày nhiều sign-in providers cho người dùng của bạn.

- **Yêu cầu xác thực**: Tùy chọn này từ chối mọi traffic chưa được xác thực đến ứng dụng của bạn. Việc từ chối này có thể là một hành động chuyển hướng đến một trong các identity providers đã cấu hình. Trong những trường hợp này, trình duyệt client được chuyển hướng đến `/.auth/login/<provider>` cho provider bạn chọn. Nếu request ẩn danh đến từ một native mobile app, response trả về là HTTP 401 Unauthorized. Bạn cũng có thể cấu hình việc từ chối là `HTTP 401 Unauthorized` hoặc `HTTP 403 Forbidden` cho tất cả các request.

  :stop_sign: Việc hạn chế quyền truy cập theo cách này áp dụng cho tất cả các cuộc gọi đến ứng dụng của bạn, điều này có thể không mong muốn đối với các ứng dụng muốn có một trang chủ công khai, như trong nhiều single-page applications.

##### Token store

App Service cung cấp một token store tích hợp sẵn, là một kho lưu trữ các token được liên kết với người dùng của các ứng dụng web, API hoặc native mobile apps của bạn. Khi bạn bật xác thực với bất kỳ provider nào, token store này sẽ ngay lập tức khả dụng cho ứng dụng của bạn.

##### Logging và tracing

Nếu bạn bật application logging, các trace xác thực và ủy quyền được thu thập trực tiếp trong log files của bạn. Nếu bạn thấy một lỗi xác thực mà bạn không mong đợi, bạn có thể dễ dàng tìm thấy tất cả các chi tiết bằng cách xem trong application logs hiện có của mình.

### Khám phá các tính năng mạng của App Service

Theo mặc định, các ứng dụng được lưu trữ trong App Service có thể truy cập trực tiếp qua internet và chỉ có thể truy cập các internet-hosted endpoints. Đối với nhiều ứng dụng, bạn cần kiểm soát inbound và outbound network traffic.

Có hai loại triển khai chính cho Azure App Service:

- Dịch vụ public multitenant lưu trữ các App Service plan trong các SKU định giá Free, Shared, Basic, Standard, Premium, PremiumV2 và PremiumV3.
- App Service Environment (ASE) single-tenant lưu trữ các App Service plan SKU Isolated trực tiếp trong Azure virtual network của bạn.

#### Tính năng mạng của App Service multitenant

Azure App Service là một hệ thống phân tán. Các role xử lý các HTTP hoặc HTTPS request đến được gọi là _front ends_. Các role xử lý customer workload được gọi là _workers_. Tất cả các role trong một triển khai App Service tồn tại trong một multitenant network. Vì có nhiều khách hàng khác nhau trong cùng một App Service scale unit, bạn không thể kết nối App Service network trực tiếp với network của bạn.

Thay vì kết nối các network, bạn cần các tính năng để xử lý các khía cạnh khác nhau của giao tiếp ứng dụng. Các tính năng xử lý các request đến ứng dụng của bạn không thể được sử dụng để giải quyết các vấn đề khi bạn thực hiện các cuộc gọi từ ứng dụng của bạn. Tương tự, các tính năng giải quyết các vấn đề cho các cuộc gọi từ ứng dụng của bạn không thể được sử dụng để giải quyết các vấn đề đến ứng dụng của bạn.

| Tính năng inbound     | Tính năng outbound                            |
| -------------------- | -------------------------------------------- |
| Địa chỉ được gán cho ứng dụng | Hybrid Connections                           |
| Hạn chế truy cập  | Gateway-required virtual network integration |
| Service endpoints    | Virtual network integration                  |
| Private endpoints    |                                              |

Bạn có thể kết hợp các tính năng để giải quyết vấn đề của mình với một vài ngoại lệ. Các trường hợp sử dụng inbound sau đây là ví dụ về cách sử dụng các tính năng mạng của App Service để kiểm soát traffic inbound đến ứng dụng của bạn.

| Trường hợp sử dụng inbound                                                 | Tính năng              |
| ---------------------------------------------------------------- | -------------------- |
| Hỗ trợ nhu cầu SSL dựa trên IP cho ứng dụng của bạn                          | Địa chỉ được gán cho ứng dụng |
| Hỗ trợ địa chỉ inbound chuyên dụng không chia sẻ cho ứng dụng của bạn          | Địa chỉ được gán cho ứng dụng |
| Hạn chế quyền truy cập vào ứng dụng của bạn từ một tập hợp các địa chỉ được xác định rõ | Hạn chế truy cập  |

#### Hành vi mạng mặc định

Các scale unit của Azure App Service hỗ trợ nhiều khách hàng trong mỗi triển khai. Các plan SKU Free và Shared lưu trữ customer workloads trên các worker multitenant. Các plan Basic và cao hơn lưu trữ customer workloads chuyên dụng chỉ cho một App Service plan. Nếu bạn có một Standard App Service plan, tất cả các ứng dụng trong plan đó chạy trên cùng một worker. Nếu bạn scale out worker, tất cả các ứng dụng trong App Service plan đó được sao chép trên một worker mới cho mỗi instance trong App Service plan của bạn.

##### Địa chỉ outbound

Các worker virtual machine được chia nhỏ phần lớn bởi các App Service plan. Các plan Free, Shared, Basic, Standard và Premium đều sử dụng cùng một loại worker virtual machine. Plan PremiumV2 sử dụng một loại virtual machine khác. PremiumV3 sử dụng một loại virtual machine khác nữa. Khi bạn thay đổi virtual machine family, bạn sẽ nhận được một tập hợp địa chỉ outbound khác.

Có nhiều địa chỉ được sử dụng cho các cuộc gọi outbound. Các địa chỉ outbound được ứng dụng của bạn sử dụng để thực hiện các cuộc gọi outbound được liệt kê trong properties của ứng dụng của bạn. Các địa chỉ này được chia sẻ bởi tất cả các ứng dụng chạy trên cùng một worker virtual machine family trong triển khai App Service. Nếu bạn muốn xem tất cả các địa chỉ mà ứng dụng của bạn có thể sử dụng trong một scale unit, có một thuộc tính được gọi là `possibleOutboundIpAddresses` liệt kê chúng.

##### Tìm IP outbound

Để tìm các outbound IP address hiện đang được ứng dụng của bạn sử dụng trong Azure portal, hãy chọn **Properties** trong phần điều hướng bên trái của ứng dụng của bạn.

Bạn có thể tìm thấy thông tin tương tự bằng cách chạy lệnh Azure CLI sau trong Cloud Shell. Chúng được liệt kê trong trường **Additional Outbound IP Addresses**.

```sh
az webapp show \
    --resource-group <group_name> \
    --name <app_name> \
    --query outboundIpAddresses \
    --output tsv
```

Để tìm tất cả các outbound IP address có thể có cho ứng dụng của bạn, bất kể pricing tier, hãy chạy lệnh sau trong Cloud Shell.

```sh
az webapp show \
    --resource-group <group_name> \
    --name <app_name> \
    --query possibleOutboundIpAddresses \
    --output tsv
```

## Cấu hình cài đặt ứng dụng web

Trong App Service, app settings là các biến được truyền dưới dạng environment variables đến application code.

### Cấu hình cài đặt ứng dụng

Trong App Service, app settings là các biến được truyền dưới dạng environment variables đến application code. Đối với các ứng dụng Linux và custom containers, App Service truyền app settings đến container bằng cách sử dụng cờ `--env` để đặt environment variable trong container. Trong cả hai trường hợp, chúng được chèn vào môi trường ứng dụng của bạn khi ứng dụng khởi động. Khi bạn thêm, xóa hoặc chỉnh sửa app settings, App Service sẽ kích hoạt khởi động lại ứng dụng.

Đối với các nhà phát triển ASP.NET và ASP.NET Core, việc đặt app settings trong App Service giống như việc đặt chúng trong `<appSettings>` trong _Web.config_ hoặc _appsettings.json_, nhưng các giá trị trong App Service sẽ ghi đè lên các giá trị trong _Web.config_ hoặc _appsettings.json_. Bạn có thể giữ các cài đặt phát triển (ví dụ: local MySQL password) trong _Web.config_ hoặc _appsettings.json_ và các production secrets (ví dụ: Azure MySQL database password) an toàn trong App Service. Cùng một code sử dụng các cài đặt phát triển của bạn khi bạn gỡ lỗi cục bộ và nó sử dụng các production secrets của bạn khi được triển khai lên Azure.

App settings luôn được mã hóa khi lưu trữ (encrypted-at-rest). Tên app settings chỉ có thể chứa các chữ cái, số (0-9), dấu chấm (".") và dấu gạch dưới ("_"). Các ký tự đặc biệt trong giá trị của App Setting phải được thoát khi cần thiết bởi target OS.

Có thể truy cập cài đặt ứng dụng bằng cách điều hướng đến trang quản lý của ứng dụng và chọn **Environment variables > Application settings**.

![Ảnh chụp màn hình điều hướng đến Environment variables > Application settings.](../../wwl-azure/configure-web-app-settings/media/configure-app-settings.png)

#### Thêm và chỉnh sửa cài đặt

Để thêm một app setting mới, hãy chọn **+ Add**. Nếu bạn đang sử dụng deployment slot, bạn có thể chỉ định xem cài đặt của bạn có thể hoán đổi được hay không. Trong hộp thoại, bạn có thể gắn cài đặt vào slot hiện tại.

![Chọn cài đặt deployment slot để gắn cài đặt vào slot hiện tại.](https://learn.microsoft.com/en-us/training/wwl-azure/configure-web-app-settings/media/app-configure-slotsetting.png)

Khi hoàn tất, chọn **Apply**. Đừng quên chọn **Apply** trở lại trang **Environment variables**.

:information_source: Trong một app service Linux mặc định hoặc một custom Linux container, bất kỳ cấu trúc JSON key lồng nhau nào trong tên app setting như `ApplicationInsights:InstrumentationKey` cần được cấu hình trong App Service dưới dạng `ApplicationInsights__InstrumentationKey` cho key name. Nói cách khác, hãy thay thế bất kỳ `:` nào bằng `__` (hai dấu gạch dưới). Bất kỳ dấu chấm nào trong tên app setting sẽ được thay thế bằng `*` (một dấu gạch dưới).

##### Chỉnh sửa cài đặt ứng dụng hàng loạt

Để thêm hoặc chỉnh sửa app settings hàng loạt, hãy chọn nút **Advanced edit**. Khi hoàn tất, chọn **OK**. Đừng quên chọn Apply trở lại trang Environment variables. App settings có định dạng JSON sau:

```jsonc
[
  {
    "name": "<key-1>",
    "value": "<value-1>",
    "slotSetting": false
  },
  {
    "name": "<key-2>",
    "value": "<value-2>",
    "slotSetting": false
  }
  // ...
]
```

#### Cấu hình chuỗi kết nối

Đối với các nhà phát triển ASP.NET và ASP.NET Core, việc đặt connection strings trong App Service giống như việc đặt chúng trong `<connectionStrings>` trong _Web.config_, nhưng các giá trị bạn đặt trong App Service sẽ ghi đè lên các giá trị trong _Web.config_. Đối với các ngăn xếp ngôn ngữ khác, tốt hơn là sử dụng app settings thay vào đó, vì connection strings yêu cầu định dạng đặc biệt trong các variable key để truy cập các giá trị.

:point_up: Có một trường hợp bạn có thể muốn sử dụng connection strings thay vì app settings cho các ngôn ngữ không phải .NET: một số loại cơ sở dữ liệu Azure được sao lưu cùng với ứng dụng _chỉ_ khi bạn cấu hình một connection string cho cơ sở dữ liệu trong ứng dụng App Service của mình.

Việc thêm và chỉnh sửa connection strings tuân theo các nguyên tắc tương tự như các app settings khác và chúng cũng có thể được gắn với deployment slot. Một ví dụ về connection strings ở định dạng JSON mà bạn sẽ sử dụng để thêm hoặc chỉnh sửa hàng loạt:

```jsonc
[
  {
    "name": "name-1",
    "value": "conn-string-1",
    "type": "SQLServer",
    "slotSetting": false
  },
  {
    "name": "name-2",
    "value": "conn-string-2",
    "type": "PostgreSQL",
    "slotSetting": false
  }
  // ...
]
```

:information_source: Các ứng dụng .NET nhắm mục tiêu PostgreSQL nên đặt connection string thành **Custom** như một giải pháp khắc phục cho một vấn đề đã biết trong .NET `EnvironmentVariablesConfigurationProvider`.

Tại thời điểm runtime, connection strings khả dụng dưới dạng environment variables, được tiền tố bằng các loại kết nối sau:

- SQLServer: `SQLCONNSTR_`
- MySQL: `MYSQLCONNSTR_`
- SQLAzure: `SQLAZURECONNSTR_`
- Custom: `CUSTOMCONNSTR_`
- PostgreSQL: `POSTGRESQLCONNSTR_`
- Notification Hub: `NOTIFICATIONHUBCONNSTR_`
- Service Bus: `SERVICEBUSCONNSTR_`
- Event Hub: `EVENTHUBCONNSTR_`
- Document DB: `DOCDBCONNSTR_`
- Redis Cache: `REDISCACHECONNSTR_`

Ví dụ, một MySQL connection string có tên _connectionstring1_ có thể được truy cập dưới dạng environment variable `MYSQLCONNSTR_connectionString1`.

### Cấu hình environment variables cho custom containers

Custom container của bạn có thể sử dụng các environment variables cần được cung cấp từ bên ngoài. Bạn có thể truyền chúng qua Cloud Shell. Trong Bash:

```bash
az webapp config appsettings set --resource-group <group-name> --name <app-name> --settings key1=value1 key2=value2
```

Trong PowerShell:

```ps
Set-AzWebApp -ResourceGroupName <group-name> -Name <app-name> -AppSettings @{"DB_HOST"="myownserver.mysql.database.azure.com"}
```

Khi ứng dụng của bạn chạy, các app settings của App Service được tự động chèn vào process dưới dạng environment variables. Bạn có thể xác minh các container environment variables bằng URL `https://<app-name>.scm.azurewebsites.net/Env`.

### Cấu hình cài đặt chung

Trong phần **Configuration > General settings**, bạn có thể cấu hình một số cài đặt chung cho ứng dụng của mình. Một số cài đặt yêu cầu bạn scale up lên các pricing tier cao hơn.

![Ảnh chụp màn hình điều hướng đến Configure > General settings.](https://learn.microsoft.com/en-us/training/wwl-azure/configure-web-app-settings/media/configure-general-settings.png)

Danh sách các cài đặt hiện có:

- **Stack settings**: Ngăn xếp phần mềm để chạy ứng dụng, bao gồm ngôn ngữ và các phiên bản SDK. Đối với các ứng dụng Linux và custom container apps, bạn cũng có thể đặt một lệnh hoặc tệp khởi động tùy chọn.

  ![Thiết lập cài đặt ngăn xếp bao gồm ngôn ngữ lập trình.](https://learn.microsoft.com/en-us/training/wwl-azure/configure-web-app-settings/media/open-general-linux.png)

- **Platform settings**: Cho phép bạn cấu hình cài đặt cho nền tảng lưu trữ, bao gồm:

  - **Platform bitness**: 32-bit hoặc 64-bit. Chỉ dành cho ứng dụng Windows.
  - **FTP state**: Chỉ cho phép FTPS hoặc vô hiệu hóa hoàn toàn FTP.
  - **HTTP version**: Đặt thành **2.0** để bật hỗ trợ giao thức HTTPS/2.

    :information_source: Hầu hết các trình duyệt hiện đại chỉ hỗ trợ giao thức HTTP/2 qua TLS, trong khi traffic không được mã hóa tiếp tục sử dụng HTTP/1.1. Để đảm bảo rằng các trình duyệt client kết nối với ứng dụng của bạn bằng HTTP/2, hãy bảo mật custom DNS name của bạn.

  - **Web sockets**: Ví dụ: cho ASP.NET SignalR hoặc socket.io.
  - **Always On**: Giữ ứng dụng được tải ngay cả khi không có traffic. Khi **Always On** không được bật (mặc định), ứng dụng sẽ bị dỡ tải sau 20 phút mà không có bất kỳ request đến nào. Ứng dụng bị dỡ tải có thể gây ra độ trễ cao cho các request mới do thời gian làm ấm của nó. Khi **Always On** được bật, load balancer front-end sẽ gửi một GET request đến application root cứ sau năm phút. Việc ping liên tục ngăn ứng dụng bị dỡ tải.

    Always On là bắt buộc đối với continuous WebJobs hoặc cho WebJobs được kích hoạt bằng biểu thức CRON.

  - **Managed pipeline version**: Chế độ IIS pipeline. Đặt thành **Classic** nếu bạn có một ứng dụng legacy yêu cầu phiên bản IIS cũ hơn.
  - **HTTP version**: Đặt thành 2.0 để bật hỗ trợ giao thức HTTPS/2.
  - **ARR affinity**: Trong triển khai đa instance, đảm bảo rằng client được định tuyến đến cùng một instance trong suốt vòng đời của phiên. Bạn có thể đặt tùy chọn này thành **Off** cho các ứng dụng stateless.
  - **HTTPS Only**: Khi được bật, tất cả traffic HTTP được chuyển hướng đến HTTPS.
  - **Minimum TLS version**: Chọn phiên bản mã hóa TLS tối thiểu được ứng dụng của bạn yêu cầu.

- **Debugging**: Bật remote debugging cho các ứng dụng ASP.NET, ASP.NET Core hoặc Node.js. Tùy chọn này sẽ tự động tắt sau 48 giờ.
- **Incoming client certificates**: Yêu cầu client certificates trong mutual authentication. TLS mutual authentication được sử dụng để hạn chế quyền truy cập vào ứng dụng của bạn bằng cách bật các loại xác thực khác nhau cho nó.

### Cấu hình ánh xạ đường dẫn

Trong phần **Configuration** > **Path mappings**, bạn có thể cấu hình handler mappings, và các ánh xạ virtual application và directory. Trang **Path mappings** hiển thị các tùy chọn khác nhau dựa trên loại OS.

#### Ứng dụng Windows (không container hóa)

Đối với ứng dụng Windows, bạn có thể tùy chỉnh IIS handler mappings và virtual applications and directories.

Handler mappings cho phép bạn thêm các custom script processors để xử lý các request cho các file extension cụ thể. Để thêm một custom handler, hãy chọn **New handler mapping**. Cấu hình handler như sau:

- **Extension**: File extension bạn muốn xử lý, chẳng hạn như _*.php_ hoặc _handler.fcgi_.
- **Script processor**: Đường dẫn tuyệt đối của script processor. Các request đến các tệp khớp với file extension được xử lý bởi script processor. Sử dụng đường dẫn `D:\home\site\wwwroot` để tham chiếu đến thư mục gốc của ứng dụng của bạn.
- **Arguments**: Các đối số dòng lệnh tùy chọn cho script processor.

Mỗi ứng dụng có đường dẫn gốc mặc định (`/`) được ánh xạ tới `D:\home\site\wwwroot`, nơi code của bạn được triển khai theo mặc định. Nếu gốc ứng dụng của bạn nằm trong một thư mục khác hoặc nếu kho lưu trữ của bạn có nhiều hơn một ứng dụng, bạn có thể chỉnh sửa hoặc thêm virtual applications and directories.

Bạn có thể cấu hình virtual applications and directories bằng cách chỉ định từng virtual directory và đường dẫn vật lý tương ứng của nó so với website root (`D:\home`). Để đánh dấu một virtual directory là một web application, hãy bỏ chọn hộp kiểm **Directory**.

#### Ứng dụng Linux và được container hóa

Bạn có thể thêm custom storage cho ứng dụng được container hóa của mình. Các ứng dụng được container hóa bao gồm tất cả các ứng dụng Linux và cả Windows và Linux custom containers chạy trên App Service. Chọn **New Azure Storage Mount** và cấu hình custom storage của bạn như sau:

- **Name**: Tên hiển thị.
- **Configuration options**: **Basic** hoặc **Advanced**. Chọn **Basic** nếu storage account không sử dụng service endpoints, private endpoints hoặc Azure Key Vault. Ngược lại, chọn **Advanced**.
- Storage accounts: Storage account với container bạn muốn.
- **Storage type**: **Azure Blobs** hoặc **Azure Files**. Ứng dụng Windows container chỉ hỗ trợ Azure Files. Azure Blobs chỉ hỗ trợ quyền truy cập chỉ đọc.
- **Storage container**: Đối với cấu hình cơ bản, container bạn muốn.
- **Share name**: Đối với cấu hình nâng cao, tên file share.
- **Access key**: Đối với cấu hình nâng cao, access key.
- **Mount path**: Đường dẫn tuyệt đối trong container của bạn để gắn custom storage.
- **Deployment slot setting**: Khi được chọn, cài đặt gắn storage cũng áp dụng cho deployment slot.

### Bật ghi nhật ký chẩn đoán

Có các chẩn đoán tích hợp sẵn để hỗ trợ gỡ lỗi một ứng dụng App Service. Trong bài học này, bạn học cách bật diagnostic logging và thêm instrumentation vào ứng dụng của bạn, và cách truy cập thông tin được Azure ghi lại.

Bảng sau đây cho thấy các loại logging, các nền tảng được hỗ trợ và nơi các log có thể được lưu trữ và định vị để truy cập thông tin.

| Loại                    | Nền tảng       | Vị trí                                           | Mô tả                                                                                                                                                                                                                                                                                                           |
| ----------------------- | -------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Application logging     | Windows, Linux | Hệ thống tệp App Service và/hoặc Azure Storage blobs | Ghi lại các message được tạo bởi application code của bạn. Các message được tạo bởi web framework bạn chọn, hoặc từ application code của bạn trực tiếp bằng cách sử dụng mẫu logging tiêu chuẩn của ngôn ngữ của bạn. Mỗi message được gán một trong các loại sau: Critical, Error, Warning, Info, Debug và Trace. |
| Web server logging      | Windows        | Hệ thống tệp App Service hoặc Azure Storage blobs     | Raw HTTP request data ở định dạng tệp log mở rộng W3C. Mỗi log message bao gồm dữ liệu như HTTP method, resource URI, client IP, client port, user agent, response code, v.v.                                                                                                                           |
| Detailed error messages | Windows        | Hệ thống tệp App Service                            | Các bản sao của các trang lỗi _.html_ mà lẽ ra sẽ được gửi đến trình duyệt client. Vì lý do bảo mật, các trang lỗi chi tiết không nên được gửi đến client trong production, nhưng App Service có thể lưu trang lỗi mỗi khi một application error xảy ra có HTTP code 400 trở lên.                         |
| Failed request tracing  | Windows        | Hệ thống tệp App Service                            | Thông tin tracing chi tiết về các request bị lỗi, bao gồm một trace của các IIS components được sử dụng để xử lý request và thời gian cần thiết trong mỗi component. Một thư mục được tạo cho mỗi request bị lỗi, chứa XML log file và XSL stylesheet để xem log file.                         |
| Deployment logging      | Windows, Linux | Hệ thống tệp App Service                            | Giúp xác định lý do triển khai bị lỗi. Deployment logging xảy ra tự động và không có cài đặt cấu hình nào cho deployment logging.                                                                                                                                                                      |

#### Bật ghi nhật ký ứng dụng (Windows)

1. Để bật application logging cho ứng dụng Windows trong Azure portal, điều hướng đến ứng dụng của bạn và chọn **App Service logs**.

1. Chọn **On** cho **Application Logging (Filesystem)** hoặc **Application Logging (Blob)**, hoặc cả hai. Tùy chọn **Filesystem** dành cho mục đích gỡ lỗi tạm thời và tự tắt sau 12 giờ. Tùy chọn **Blob** dành cho ghi nhật ký dài hạn và cần một blob storage container để ghi log vào.

:information_source: Nếu bạn tạo lại access keys của storage account của mình, bạn phải đặt lại cấu hình logging tương ứng để sử dụng access keys đã cập nhật. Để làm điều này, hãy tắt tính năng logging và sau đó bật lại.

1. Bạn cũng có thể đặt **Level** của các chi tiết được bao gồm trong log như trong bảng sau.

| Level       | Các danh mục được bao gồm                          |
| ----------- | -------------------------------------------- |
| Disabled    | Không có                                         |
| Error       | Error, Critical                              |
| Warning     | Warning, Error, Critical                     |
| Information | Info, Warning, Error, Critical               |
| Verbose     | Trace, Debug, Info, Warning, Error, Critical |

1. Khi hoàn tất, chọn **Save**.

#### Bật ghi nhật ký ứng dụng (Linux/Container)

1. Trong **App Service logs**, đặt tùy chọn **Application logging** thành **File System**.
1. Trong **Quota (MB)**, chỉ định disk quota cho application logs. Trong **Retention Period (Days)**, đặt số ngày log nên được giữ lại.
1. Khi hoàn tất, chọn **Save**.

#### Bật ghi nhật ký web server

1. Đối với **Web server logging**, chọn **Storage** để lưu trữ log trên blob storage, hoặc **File System** để lưu trữ log trên hệ thống tệp App Service.
1. Trong **Retention Period (Days)**, đặt số ngày log nên được giữ lại.
1. Khi hoàn tất, chọn **Save**.

#### Thêm thông báo log vào code

Trong application code của bạn, bạn sử dụng các tiện ích logging thông thường để gửi log messages đến application logs. Ví dụ:

- Các ứng dụng ASP.NET có thể sử dụng lớp System.Diagnostics.Trace để ghi thông tin vào application diagnostics log. Ví dụ:

  ```csharp
  System.Diagnostics.Trace.TraceError("If you're seeing this, something bad happened");
  ```

  Theo mặc định, ASP.NET Core sử dụng logging provider `Microsoft.Extensions.Logging.AzureAppServices`.

#### Stream logs

Trước khi bạn stream log trong thời gian thực, hãy bật loại log mà bạn muốn. Bất kỳ thông tin nào được ghi vào các tệp kết thúc bằng .txt, .log hoặc .htm được lưu trữ trong thư mục `/LogFiles` (`d:/home/logfiles`) đều được App Service stream.

:information_source: Một số loại logging buffer ghi vào log file, điều này có thể dẫn đến các sự kiện không theo thứ tự trong stream. Ví dụ, một application log entry xảy ra khi người dùng truy cập một trang có thể được hiển thị trong stream trước HTTP log entry tương ứng cho page request.

- Azure portal - Để stream log trong Azure portal, điều hướng đến ứng dụng của bạn và chọn **Log stream**.
- Azure CLI - Để stream log trực tiếp trong Cloud Shell, sử dụng lệnh sau:

  ```sh
  az webapp log tail --name appname --resource-group myResourceGroup
  ```

- Local console - Để stream log trong local console, hãy cài đặt Azure CLI và đăng nhập vào tài khoản của bạn. Sau khi đăng nhập, hãy làm theo hướng dẫn hiển thị cho Azure CLI.

#### Truy cập các tệp log

Nếu bạn cấu hình tùy chọn Azure Storage blobs cho một loại log, bạn cần một client tool hoạt động với Azure Storage.

Đối với các log được lưu trữ trong hệ thống tệp App Service, cách dễ nhất là tải xuống tệp ZIP trong trình duyệt tại:

- Ứng dụng Linux/container: `https://<app-name>.scm.azurewebsites.net/api/logs/docker/zip`
- Ứng dụng Windows: `https://<app-name>.scm.azurewebsites.net/api/dump`

Đối với ứng dụng Linux/container, tệp ZIP chứa console output logs cho cả docker host và docker container. Đối với một ứng dụng scaled-out, tệp ZIP chứa một tập hợp log cho mỗi instance. Trong hệ thống tệp App Service, các log files này là nội dung của thư mục _/home/LogFiles_.

### Cấu hình security certificates

Azure App Service có các công cụ cho phép bạn tạo, tải lên hoặc nhập một private certificate hoặc một public certificate vào App Service.

Một certificate được tải lên một ứng dụng được lưu trữ trong một deployment unit được gắn với sự kết hợp resource group và region của app service plan (nội bộ được gọi là _webspace_). Certificate có thể truy cập được bởi các ứng dụng khác trong cùng sự kết hợp resource group và region.

Bảng dưới đây trình bày chi tiết các tùy chọn bạn có để thêm certificate trong App Service:

| Tùy chọn                                        | Mô tả                                                                                                                                               |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tạo một free App Service managed certificate | Một private certificate miễn phí và dễ sử dụng nếu bạn chỉ cần bảo mật custom domain của mình trong App Service.                                 |
| Mua một App Service certificate           | Một private certificate được quản lý bởi Azure. Nó kết hợp sự đơn giản của quản lý certificate tự động và sự linh hoạt của các tùy chọn renewal và export. |
| Nhập một certificate từ Key Vault           | Hữu ích nếu bạn sử dụng Azure Key Vault để quản lý certificate của mình.                                                                                            |
| Tải lên một private certificate                  | Nếu bạn đã có một private certificate từ một third-party provider, bạn có thể tải lên.                                                                 |
| Tải lên một public certificate                   | Public certificates không được sử dụng để bảo mật custom domains, nhưng bạn có thể tải chúng vào code của mình nếu bạn cần chúng để truy cập remote resources.               |

#### Yêu cầu private certificate

Free **App Service managed certificate** và **App Service certificate** đã đáp ứng các yêu cầu của App Service. Nếu bạn muốn sử dụng một private certificate trong App Service, certificate của bạn phải đáp ứng các yêu cầu sau:

- Xuất dưới dạng tệp PFX được bảo vệ bằng mật khẩu, được mã hóa bằng triple DES.
- Chứa private key dài ít nhất 2.048 bit.
- Chứa tất cả các intermediate certificates và root certificate trong certificate chain.

Để bảo mật một custom domain trong một TLS binding, certificate có các yêu cầu khác:

- Chứa Extended Key Usage để xác thực server (OID = 1.3.6.1.5.5.7.3.1)
- Được ký bởi một trusted certificate authority

#### Tạo free managed certificate

Để tạo custom TLS/SSL bindings hoặc bật client certificates cho ứng dụng App Service của bạn, App Service plan của bạn phải ở tier **Basic**, **Standard**, **Premium** hoặc **Isolated**.

Free App Service managed certificate là một giải pháp chìa khóa trao tay để bảo mật custom DNS name của bạn trong App Service. Nó là một TLS/SSL server certificate được App Service quản lý hoàn toàn và được gia hạn liên tục và tự động theo sáu tháng một lần, 45 ngày trước khi hết hạn. Bạn tạo certificate và gắn nó vào một custom domain, và để App Service làm phần còn lại.

:bangbang: Trước khi bạn tạo một free managed certificate, hãy đảm bảo rằng bạn đáp ứng các điều kiện tiên quyết cho ứng dụng của mình. Free certificates được cấp bởi DigiCert. Đối với một số domain, bạn phải cho phép DigiCert một cách rõ ràng là một certificate issuer bằng cách tạo một CAA domain record với giá trị: `0 issue digicert.com`. Azure quản lý hoàn toàn các certificate thay mặt bạn, vì vậy bất kỳ khía cạnh nào của managed certificate, bao gồm root issuer, có thể thay đổi bất cứ lúc nào. Những thay đổi này nằm ngoài tầm kiểm soát của bạn. Đảm bảo tránh các phụ thuộc cứng và thực hành "pinning" các certificate vào managed certificate hoặc bất kỳ phần nào của certificate hierarchy.

Free certificate có các hạn chế sau:

- Không hỗ trợ wildcard certificates.
- Không hỗ trợ sử dụng làm client certificate bằng cách sử dụng certificate thumbprint, dự kiến sẽ bị loại bỏ và xóa.
- Không hỗ trợ private DNS.
- Không thể xuất.
- Không được hỗ trợ trong App Service Environment (ASE).
- Chỉ hỗ trợ các ký tự chữ và số, dấu gạch ngang (-) và dấu chấm (.).
- Chỉ hỗ trợ các custom domain có độ dài tối đa 64 ký tự.

#### Nhập App Service Certificate

Nếu bạn mua một App Service Certificate từ Azure, Azure quản lý các tác vụ sau:

- Thực hiện quá trình mua từ certificate provider.
- Thực hiện xác minh domain của certificate.
- Duy trì certificate trong Azure Key Vault.
- Quản lý việc gia hạn certificate.
- Tự động đồng bộ hóa certificate với các bản sao đã nhập trong các ứng dụng App Service.

Nếu bạn đã có một App Service certificate đang hoạt động, bạn có thể:

- Nhập certificate vào App Service.
- Quản lý certificate, chẳng hạn như gia hạn, đổi khóa và xuất.

:information_source: App Service Certificates hiện không được hỗ trợ trong Azure National Clouds.

## Scale ứng dụng trong Azure App Service

Autoscaling cho phép một hệ thống điều chỉnh các tài nguyên cần thiết để đáp ứng nhu cầu thay đổi từ người dùng, đồng thời kiểm soát chi phí liên quan đến các tài nguyên này. Bạn có thể sử dụng autoscaling với nhiều Azure services, bao gồm các ứng dụng web. Autoscaling yêu cầu bạn cấu hình autoscale rules chỉ định các điều kiện mà tài nguyên nên được thêm hoặc loại bỏ.

### Khám phá các yếu tố autoscale

Azure App Service hỗ trợ scaling thủ công và hai tùy chọn để scale out các ứng dụng web của bạn một cách tự động:

- Autoscaling với Azure _autoscale_. Autoscaling đưa ra quyết định scale dựa trên các rule bạn định nghĩa.
- Azure App Service _automatic scaling_. Automatic scaling đưa ra quyết định scale cho bạn dựa trên các thông số bạn chọn.

Bảng sau đây nêu bật sự khác biệt giữa hai tùy chọn automatic scaling:

| **Yếu tố**                  | **Autoscale**                                                                                                                      | **Automatic scaling**                                                                                    |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Các pricing tier khả dụng** | Standard và cao hơn                                                                                                                    | Premium V2 (P1V2, P2V2, P3V2) và Premium V3 (P0V3, P1V3, P2V3, P3V3, P1MV3, P2MV3, P3MV3, P4MV3, P5MV3) |
| **Scaling dựa trên Rule**      | Có                                                                                                                                | Không, nền tảng quản lý scale-out và in dựa trên HTTP traffic.                                     |
| **Scaling dựa trên lịch trình**  | Có                                                                                                                                | Không                                                                                                       |
| **Always ready instances**  | Không, ứng dụng web của bạn chạy trên các instance khác có sẵn trong quá trình scale-out, dựa trên ngưỡng được định nghĩa cho autoscale rules. | Có (tối thiểu 1)                                                                                          |
| **Prewarmed instances**     | Không                                                                                                                                 | Có (mặc định 1)                                                                                          |
| **Per-app maximum**         | Không                                                                                                                                 | Có                                                                                                      |

#### Autoscaling là gì?

Autoscaling là một hệ thống hoặc quy trình đám mây điều chỉnh các tài nguyên khả dụng dựa trên nhu cầu hiện tại. Autoscaling thực hiện scaling _in và out_, trái ngược với scaling _up và down_.

Autoscaling có thể được kích hoạt theo lịch trình, hoặc bằng cách đánh giá xem hệ thống có đang thiếu tài nguyên hay không. Ví dụ, autoscaling có thể được kích hoạt nếu CPU utilization tăng, memory occupancy tăng, số lượng request đến một dịch vụ dường như đang tăng đột biến, hoặc một số kết hợp các yếu tố.

#### Autoscaling của Azure App Service

Autoscaling trong Azure App Service giám sát các resource metrics của một ứng dụng web khi nó chạy. Nó phát hiện các tình huống mà các tài nguyên khác được yêu cầu để xử lý một workload đang tăng, và đảm bảo các tài nguyên đó có sẵn trước khi hệ thống bị quá tải.

Autoscaling phản ứng với những thay đổi trong môi trường bằng cách thêm hoặc bớt các web servers và cân bằng tải giữa chúng. Autoscaling không có bất kỳ ảnh hưởng nào đến CPU power, memory hoặc storage capacity của các web servers cung cấp năng lượng cho ứng dụng, nó chỉ thay đổi số lượng web servers.

##### Autoscale rules

Autoscaling đưa ra quyết định của nó dựa trên các rule mà bạn định nghĩa. Một rule chỉ định ngưỡng cho một metric, và kích hoạt một autoscale event khi ngưỡng này bị vượt qua. Autoscaling cũng có thể giải phóng tài nguyên khi workload giảm.

Xác định autoscale rules của bạn một cách cẩn thận. Ví dụ, một cuộc tấn công Denial of Service có thể dẫn đến một lượng lớn traffic đến. Cố gắng xử lý một lượng lớn request do cuộc tấn công DoS gây ra sẽ vô ích và tốn kém. Những request này không phải là thật và nên được loại bỏ thay vì xử lý. Một giải pháp tốt hơn là triển khai phát hiện và lọc các request xảy ra trong một cuộc tấn công như vậy trước khi chúng đến dịch vụ của bạn.

##### Khi nào bạn nên cân nhắc autoscaling?

Autoscaling cung cấp sự co giãn cho các dịch vụ của bạn. Ví dụ, bạn có thể mong đợi hoạt động tăng/giảm cho một ứng dụng kinh doanh trong các ngày lễ.

Autoscaling cải thiện availability và fault tolerance. Nó có thể giúp đảm bảo rằng các client request đến một dịch vụ không bị từ chối vì một instance hoặc là: không thể xác nhận request một cách kịp thời; hoặc vì một instance đã gặp sự cố.

Autoscaling hoạt động bằng cách thêm hoặc bớt các web servers. Nếu các ứng dụng web của bạn thực hiện xử lý tốn nhiều tài nguyên như một phần của mỗi request, thì autoscaling có thể không phải là một cách tiếp cận hiệu quả. Trong những tình huống này, việc scale up thủ công có thể cần thiết. Ví dụ, nếu một request được gửi đến một ứng dụng web liên quan đến việc thực hiện xử lý phức tạp trên một tập dữ liệu lớn, tùy thuộc vào kích thước instance, request duy nhất này có thể làm cạn kiệt khả năng xử lý và bộ nhớ của instance.

Autoscaling không phải là cách tiếp cận tốt nhất để xử lý tăng trưởng dài hạn. Bạn có thể có một ứng dụng web bắt đầu với một vài người dùng, nhưng tăng mức độ phổ biến theo thời gian. Autoscaling có một chi phí phát sinh liên quan đến việc giám sát tài nguyên và xác định xem có nên kích hoạt một scaling event hay không. Trong trường hợp này, nếu bạn có thể dự đoán tốc độ tăng trưởng, việc scale hệ thống thủ công theo thời gian có thể là một cách tiếp cận tiết kiệm chi phí hơn.

Số lượng instance của một dịch vụ cũng là một yếu tố. Bạn có thể mong đợi chỉ chạy một vài instance của một dịch vụ hầu hết thời gian. Tuy nhiên, trong trường hợp này, dịch vụ của bạn dễ bị downtime hoặc thiếu availability cho dù autoscaling có được bật hay không. Số lượng instance ban đầu càng ít, bạn càng có ít khả năng xử lý một workload đang tăng trong khi autoscaling khởi tạo thêm instance.

#### Tự động điều chỉnh tỷ lệ Azure App Service

Bạn bật automatic scaling cho một App Service Plan và cấu hình một phạm vi instance cho mỗi ứng dụng web. Khi ứng dụng web của bạn bắt đầu nhận HTTP traffic, App Service giám sát tải và thêm instance. Tài nguyên có thể được chia sẻ khi nhiều ứng dụng web trong một App Service Plan được yêu cầu scale out đồng thời.

Dưới đây là một vài tình huống bạn nên scale out tự động:

- Bạn không muốn thiết lập autoscale rules dựa trên resource metrics.
- Bạn muốn các ứng dụng web của mình trong cùng một App Service Plan scale khác nhau và độc lập với nhau.
- Ứng dụng web của bạn được kết nối với một cơ sở dữ liệu hoặc hệ thống legacy, có thể không scale nhanh bằng ứng dụng web. Scaling tự động cho phép bạn đặt số lượng instance tối đa mà App Service Plan của bạn có thể scale đến. Cài đặt này giúp ứng dụng web không làm quá tải backend.

### Xác định các yếu tố autoscale

Autoscaling cho phép bạn chỉ định các điều kiện mà một ứng dụng web nên được scale out, và scale in trở lại. Autoscaling hiệu quả đảm bảo đủ tài nguyên có sẵn để xử lý lượng lớn request vào thời gian cao điểm, đồng thời quản lý chi phí khi nhu cầu giảm.

Bạn có thể cấu hình autoscaling để phát hiện khi nào nên scale in và out theo sự kết hợp của các yếu tố, dựa trên mức sử dụng tài nguyên. Bạn cũng có thể cấu hình autoscaling để xảy ra theo lịch trình.

Trong unit này, bạn học cách chỉ định các yếu tố có thể được sử dụng để autoscale một dịch vụ.

#### Autoscaling và App Service Plan

Autoscaling là một tính năng của App Service Plan được ứng dụng web sử dụng. Khi ứng dụng web scale out, Azure khởi tạo các instance mới của phần cứng được định nghĩa bởi App Service Plan cho ứng dụng.

Để ngăn chặn autoscaling mất kiểm soát, một App Service Plan có một giới hạn instance. Các plan trong các pricing tier đắt hơn có giới hạn cao hơn. Autoscaling không thể tạo ra nhiều instance hơn giới hạn này.

:information_source: Không phải tất cả các pricing tier của App Service Plan đều hỗ trợ autoscaling. Các development pricing tier hoặc bị giới hạn ở một instance duy nhất (các tier **F1** và **D1**), hoặc chúng chỉ cung cấp scaling thủ công (tier **B1**). Nếu bạn đã chọn một trong các tier này, bạn phải scale up lên tier production **S1** hoặc bất kỳ tier **P** nào trước.

Theo mặc định, một App Service Plan chỉ triển khai scaling thủ công. Chọn **Custom autoscale** sẽ hiển thị các condition group mà bạn có thể sử dụng để quản lý các cài đặt scale của mình.

![Ảnh chụp màn hình hiển thị lựa chọn Custom autoscale.](https://learn.microsoft.com/en-us/training/wwl-azure/scale-apps-app-service/media/enable-autoscale.png)

#### Thêm điều kiện scale

Sau khi bạn bật autoscaling, bạn có thể chỉnh sửa điều kiện scale mặc định được tạo tự động và bạn có thể thêm các điều kiện scale tùy chỉnh của riêng mình. Hãy nhớ rằng mỗi điều kiện scale có thể scale dựa trên một metric hoặc scale đến một số lượng instance cụ thể.

Điều kiện scale Default được thực thi khi không có điều kiện scale nào khác hoạt động.

![Ảnh chụp màn hình trang điều kiện cho một App Service Plan hiển thị điều kiện scale mặc định.](https://learn.microsoft.com/en-us/training/wwl-azure/scale-apps-app-service/media/autoscale-conditions.png)

Một điều kiện scale dựa trên metric cũng có thể chỉ định số lượng instance tối thiểu và tối đa để tạo. Số lượng tối đa không thể vượt quá giới hạn được định nghĩa bởi pricing tier. Ngoài ra, tất cả các điều kiện scale khác ngoài mặc định có thể bao gồm một lịch trình chỉ ra khi nào điều kiện nên được áp dụng.

#### Tạo scale rules

Một điều kiện scale dựa trên metric chứa một hoặc nhiều scale rules. Bạn sử dụng liên kết **Add a rule** để thêm các rule tùy chỉnh của riêng mình. Bạn định nghĩa:

- Các tiêu chí chỉ ra khi nào một rule nên kích hoạt một autoscale action.
- Autoscale action sẽ được thực hiện.

![Ảnh chụp màn hình bảng cài đặt scale rule.](https://learn.microsoft.com/en-us/training/wwl-azure/scale-apps-app-service/media/autoscale-rules.png)

#### Giám sát hoạt động autoscaling

Azure portal cho phép bạn theo dõi khi autoscaling xảy ra thông qua biểu đồ **Run history**. Biểu đồ này cho thấy số lượng instance thay đổi theo thời gian như thế nào và điều kiện autoscale nào đã gây ra mỗi thay đổi.

![Ảnh chụp màn hình thông tin Run history cho ứng dụng.](https://learn.microsoft.com/en-us/training/wwl-azure/scale-apps-app-service/media/autoscale-run-history.png)

Bạn có thể sử dụng biểu đồ **Run history** với các metric hiển thị trên trang **Overview** để tương quan các autoscaling events với mức sử dụng tài nguyên.

![Ảnh chụp màn hình các metric hiển thị trên trang tổng quan của App Service Plan.](https://learn.microsoft.com/en-us/training/wwl-azure/scale-apps-app-service/media/service-plan-metrics.png)

### Khám phá các best practices về autoscale

Nếu bạn không tuân thủ các best practices khi tạo cài đặt autoscale, bạn có thể tạo ra các điều kiện dẫn đến kết quả không mong muốn. Trong unit này, bạn học cách tránh tạo các rule xung đột với nhau.

#### Các khái niệm về autoscale

- Một cài đặt autoscale scale các instance theo chiều ngang, tức là _out_ bằng cách tăng các instance và _in_ bằng cách giảm số lượng instance. Một cài đặt autoscale có giá trị tối đa, tối thiểu và mặc định của các instance.
- Một autoscale job luôn đọc metric liên quan để scale theo, kiểm tra xem nó có vượt qua ngưỡng đã cấu hình để scale-out hoặc scale-in hay không.
- Tất cả các ngưỡng được tính toán ở cấp độ instance. Ví dụ, "scale out thêm một instance khi CPU trung bình > 80% khi số lượng instance là 2", có nghĩa là scale out khi CPU trung bình trên tất cả các instance lớn hơn 80%.
- Tất cả các lần thành công và thất bại của autoscale đều được ghi vào Activity Log. Sau đó, bạn có thể cấu hình một activity log alert để bạn có thể được thông báo qua email, tin nhắn ngắn hoặc webhooks bất cứ khi nào có hoạt động.

#### Các best practices về autoscale

Sử dụng các best practices sau khi bạn tạo autoscale rules của mình.

##### Đảm bảo giá trị tối đa và tối thiểu khác nhau và có một biên độ thích hợp giữa chúng

Nếu bạn có một cài đặt có minimum=hai, maximum=hai và số lượng instance hiện tại là hai, thì không có hành động scale nào có thể xảy ra. Giữ một biên độ thích hợp giữa số lượng instance tối đa và tối thiểu, bao gồm cả hai. Autoscale luôn scale trong các giới hạn này.

##### Chọn thống kê thích hợp cho diagnostic metric của bạn

Đối với diagnostic metrics, bạn có thể chọn trong số _Average_, _Minimum_, _Maximum_ và _Total_ làm metric để scale theo. Thống kê phổ biến nhất là _Average_.

##### Chọn ngưỡng cẩn thận cho tất cả các loại metric

Chúng tôi khuyên bạn nên chọn cẩn thận các ngưỡng khác nhau cho scale-out và scale-in dựa trên các tình huống thực tế.

Chúng tôi _không khuyến nghị_ các cài đặt autoscale như các ví dụ sau đây với các giá trị ngưỡng giống hoặc tương tự cho các điều kiện out và in:

- Tăng số lượng instance thêm một khi Thread Count >= 600
- Giảm số lượng instance thêm một khi Thread Count <= 600

Hãy xem một ví dụ về điều gì có thể dẫn đến một hành vi có vẻ khó hiểu. Xem xét chuỗi sau.

1. Giả sử ban đầu có hai instance và sau đó số lượng thread trung bình trên mỗi instance tăng lên 625.
1. Autoscale scale out thêm một instance thứ ba.
1. Tiếp theo, giả sử rằng số lượng thread trung bình trên các instance giảm xuống 575.
1. Trước khi scale in, autoscale cố gắng ước tính trạng thái cuối cùng nếu nó scale in. Ví dụ, 575 x 3 (số lượng instance hiện tại) = 1.725 / 2 (số lượng instance cuối cùng khi scale in) = 862,5 thread. Điều này có nghĩa là autoscale sẽ phải ngay lập tức scale out lại ngay cả sau khi nó scale in, nếu số lượng thread trung bình vẫn giữ nguyên hoặc thậm chí giảm một lượng nhỏ. Tuy nhiên, nếu nó scale out lại, toàn bộ quá trình sẽ lặp lại, dẫn đến một vòng lặp vô hạn.
1. Để tránh tình huống này (được gọi là "flapping"), autoscale không scale in chút nào. Thay vào đó, nó bỏ qua và đánh giá lại điều kiện vào lần tiếp theo khi job của dịch vụ được thực thi.

Ước tính trong quá trình scale-in nhằm mục đích tránh các tình huống "flapping", nơi các hành động scale-in và scale out liên tục qua lại. Hãy ghi nhớ hành vi này khi bạn chọn cùng ngưỡng cho scale-out và in.

Chúng tôi khuyên bạn nên chọn một biên độ thích hợp giữa các ngưỡng scale-out và in. Ví dụ, hãy xem xét sự kết hợp rule tốt hơn sau đây.

- Tăng số lượng instance thêm một khi CPU% >= 80
- Giảm số lượng instance thêm một khi CPU% <= 60

Trong trường hợp này

1. Giả sử bạn bắt đầu với hai instance.
1. Nếu CPU% trung bình trên các instance tăng lên 80, autoscale scale out thêm một instance thứ ba.
1. Bây giờ giả sử rằng theo thời gian CPU% giảm xuống 60.
1. Rule scale-in của autoscale ước tính trạng thái cuối cùng nếu nó scale-in. Ví dụ, 60 x 3 (số lượng instance hiện tại) = 180 / 2 (số lượng instance cuối cùng khi scale in) = 90. Vì vậy, autoscale không scale-in vì nó sẽ phải scale out lại ngay lập tức. Thay vào đó, nó bỏ qua việc scale in.
1. Lần tiếp theo autoscale kiểm tra, CPU tiếp tục giảm xuống 50. Nó ước tính lại - 50 x 3 instance = 150 / 2 instance = 75, nằm dưới ngưỡng scale-out là 80, vì vậy nó scale in thành công xuống 2 instance.

##### Các cân nhắc khi scale khi nhiều rule được cấu hình trong một profile

Có những trường hợp bạn có thể phải đặt nhiều rule trong một profile. Tập hợp các autoscale rules sau đây được các dịch vụ sử dụng khi nhiều rule được đặt.

Khi _scale-out_, autoscale chạy nếu bất kỳ rule nào được đáp ứng. Khi _scale-in_, autoscale yêu cầu tất cả các rule phải được đáp ứng.

Để minh họa, giả sử bạn có bốn autoscale rules sau:

- Nếu CPU < 30%, scale-in giảm 1
- Nếu Memory < 50%, scale-in giảm 1
- Nếu CPU > 75%, scale out tăng 1
- Nếu Memory > 75%, scale out tăng 1

Sau đó, điều sau xảy ra:

- Nếu CPU là 76% và Memory là 50%, chúng ta scale out.
- Nếu CPU là 50% và Memory là 76% chúng ta scale out.

Mặt khác, nếu CPU là 25% và memory là 51% autoscale không scale-in. Một scale-in tự động sẽ xảy ra nếu CPU là 29% và Memory là 49% vì cả hai rule scale-in đều đúng.

##### Luôn chọn một số lượng instance mặc định an toàn

Số lượng instance mặc định rất quan trọng vì autoscale scale dịch vụ của bạn đến số lượng đó khi metric không khả dụng. Do đó, hãy chọn một số lượng instance mặc định an toàn cho workload của bạn.

##### Cấu hình thông báo autoscale

Autoscale đăng lên Activity Log nếu bất kỳ điều kiện nào sau đây xảy ra:

- Autoscale đưa ra một thao tác scale
- Dịch vụ autoscale hoàn thành thành công một hành động scale
- Dịch vụ autoscale không thực hiện được một hành động scale.
- Metric không khả dụng để dịch vụ autoscale đưa ra quyết định scale.
- Metric khả dụng (recovery) trở lại để đưa ra quyết định scale.

Bạn cũng có thể sử dụng một Activity Log alert để giám sát tình trạng của autoscale engine. Ngoài việc sử dụng activity log alerts, bạn cũng có thể cấu hình email hoặc webhook notifications để được thông báo về các hành động scale thành công thông qua tab notifications trong cài đặt autoscale.

## Khám phá các deployment slot của Azure App Service

Chức năng deployment slot trong App Service là một công cụ mạnh mẽ cho phép bạn xem trước, quản lý, kiểm tra và triển khai các môi trường phát triển khác nhau của mình.

### Khám phá các môi trường staging

Khi bạn triển khai ứng dụng web, ứng dụng web trên Linux, mobile back end hoặc ứng dụng API của mình lên Azure App Service, bạn có thể sử dụng một deployment slot riêng biệt thay vì production slot mặc định. Cách tiếp cận này khả dụng nếu bạn chạy ở tier App Service plan **Standard**, **Premium** hoặc **Isolated**. Deployment slot là các ứng dụng đang hoạt động với các tên máy chủ riêng. Nội dung ứng dụng và các yếu tố cấu hình có thể được hoán đổi giữa hai deployment slot, bao gồm production slot.

Triển khai ứng dụng của bạn vào một nonproduction slot có các lợi ích sau:

- Bạn có thể xác thực các thay đổi của ứng dụng trong một staging deployment slot trước khi hoán đổi nó với production slot.
- Triển khai một ứng dụng vào một slot trước và hoán đổi nó vào production đảm bảo rằng tất cả các instance của slot được làm ấm trước khi được hoán đổi vào production. Điều này loại bỏ thời gian ngừng hoạt động khi bạn triển khai ứng dụng của mình. Việc chuyển hướng traffic là liền mạch và không có request nào bị mất do các thao tác hoán đổi. Bạn có thể tự động hóa toàn bộ quy trình làm việc này bằng cách cấu hình auto swap khi không cần xác thực trước khi hoán đổi.
- Sau một lần hoán đổi, ứng dụng production trước đó nằm trong staging slot. Nếu các thay đổi được hoán đổi vào production slot không như bạn mong đợi, bạn có thể thực hiện cùng một thao tác hoán đổi ngay lập tức để lấy lại "last known good site" của mình.

Mỗi tier App Service plan hỗ trợ một số lượng deployment slot khác nhau. Không có phí bổ sung cho việc sử dụng deployment slot. Để tìm hiểu số lượng slot mà tier ứng dụng của bạn hỗ trợ, hãy truy cập [App Service limits](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#app-service-limits).

Để scale ứng dụng của bạn lên một tier khác, hãy đảm bảo rằng target tier hỗ trợ số lượng slot mà ứng dụng của bạn đã sử dụng. Ví dụ, nếu ứng dụng của bạn có hơn năm slot, bạn không thể scale nó xuống tier **Standard**, vì tier **Standard** chỉ hỗ trợ năm deployment slot.

Khi bạn tạo một new deployment slot, slot mới không có nội dung, ngay cả khi bạn sao chép cài đặt từ một slot khác. Bạn có thể triển khai vào slot từ một repository branch khác hoặc một repository khác.

URL của slot có định dạng `http://sitename-slotname.azurewebsites.net`. Để giữ độ dài URL trong giới hạn hệ thống tên miền cần thiết, tên site được cắt ngắn ở 40 ký tự. Tên site và tên slot kết hợp phải nhỏ hơn 59 ký tự.

### Khám phá hoán đổi slot

Khi bạn hoán đổi hai slot, App Service hoàn thành quy trình sau để đảm bảo rằng target slot không gặp thời gian ngừng hoạt động:

1. Áp dụng các cài đặt sau từ target slot (ví dụ: production slot) cho tất cả các instance của source slot:

   - App settings và connection strings dành riêng cho slot, nếu có.
   - Cài đặt continuous deployment, nếu được bật.
   - Cài đặt xác thực App Service, nếu được bật.

   Khi bất kỳ cài đặt nào được áp dụng cho source slot, thay đổi này sẽ kích hoạt tất cả các instance trong source slot khởi động lại. Trong quá trình **swap with preview**, đây là điểm kết thúc của giai đoạn đầu tiên. Thao tác hoán đổi bị tạm dừng và bạn có thể xác thực rằng source slot hoạt động chính xác với các cài đặt của target slot.

1. Chờ mỗi instance trong source slot hoàn thành việc khởi động lại. Nếu bất kỳ instance nào không khởi động lại, thao tác hoán đổi sẽ khôi phục tất cả các thay đổi về source slot và dừng thao tác.

1. Nếu local cache được bật, hãy kích hoạt khởi tạo local cache bằng cách tạo một HTTP request đến application root ("/") trên mỗi instance của source slot. Chờ cho đến khi mỗi instance trả về bất kỳ HTTP response nào. Khởi tạo local cache gây ra một lần khởi động lại khác trên mỗi instance.

1. Nếu auto swap được bật với custom warm-up, hãy kích hoạt Application Initiation bằng cách tạo một HTTP request đến application root ("/") trên mỗi instance của source slot.

   - Nếu `applicationInitialization` không được chỉ định, hãy kích hoạt một HTTP request đến application root của source slot trên mỗi instance.

   - Một instance được coi là đã làm ấm nếu nó trả về bất kỳ HTTP response nào.

1. Nếu tất cả các instance trên source slot được làm ấm thành công, hoán đổi hai slot bằng cách chuyển đổi các routing rules cho hai slot. Sau bước này, target slot (ví dụ: production slot) có ứng dụng đã được làm ấm trước đó trong source slot.

1. Bây giờ, source slot có ứng dụng trước khi hoán đổi trước đó trong target slot, hãy thực hiện cùng một thao tác bằng cách áp dụng tất cả các cài đặt và khởi động lại các instance.

Tại bất kỳ thời điểm nào của thao tác hoán đổi, tất cả công việc khởi tạo các ứng dụng được hoán đổi đều xảy ra trên source slot. Target slot vẫn online trong khi source slot đang được chuẩn bị và làm ấm, bất kể việc hoán đổi thành công hay thất bại. Để hoán đổi một staging slot với production slot, hãy đảm bảo rằng production slot luôn là target slot. Bằng cách này, thao tác hoán đổi không ảnh hưởng đến ứng dụng production của bạn.

Khi bạn sao chép cấu hình từ một deployment slot khác, cấu hình đã sao chép có thể chỉnh sửa được. Một số yếu tố cấu hình đi theo nội dung qua một lần hoán đổi (không dành riêng cho slot), trong khi các yếu tố cấu hình khác vẫn nằm trong cùng một slot sau một lần hoán đổi (dành riêng cho slot). Bảng sau đây cho thấy các cài đặt thay đổi khi bạn hoán đổi các slot.

| Cài đặt được hoán đổi                                           | Cài đặt không được hoán đổi                            |
| ------------------------------------------------------------------- | ------------------------------------------------------- |
| Cài đặt chung, chẳng hạn như phiên bản framework, 32/64-bit, web sockets | Publishing endpoints                                    |
| App settings (có thể được cấu hình để gắn vào một slot)                 | Custom domain names                                     |
| Connection strings (có thể được cấu hình để gắn vào một slot)           | Nonpublic certificates và TLS/SSL settings             |
| Handler mappings                                                    | Scale settings                                          |
| Public certificates                                                 | WebJobs schedulers                                      |
| WebJobs content                                                     | IP restrictions                                         |
| Hybrid connections                                                  | Always On                                               |
| Azure Content Delivery Network                                      | Diagnostic log settings                                 |
| Service endpoints                                                   | Cross-origin resource sharing (CORS)                    |
| Path mappings                                                       | Virtual network integration                             |
|                                                                     | Managed identities                                      |
|                                                                     | Cài đặt kết thúc bằng hậu tố `_EXTENSION_VERSION` |

:information_source: Để làm cho cài đặt có thể hoán đổi được, hãy thêm app setting `WEBSITE_OVERRIDE_PRESERVE_DEFAULT_STICKY_SLOT_SETTINGS` vào mọi slot của ứng dụng và đặt giá trị của nó thành `0` hoặc `false`. Các cài đặt này hoặc tất cả đều có thể hoán đổi được hoặc không. Bạn không thể chỉ làm cho một số cài đặt có thể hoán đổi được mà không làm cho các cài đặt khác. Managed identities không bao giờ được hoán đổi và không bị ảnh hưởng bởi app setting ghi đè này.

Để cấu hình một app setting hoặc connection string để gắn vào một slot cụ thể (không được hoán đổi), hãy truy cập trang Configuration cho slot đó. Thêm hoặc chỉnh sửa một cài đặt, và sau đó chọn **Deployment slot setting**. Chọn hộp kiểm này cho App Service biết rằng cài đặt không thể hoán đổi được.

### Hoán đổi deployment slot

Bạn có thể hoán đổi deployment slot trên trang Deployment slots và trang Overview của ứng dụng của bạn. Trước khi bạn hoán đổi một ứng dụng từ một deployment slot sang production, hãy đảm bảo rằng production là target slot của bạn và tất cả các cài đặt trong source slot được cấu hình chính xác như bạn muốn chúng có trong production.

#### Hoán đổi deployment slot thủ công

Để hoán đổi deployment slot:

1. Truy cập trang **Deployment slots** của ứng dụng của bạn và chọn **Swap**. Hộp thoại **Swap** hiển thị các cài đặt trong source và target slot đã chọn bị thay đổi.

1. Chọn **Source** và **Target** slot mong muốn. Thông thường, target là production slot. Ngoài ra, hãy chọn các tab **Source Changes** và **Target Changes** và xác minh rằng các thay đổi cấu hình là như mong đợi. Khi bạn hoàn tất, bạn có thể hoán đổi các slot ngay lập tức bằng cách chọn **Swap**.

   Để xem target slot của bạn sẽ chạy như thế nào với các cài đặt mới trước khi hoán đổi thực sự xảy ra, đừng chọn Swap, mà hãy làm theo hướng dẫn trong _Swap with preview_.

1. Khi bạn hoàn tất, hãy đóng hộp thoại bằng cách chọn **Close**.

##### Hoán đổi với bản xem trước (hoán đổi nhiều giai đoạn)

Trước khi bạn hoán đổi vào production làm target slot, hãy xác thực rằng ứng dụng chạy với các cài đặt đã hoán đổi. Source slot cũng được làm ấm trước khi hoàn thành hoán đổi, điều này mong muốn cho các ứng dụng quan trọng.

Khi bạn thực hiện một swap with preview, App Service thực hiện cùng một thao tác hoán đổi nhưng tạm dừng sau bước đầu tiên. Sau đó, bạn có thể xác minh kết quả trên staging slot trước khi hoàn thành hoán đổi.

Nếu bạn hủy hoán đổi, App Service sẽ áp dụng lại các yếu tố cấu hình cho source slot.

Để hoán đổi với bản xem trước:

1. Làm theo các bước trong phần Swap deployment slots, nhưng chọn hộp kiểm **Perform swap with preview**. Hộp thoại hiển thị cho bạn cách cấu hình trong source slot thay đổi trong giai đoạn 1 và cách source và target slot thay đổi trong giai đoạn 2.

1. Khi bạn đã sẵn sàng bắt đầu hoán đổi, chọn **Start Swap**.

   Khi giai đoạn 1 hoàn tất, bạn sẽ được thông báo trong hộp thoại. Xem trước hoán đổi trong source slot bằng cách truy cập `https://<app_name>-<source-slot-name>.azurewebsites.net.`

1. Khi bạn đã sẵn sàng hoàn thành hoán đổi đang chờ xử lý, chọn **Complete Swap** trong **Swap action** và chọn **Complete Swap**.

   Để hủy một hoán đổi đang chờ xử lý, chọn **Cancel Swap** thay vào đó.

1. Khi bạn hoàn tất, hãy đóng hộp thoại bằng cách chọn **Close**.

#### Cấu hình auto swap

Auto swap hợp lý hóa các kịch bản Azure DevOps Services nơi bạn muốn triển khai ứng dụng của mình liên tục với zero cold start và zero downtime cho khách hàng của ứng dụng. Khi auto swap được bật từ một slot vào production, mỗi khi bạn đẩy các thay đổi code của mình vào slot đó, App Service sẽ tự động hoán đổi ứng dụng vào production sau khi source slot được làm ấm.

:information_source: Auto swap hiện không được hỗ trợ trong các ứng dụng web trên Linux và Web App for Containers.

Để cấu hình auto swap:

1. Truy cập trang tài nguyên của ứng dụng của bạn và chọn deployment slot bạn muốn cấu hình để auto swap. Cài đặt nằm trên trang **Configuration** > **General settings**.

1. Đặt **Auto swap enabled** thành **On**. Sau đó chọn target slot mong muốn cho **Auto swap deployment slot**, và chọn **Save** trên command bar.

1. Thực hiện một code push đến source slot. Auto swap xảy ra sau một thời gian ngắn và bản cập nhật được phản ánh tại URL của target slot của bạn.

#### Chỉ định làm ấm tùy chỉnh

Một số ứng dụng có thể yêu cầu các hành động làm ấm tùy chỉnh trước khi hoán đổi. Yếu tố cấu hình `applicationInitialization` trong web.config cho phép bạn chỉ định các hành động khởi tạo tùy chỉnh. Thao tác hoán đổi chờ hành động làm ấm tùy chỉnh này hoàn thành trước khi hoán đổi với target slot. Đây là một đoạn web.config mẫu.

```xml
<system.webServer>
  <applicationInitialization>
    <add initializationPage="/" hostName="[app hostname]" />
    <add initializationPage="/Home/About" hostName="[app hostname]" />
  </applicationInitialization>
</system.webServer>
```

Để biết thêm thông tin về tùy chỉnh yếu tố `applicationInitialization`, hãy xem [Most common deployment slot swap failures and how to fix them](https://ruslany.net/2017/11/most-common-deployment-slot-swap-failures-and-how-to-fix-them/).

Bạn cũng có thể tùy chỉnh hành vi làm ấm với một hoặc cả hai app settings sau:

- `WEBSITE_SWAP_WARMUP_PING_PATH`: Đường dẫn để ping để làm ấm site của bạn. Thêm app setting này bằng cách chỉ định một đường dẫn tùy chỉnh bắt đầu bằng dấu gạch chéo làm giá trị. Ví dụ là `/statuscheck`. Giá trị mặc định là `/`.
- `WEBSITE_SWAP_WARMUP_PING_STATUSES`: Các HTTP response code hợp lệ cho thao tác làm ấm. Thêm app setting này với một danh sách các HTTP code được phân tách bằng dấu phẩy. Ví dụ là `200,202`. Nếu status code trả về không có trong danh sách, các thao tác làm ấm và hoán đổi sẽ bị dừng. Theo mặc định, tất cả các response code đều hợp lệ.
- `WEBSITE_WARMUP_PATH`: Một đường dẫn tương đối trên site nên được ping bất cứ khi nào site khởi động lại (không chỉ trong các lần hoán đổi slot). Các giá trị ví dụ bao gồm `/statuscheck` hoặc đường dẫn gốc, `/`.

#### Khôi phục và giám sát một lần hoán đổi

Nếu bất kỳ lỗi nào xảy ra trong target slot (ví dụ: production slot) sau khi hoán đổi slot, hãy khôi phục các slot về trạng thái trước khi hoán đổi của chúng bằng cách hoán đổi ngay lập tức hai slot đó.

Nếu thao tác hoán đổi mất nhiều thời gian để hoàn thành, bạn có thể lấy thông tin về thao tác hoán đổi trong activity log.

1. Trên trang tài nguyên của ứng dụng của bạn trong portal, trong ngăn bên trái, chọn **Activity log**.

1. Một thao tác hoán đổi xuất hiện trong log query dưới dạng **Swap Web App Slots**. Bạn có thể mở rộng nó và chọn một trong các suboperation hoặc lỗi để xem chi tiết.

### Định tuyến traffic trong App Service

Theo mặc định, tất cả các client request đến URL production của ứng dụng (`http://<app_name>.azurewebsites.net`) được định tuyến đến production slot. Bạn có thể định tuyến một phần traffic đến một slot khác. Tính năng này hữu ích nếu bạn cần phản hồi của người dùng cho một bản cập nhật mới, nhưng bạn chưa sẵn sàng phát hành nó ra production.

#### Tự động định tuyến traffic production

Để tự động định tuyến traffic production:

1. Truy cập trang tài nguyên của ứng dụng của bạn và chọn **Deployment slots**.

1. Trong cột **Traffic** % của slot bạn muốn định tuyến đến, chỉ định một phần trăm (từ 0 đến 100) để biểu thị lượng traffic tổng cộng bạn muốn định tuyến. Chọn **Save**.

Sau khi cài đặt được lưu, phần trăm client được chỉ định sẽ được định tuyến ngẫu nhiên đến nonproduction slot.

Sau khi một client được tự động định tuyến đến một slot cụ thể, nó sẽ được "gắn chặt" vào slot đó trong suốt vòng đời của phiên client đó. Trên trình duyệt client, bạn có thể xem phiên của mình được gắn vào slot nào bằng cách xem cookie `x-ms-routing-name` trong HTTP headers của bạn. Một request được định tuyến đến slot "staging" có cookie `x-ms-routing-name=staging`. Một request được định tuyến đến production slot có cookie `x-ms-routing-name=self`.

#### Định tuyến traffic production thủ công

Ngoài việc định tuyến traffic tự động, App Service có thể định tuyến các request đến một slot cụ thể. Điều này hữu ích khi bạn muốn người dùng của mình có thể chọn tham gia hoặc không tham gia ứng dụng beta của bạn. Để định tuyến traffic production thủ công, bạn sử dụng query parameter `x-ms-routing-name`.

Để cho phép người dùng không tham gia ứng dụng beta của bạn, ví dụ, bạn có thể đặt liên kết này trên trang web của mình:

```html
<a href="<webappname>.azurewebsites.net/?x-ms-routing-name=self">
  Go back to production app
</a>
```

Chuỗi `x-ms-routing-name=self` chỉ định production slot. Trình duyệt client được chuyển hướng đến production slot sau khi truy cập liên kết. Mỗi request tiếp theo có cookie `x-ms-routing-name=self` gắn phiên vào production slot.

Cho phép người dùng tham gia ứng dụng beta của bạn, đặt cùng query parameter với tên của nonproduction slot. Đây là một ví dụ:

```xml
<webappname>.azurewebsites.net/?x-ms-routing-name=staging</webappname>
```

Các slot mới được gán một routing rule là `0%` theo mặc định. Các giá trị mặc định được hiển thị bằng màu xám. Khi bạn đặt rõ ràng giá trị routing rule thành `0%` giá trị được hiển thị bằng màu đen, người dùng của bạn có thể truy cập staging slot thủ công bằng cách sử dụng query parameter `x-ms-routing-name`. Họ không được định tuyến đến slot tự động vì routing percentage được đặt thành 0. Đây là một kịch bản nâng cao trong đó bạn có thể "ẩn" staging slot của mình khỏi công chúng trong khi cho phép các nhóm nội bộ kiểm tra các thay đổi trên slot.