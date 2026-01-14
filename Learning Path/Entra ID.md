# Xác thực và ủy quyền

## Khám phá nền tảng định danh của Microsoft

Nền tảng định danh của Microsoft dành cho nhà phát triển là một bộ công cụ bao gồm dịch vụ xác thực, các thư viện mã nguồn mở và các công cụ quản lý ứng dụng.

### Khám phá nền tảng định danh của Microsoft

Nền tảng định danh của Microsoft giúp bạn xây dựng các ứng dụng mà người dùng và khách hàng của bạn có thể đăng nhập bằng cách sử dụng danh tính Microsoft hoặc tài khoản xã hội của họ, và cung cấp quyền truy cập được ủy quyền vào các API của riêng bạn hoặc các API của Microsoft như Microsoft Graph.

Có một số thành phần tạo nên nền tảng định danh của Microsoft:

- **Dịch vụ xác thực tuân thủ tiêu chuẩn OAuth 2.0 và OpenID Connect** cho phép các nhà phát triển xác thực một số loại danh tính, bao gồm:

  - Tài khoản công việc hoặc trường học, được cung cấp thông qua Microsoft Entra ID
  - Tài khoản Microsoft cá nhân, như Skype, Xbox và Outlook.com
  - Tài khoản xã hội hoặc cục bộ, bằng cách sử dụng Azure Active Directory B2C
  - Tài khoản khách hàng xã hội hoặc cục bộ, bằng cách sử dụng Microsoft Entra External ID

- **Các thư viện mã nguồn mở**: Microsoft Authentication Libraries (MSAL) và hỗ trợ cho các thư viện tuân thủ tiêu chuẩn khác

- **Điểm cuối nền tảng định danh của Microsoft**: Hoạt động với Microsoft Authentication Libraries (MSAL) hoặc bất kỳ thư viện tuân thủ tiêu chuẩn nào khác. Nó triển khai các phạm vi dễ đọc, phù hợp với các tiêu chuẩn ngành.

- **Cổng quản lý ứng dụng**: Trải nghiệm đăng ký và cấu hình trong cổng thông tin Azure, cùng với các khả năng quản lý Azure khác.

- **API cấu hình ứng dụng và PowerShell**: Cấu hình ứng dụng của bạn theo chương trình thông qua Microsoft Graph API và PowerShell để bạn có thể tự động hóa các tác vụ DevOps của mình.

Đối với các nhà phát triển, nền tảng định danh của Microsoft cung cấp tích hợp các đổi mới hiện đại trong không gian định danh và bảo mật như xác thực không mật khẩu, xác thực nâng cao và Truy cập có điều kiện. Bạn không cần tự triển khai chức năng như vậy: các ứng dụng tích hợp với nền tảng định danh của Microsoft tận dụng tự nhiên các đổi mới như vậy.

### Khám phá các hiệu trưởng dịch vụ

Để ủy quyền các chức năng Quản lý danh tính và Truy cập cho Microsoft Entra ID, một ứng dụng phải được đăng ký với một đối tượng thuê Microsoft Entra. Khi bạn đăng ký ứng dụng của mình với Microsoft Entra ID, bạn đang tạo một cấu hình định danh cho ứng dụng của mình cho phép nó tích hợp với Microsoft Entra ID. Khi bạn đăng ký một ứng dụng trong cổng thông tin Azure, bạn chọn xem nó là:

- **Đơn đối tượng thuê**: chỉ có thể truy cập trong đối tượng thuê của bạn
- **Đa đối tượng thuê**: có thể truy cập trong các đối tượng thuê khác

Nếu bạn đăng ký một ứng dụng trong cổng thông tin, một đối tượng ứng dụng (thể hiện duy nhất trên toàn cầu của ứng dụng) và một đối tượng hiệu trưởng dịch vụ sẽ tự động được tạo trong đối tượng thuê gốc của bạn. Bạn cũng có một ID duy nhất trên toàn cầu cho ứng dụng của mình (ID ứng dụng hoặc máy khách). Trong cổng thông tin, bạn sau đó có thể thêm bí mật hoặc chứng chỉ và phạm vi để làm cho ứng dụng của bạn hoạt động, tùy chỉnh thương hiệu của ứng dụng trong hộp thoại đăng nhập, và nhiều hơn nữa.

:information_source: Bạn cũng có thể tạo các đối tượng hiệu trưởng dịch vụ trong một đối tượng thuê bằng cách sử dụng Azure PowerShell, Azure CLI, Microsoft Graph và các công cụ khác.

#### Đối tượng ứng dụng

Một ứng dụng Microsoft Entra được giới hạn trong đối tượng ứng dụng duy nhất của nó. Đối tượng ứng dụng nằm trong đối tượng thuê Microsoft Entra nơi ứng dụng được đăng ký (được gọi là đối tượng thuê "gốc" của ứng dụng). Một đối tượng ứng dụng được sử dụng làm mẫu hoặc bản thiết kế để tạo một hoặc nhiều đối tượng hiệu trưởng dịch vụ. Một hiệu trưởng dịch vụ được tạo trong mọi đối tượng thuê nơi ứng dụng được sử dụng. Tương tự như một lớp trong lập trình hướng đối tượng, đối tượng ứng dụng có một số thuộc tính tĩnh được áp dụng cho tất cả các hiệu trưởng dịch vụ (hoặc phiên bản ứng dụng) được tạo.

Đối tượng ứng dụng mô tả ba khía cạnh của một ứng dụng:

- Cách dịch vụ có thể cấp mã thông báo để truy cập ứng dụng.
- Các tài nguyên mà ứng dụng có thể cần truy cập.
- Các hành động mà ứng dụng có thể thực hiện.

[Thực thể ứng dụng](https://learn.microsoft.com/en-us/graph/api/resources/application) của Microsoft Graph định nghĩa lược đồ cho các thuộc tính của đối tượng ứng dụng.

#### Đối tượng hiệu trưởng dịch vụ

Để truy cập các tài nguyên được bảo mật bởi một đối tượng thuê Microsoft Entra, thực thể yêu cầu quyền truy cập phải được đại diện bởi một hiệu trưởng bảo mật. Điều này đúng cho cả người dùng (hiệu trưởng người dùng) và ứng dụng (hiệu trưởng dịch vụ).

Hiệu trưởng bảo mật định nghĩa chính sách truy cập và quyền cho người dùng/ứng dụng trong đối tượng thuê Microsoft Entra. Điều này cho phép các tính năng cốt lõi như xác thực người dùng/ứng dụng trong quá trình đăng nhập, và ủy quyền trong quá trình truy cập tài nguyên.

Có ba loại hiệu trưởng dịch vụ:

- **Ứng dụng** - Loại hiệu trưởng dịch vụ này là đại diện cục bộ, hoặc phiên bản ứng dụng, của một đối tượng ứng dụng toàn cầu trong một đối tượng thuê hoặc thư mục duy nhất. Một hiệu trưởng dịch vụ được tạo trong mỗi đối tượng thuê nơi ứng dụng được sử dụng, và tham chiếu đến đối tượng ứng dụng duy nhất trên toàn cầu. Đối tượng hiệu trưởng dịch vụ định nghĩa những gì ứng dụng thực sự có thể làm trong đối tượng thuê cụ thể, ai có thể truy cập ứng dụng và ứng dụng có thể truy cập tài nguyên nào.
- **Danh tính được quản lý** - Loại hiệu trưởng dịch vụ này được sử dụng để đại diện cho một [danh tính được quản lý](https://learn.microsoft.com/en-us/azure/active-directory/managed-identities-azure-resources/overview). Danh tính được quản lý cung cấp một danh tính cho các ứng dụng để sử dụng khi kết nối với các tài nguyên hỗ trợ xác thực Microsoft Entra. Khi một danh tính được quản lý được bật, một hiệu trưởng dịch vụ đại diện cho danh tính được quản lý đó được tạo trong đối tượng thuê của bạn. Các hiệu trưởng dịch vụ đại diện cho danh tính được quản lý có thể được cấp quyền truy cập và quyền, nhưng không thể được cập nhật hoặc sửa đổi trực tiếp.
- **Cũ** - Loại hiệu trưởng dịch vụ này đại diện cho một ứng dụng cũ, là một ứng dụng được tạo trước khi các đăng ký ứng dụng được giới thiệu hoặc một ứng dụng được tạo thông qua các trải nghiệm cũ. Một hiệu trưởng dịch vụ cũ có thể có:
  - thông tin xác thực
  - tên hiệu trưởng dịch vụ
  - URL phản hồi
  - và các thuộc tính khác mà một người dùng được ủy quyền có thể chỉnh sửa, nhưng không có đăng ký ứng dụng liên quan.

#### Mối quan hệ giữa các đối tượng ứng dụng và các hiệu trưởng dịch vụ

Đối tượng ứng dụng là đại diện _toàn cầu_ của ứng dụng của bạn để sử dụng trên tất cả các đối tượng thuê, và hiệu trưởng dịch vụ là đại diện _cục bộ_ để sử dụng trong một đối tượng thuê cụ thể. Đối tượng ứng dụng đóng vai trò là mẫu từ đó các thuộc tính chung và mặc định được _xuất phát_ để sử dụng trong việc tạo các đối tượng hiệu trưởng dịch vụ tương ứng.

Một đối tượng ứng dụng có:

- Mối quan hệ một-một với ứng dụng phần mềm, và
- Mối quan hệ một-nhiều với các đối tượng hiệu trưởng dịch vụ tương ứng của nó.

Một hiệu trưởng dịch vụ phải được tạo trong mỗi đối tượng thuê nơi ứng dụng được sử dụng để thiết lập một danh tính để đăng nhập và/hoặc truy cập vào các tài nguyên được bảo mật bởi đối tượng thuê. Một ứng dụng đơn đối tượng thuê chỉ có một hiệu trưởng dịch vụ (trong đối tượng thuê gốc của nó), được tạo và đồng ý sử dụng trong quá trình đăng ký ứng dụng. Một ứng dụng đa đối tượng thuê cũng có một hiệu trưởng dịch vụ được tạo trong mỗi đối tượng thuê nơi một người dùng từ đối tượng thuê đó đồng ý sử dụng nó.

### Khám phá các quyền và sự đồng ý

Các ứng dụng tích hợp với nền tảng định danh của Microsoft tuân theo một mô hình ủy quyền cho phép người dùng và quản trị viên kiểm soát cách dữ liệu có thể được truy cập.

Nền tảng định danh của Microsoft triển khai giao thức ủy quyền OAuth 2.0. [OAuth 2.0](https://learn.microsoft.com/en-us/azure/active-directory/develop/active-directory-v2-protocols) là một phương pháp thông qua đó một ứng dụng bên thứ ba có thể truy cập các tài nguyên được lưu trữ trên web thay mặt cho một người dùng. Bất kỳ tài nguyên được lưu trữ trên web nào tích hợp với nền tảng định danh của Microsoft đều có một định danh tài nguyên, hoặc _URI ID ứng dụng_.

Dưới đây là một số ví dụ về các tài nguyên được lưu trữ trên web của Microsoft:

- Microsoft Graph: <https://graph.microsoft.com>
- Microsoft 365 Mail API: <https://outlook.office.com>
- Azure Key Vault: <https://vault.azure.net>

Điều tương tự cũng đúng đối với bất kỳ tài nguyên bên thứ ba nào được tích hợp với nền tảng định danh của Microsoft. Bất kỳ tài nguyên nào trong số này cũng có thể định nghĩa một tập hợp các quyền có thể được sử dụng để chia chức năng của tài nguyên đó thành các phần nhỏ hơn. Khi chức năng của tài nguyên được chia thành các tập hợp quyền nhỏ, các ứng dụng bên thứ ba có thể được xây dựng để chỉ yêu cầu các quyền mà chúng cần để thực hiện chức năng của mình. Người dùng và quản trị viên có thể biết ứng dụng có thể truy cập dữ liệu nào.

Trong OAuth 2.0, các loại tập hợp quyền này được gọi là _scopes_. Chúng cũng thường được gọi là _permissions_. Trong nền tảng định danh của Microsoft, một quyền được biểu diễn dưới dạng một giá trị chuỗi. Một ứng dụng yêu cầu các quyền mà nó cần bằng cách chỉ định quyền trong tham số truy vấn `scope`. Nền tảng định danh hỗ trợ một số [phạm vi OpenID Connect](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent#openid-connect-scopes) được xác định rõ và các quyền dựa trên tài nguyên (mỗi quyền được chỉ ra bằng cách thêm giá trị quyền vào định danh tài nguyên hoặc URI ID ứng dụng). Ví dụ, chuỗi quyền `https://graph.microsoft.com/Calendars.Read` được sử dụng để yêu cầu quyền đọc lịch của người dùng trong Microsoft Graph.

Một ứng dụng thường yêu cầu các quyền này bằng cách chỉ định các phạm vi trong các yêu cầu đến điểm cuối ủy quyền của nền tảng định danh của Microsoft. Tuy nhiên, một số quyền đặc quyền cao chỉ có thể được cấp thông qua sự đồng ý của quản trị viên. Chúng có thể được yêu cầu hoặc cấp bằng cách sử dụng [điểm cuối đồng ý của quản trị viên](https://learn.microsoft.com/en-us/azure/active-directory/develop/v2-permissions-and-consent#admin-restricted-permissions).

:information_source: Trong các yêu cầu đến các điểm cuối ủy quyền, mã thông báo hoặc đồng ý cho nền tảng Định danh Microsoft, nếu định danh tài nguyên bị bỏ qua trong tham số phạm vi, tài nguyên được giả định là Microsoft Graph. Ví dụ, `scope=User.Read` tương đương với `https://graph.microsoft.com/User.Read`.

#### Các loại quyền

Nền tảng định danh của Microsoft hỗ trợ hai loại quyền: _quyền truy cập được ủy quyền_ và _quyền truy cập chỉ dành cho ứng dụng_.

- **Quyền truy cập được ủy quyền** được sử dụng bởi các ứng dụng có người dùng đã đăng nhập. Đối với các ứng dụng này, người dùng hoặc quản trị viên đồng ý với các quyền mà ứng dụng yêu cầu. Ứng dụng được ủy quyền quyền hành động như một người dùng đã đăng nhập khi nó thực hiện các cuộc gọi đến tài nguyên mục tiêu.
- **Các quyền truy cập chỉ dành cho ứng dụng** được sử dụng bởi các ứng dụng chạy mà không có người dùng đã đăng nhập, ví dụ, các ứng dụng chạy dưới dạng dịch vụ nền hoặc daemon. Chỉ quản trị viên mới có thể đồng ý với các quyền truy cập chỉ dành cho ứng dụng.

#### Các loại sự đồng ý

Các ứng dụng trong nền tảng định danh của Microsoft dựa vào sự đồng ý để có quyền truy cập vào các tài nguyên hoặc API cần thiết. Có nhiều loại sự đồng ý mà ứng dụng của bạn có thể cần biết để thành công. Nếu bạn đang định nghĩa các quyền, bạn cũng sẽ cần hiểu cách người dùng của bạn có quyền truy cập vào ứng dụng hoặc API của bạn.

Có ba loại sự đồng ý: _sự đồng ý tĩnh của người dùng_, _sự đồng ý tăng dần và động của người dùng_, và _sự đồng ý của quản trị viên_.

##### Sự đồng ý tĩnh của người dùng

Trong kịch bản đồng ý tĩnh của người dùng, bạn phải chỉ định tất cả các quyền mà nó cần trong cấu hình của ứng dụng trong cổng thông tin Azure. Nếu người dùng (hoặc quản trị viên, tùy theo trường hợp) chưa cấp quyền cho ứng dụng này, thì nền tảng định danh của Microsoft sẽ nhắc người dùng cung cấp sự đồng ý vào thời điểm này. Các quyền tĩnh cũng cho phép quản trị viên đồng ý thay mặt cho tất cả người dùng trong tổ chức.

Trong khi các quyền tĩnh của ứng dụng được định nghĩa trong cổng thông tin Azure giữ cho mã gọn gàng và đơn giản, nó trình bày một số vấn đề có thể xảy ra cho các nhà phát triển:

- Ứng dụng cần yêu cầu tất cả các quyền mà nó từng cần khi người dùng đăng nhập lần đầu tiên. Điều này có thể dẫn đến một danh sách dài các quyền làm người dùng cuối không muốn chấp thuận quyền truy cập của ứng dụng khi đăng nhập lần đầu.
- Ứng dụng cần biết tất cả các tài nguyên mà nó từng truy cập trước thời hạn. Rất khó để tạo các ứng dụng có thể truy cập một số lượng tài nguyên tùy ý.

##### Sự đồng ý tăng dần và động của người dùng

Với điểm cuối nền tảng định danh của Microsoft, bạn có thể bỏ qua các quyền tĩnh được định nghĩa trong thông tin đăng ký ứng dụng trong cổng thông tin Azure và yêu cầu các quyền một cách tăng dần thay thế. Bạn có thể yêu cầu một tập hợp tối thiểu các quyền ban đầu và yêu cầu thêm theo thời gian khi khách hàng sử dụng nhiều tính năng hơn của ứng dụng.

Để làm như vậy, bạn có thể chỉ định các phạm vi mà ứng dụng của bạn cần bất cứ lúc nào bằng cách bao gồm các phạm vi mới trong tham số `scope` khi yêu cầu mã thông báo truy cập - mà không cần phải định nghĩa trước chúng trong thông tin đăng ký ứng dụng. Nếu người dùng chưa đồng ý với các phạm vi mới được thêm vào yêu cầu, họ sẽ được nhắc đồng ý chỉ với các quyền mới. Sự đồng ý tăng dần, hoặc động, chỉ áp dụng cho các quyền được ủy quyền chứ không áp dụng cho các quyền truy cập chỉ dành cho ứng dụng.

:bangbang: Sự đồng ý động có thể tiện lợi, nhưng trình bày một thách thức lớn đối với các quyền yêu cầu sự đồng ý của quản trị viên, vì trải nghiệm đồng ý của quản trị viên không biết về các quyền đó tại thời điểm đồng ý. Nếu bạn yêu cầu các quyền đặc quyền của quản trị viên hoặc nếu ứng dụng của bạn sử dụng sự đồng ý động, bạn phải đăng ký tất cả các quyền trong cổng thông tin Azure (không chỉ tập hợp con các quyền yêu cầu sự đồng ý của quản trị viên). Điều này cho phép quản trị viên đối tượng thuê đồng ý thay mặt cho tất cả người dùng của họ.

##### Sự đồng ý của quản trị viên

Sự đồng ý của quản trị viên là bắt buộc khi ứng dụng của bạn cần quyền truy cập vào một số quyền đặc quyền cao. Sự đồng ý của quản trị viên đảm bảo rằng quản trị viên có một số kiểm soát khác trước khi ủy quyền các ứng dụng hoặc người dùng truy cập dữ liệu đặc quyền cao từ tổ chức.

Sự đồng ý của quản trị viên được thực hiện thay mặt cho một tổ chức vẫn yêu cầu các quyền tĩnh được đăng ký cho ứng dụng. Đặt các quyền đó cho các ứng dụng trong cổng thông tin đăng ký ứng dụng nếu bạn cần một quản trị viên để cấp quyền thay mặt cho toàn bộ tổ chức. Điều này làm giảm các chu kỳ cần thiết của quản trị viên tổ chức để thiết lập ứng dụng.

#### Yêu cầu sự đồng ý của từng người dùng

Trong một yêu cầu ủy quyền OpenID Connect hoặc OAuth 2.0, một ứng dụng có thể yêu cầu các quyền mà nó cần bằng cách sử dụng tham số truy vấn phạm vi. Ví dụ, khi một người dùng đăng nhập vào một ứng dụng, ứng dụng gửi một yêu cầu như ví dụ sau. Các ngắt dòng được thêm vào để dễ đọc.

```http
GET https://login.microsoftonline.com/common/oauth2/v2.0/authorize?
client_id=00001111-aaaa-2222-bbbb-3333cccc4444
&response_type=code
&redirect_uri=http%3A%2F%2Flocalhost%2Fmyapp%2F
&response_mode=query
&scope=
https%3A%2F%2Fgraph.microsoft.com%2Fcalendars.read%20
https%3A%2F%2Fgraph.microsoft.com%2Fmail.send
&state=12345
```

Tham số `scope` là một danh sách các quyền được ủy quyền được phân tách bằng dấu cách mà ứng dụng đang yêu cầu. Mỗi quyền được chỉ ra bằng cách thêm giá trị quyền vào định danh tài nguyên (URI ID ứng dụng). Trong ví dụ yêu cầu, ứng dụng cần quyền đọc lịch của người dùng và gửi thư thay mặt người dùng.

Sau khi người dùng nhập thông tin đăng nhập của họ, nền tảng định danh của Microsoft kiểm tra một bản ghi khớp về sự đồng ý của người dùng. Nếu người dùng chưa đồng ý với bất kỳ quyền nào được yêu cầu trong quá khứ, và nếu quản trị viên chưa đồng ý với các quyền này thay mặt cho toàn bộ tổ chức, nền tảng định danh của Microsoft sẽ yêu cầu người dùng cấp các quyền được yêu cầu.

### Khám phá truy cập có điều kiện

Tính năng Conditional Access trong Microsoft Entra ID cung cấp một trong một số cách mà bạn có thể sử dụng để bảo mật ứng dụng của mình và bảo vệ một dịch vụ. Conditional Access cho phép các nhà phát triển và khách hàng doanh nghiệp bảo vệ các dịch vụ theo nhiều cách bao gồm:

- [Xác thực đa yếu tố](https://learn.microsoft.com/en-us/azure/active-directory/authentication/concept-mfa-howitworks)
- Chỉ cho phép các thiết bị đã đăng ký Intune truy cập các dịch vụ cụ thể
- Hạn chế vị trí người dùng và phạm vi IP

#### Conditional Access ảnh hưởng đến một ứng dụng như thế nào?

Trong hầu hết các trường hợp phổ biến, Conditional Access không thay đổi hành vi của ứng dụng hoặc yêu cầu bất kỳ thay đổi nào từ nhà phát triển. Chỉ trong một số trường hợp nhất định khi một ứng dụng yêu cầu mã thông báo cho một dịch vụ một cách gián tiếp hoặc im lặng, thì ứng dụng đó mới yêu cầu thay đổi mã để xử lý các thách thức Conditional Access. Nó có thể đơn giản như thực hiện một yêu cầu đăng nhập tương tác.

Cụ thể, các kịch bản sau yêu cầu mã để xử lý các thách thức Conditional Access:

- Các ứng dụng thực hiện luồng on-behalf-of
- Các ứng dụng truy cập nhiều dịch vụ/tài nguyên
- Các ứng dụng trang đơn sử dụng MSAL.js
- Các ứng dụng web gọi một tài nguyên

Các chính sách Conditional Access có thể được áp dụng cho ứng dụng và cả API web mà ứng dụng của bạn truy cập. Tùy thuộc vào kịch bản, một khách hàng doanh nghiệp có thể áp dụng và xóa các chính sách Conditional Access bất cứ lúc nào. Để ứng dụng của bạn tiếp tục hoạt động khi một chính sách mới được áp dụng, hãy triển khai xử lý thách thức.

#### Các ví dụ về Conditional Access

Một số kịch bản yêu cầu thay đổi mã để xử lý Conditional Access trong khi những kịch bản khác hoạt động như bình thường. Dưới đây là một vài kịch bản sử dụng Conditional Access để thực hiện xác thực đa yếu tố mang lại một số thông tin chi tiết về sự khác biệt.

- Bạn đang xây dựng một ứng dụng iOS đơn đối tượng thuê và áp dụng một chính sách Conditional Access. Ứng dụng đăng nhập một người dùng và không yêu cầu quyền truy cập vào một API. Khi người dùng đăng nhập, chính sách sẽ tự động được kích hoạt và người dùng cần thực hiện xác thực đa yếu tố.
- Bạn đang xây dựng một ứng dụng sử dụng dịch vụ tầng giữa để truy cập một API hạ nguồn. Một khách hàng doanh nghiệp tại công ty sử dụng ứng dụng này áp dụng một chính sách cho API hạ nguồn. Khi người dùng cuối đăng nhập, ứng dụng yêu cầu quyền truy cập vào tầng giữa và gửi mã thông báo. Tầng giữa thực hiện luồng on-behalf-of để yêu cầu quyền truy cập vào API hạ nguồn. Tại thời điểm này, một "thách thức" yêu cầu được trình bày cho tầng giữa. Tầng giữa gửi thách thức trở lại ứng dụng, ứng dụng cần tuân thủ chính sách Conditional Access.

## Triển khai xác thực bằng cách sử dụng Thư viện xác thực của Microsoft

Thư viện xác thực của Microsoft (MSAL) cho phép các nhà phát triển lấy mã thông báo từ nền tảng định danh của Microsoft để xác thực người dùng và truy cập các API web được bảo mật.

### Khám phá Thư viện xác thực của Microsoft

Thư viện xác thực của Microsoft (MSAL) cho phép các nhà phát triển lấy mã thông báo bảo mật từ nền tảng định danh của Microsoft để xác thực người dùng và truy cập các API web được bảo mật. Nó có thể được sử dụng để cung cấp quyền truy cập an toàn vào Microsoft Graph, các API Microsoft khác, các API web của bên thứ ba hoặc API web của riêng bạn. MSAL hỗ trợ nhiều kiến trúc và nền tảng ứng dụng khác nhau bao gồm .NET, JavaScript, Java, Python, Android và iOS.

MSAL cung cấp cho bạn nhiều cách để lấy mã thông báo, với một API nhất quán cho nhiều nền tảng. Sử dụng MSAL mang lại các lợi ích sau:

- Không cần trực tiếp sử dụng các thư viện OAuth hoặc mã hóa chống lại giao thức trong ứng dụng của bạn.
- Lấy mã thông báo thay mặt cho người dùng hoặc thay mặt cho một ứng dụng (khi áp dụng cho nền tảng).
- Duy trì bộ nhớ đệm mã thông báo và làm mới mã thông báo cho bạn khi chúng sắp hết hạn. Bạn không cần tự xử lý việc hết hạn mã thông báo.
- Giúp bạn chỉ định đối tượng mà bạn muốn ứng dụng của mình đăng nhập.
- Giúp bạn thiết lập ứng dụng của mình từ các tệp cấu hình.
- Giúp bạn khắc phục sự cố ứng dụng của mình bằng cách phơi bày các ngoại lệ có thể hành động, ghi nhật ký và đo lường.

#### Các loại và kịch bản ứng dụng

Sử dụng MSAL, một mã thông báo có thể được lấy từ nhiều loại ứng dụng: ứng dụng web, API web, ứng dụng trang đơn (JavaScript), ứng dụng di động và gốc, và các ứng dụng daemon và phía máy chủ. MSAL hiện hỗ trợ các nền tảng và framework được liệt kê trong bảng sau.

| Thư viện                | Các nền tảng và framework được hỗ trợ                                                               |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| MSAL for Android       | Android                                                                                          |
| MSAL Angular           | Các ứng dụng trang đơn với các framework Angular và Angular.js                                          |
| MSAL for iOS và macOS | iOS và macOS                                                                                    |
| MSAL Go (Xem trước)      | Windows, macOS, Linux                                                                            |
| MSAL Java              | Windows, macOS, Linux                                                                            |
| MSAL.js                | Các framework JavaScript/TypeScript như Vue.js, Ember.js, hoặc Durandal.js                        |
| MSAL.NET               | .NET Framework, .NET, .NET MAUI, WINUI, Xamarin Android, Xamarin iOS, Universal Windows Platform |
| MSAL Node              | Các ứng dụng web với Express, các ứng dụng máy tính để bàn với Electron, các ứng dụng console đa nền tảng                   |
| MSAL Python            | Windows, macOS, Linux                                                                            |
| MSAL React             | Các ứng dụng trang đơn với React và các thư viện dựa trên React (Next.js, Gatsby.js)                       |

#### Các luồng xác thực

Bảng sau đây cho thấy một số luồng xác thực khác nhau được cung cấp bởi Thư viện xác thực của Microsoft (MSAL). Các luồng này có thể được sử dụng trong các kịch bản ứng dụng khác nhau.

| Luồng xác thực                     | Cho phép                                                                                                                                                                                          | Các loại ứng dụng được hỗ trợ               |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| Mã ủy quyền                      | Đăng nhập người dùng và truy cập các API web thay mặt người dùng.                                                                                                                                       | Máy tính để bàn, Di động, SPA (yêu cầu PKCE), Web |
| Thông tin xác thực máy khách                      | Truy cập các API web bằng cách sử dụng danh tính của chính ứng dụng. Thường được sử dụng cho giao tiếp máy chủ-máy chủ và các tập lệnh tự động không yêu cầu tương tác người dùng.                       | Daemon                                    |
| Mã thiết bị                             | Đăng nhập người dùng và truy cập các API web thay mặt người dùng trên các thiết bị bị giới hạn đầu vào như TV thông minh và các thiết bị IoT. Cũng được sử dụng bởi các ứng dụng giao diện dòng lệnh (CLI).                   | Máy tính để bàn, Di động                           |
| Cấp ngầm                          | Đăng nhập người dùng và truy cập các API web thay mặt người dùng. Luồng cấp ngầm không còn được khuyến nghị - thay vào đó hãy sử dụng mã ủy quyền với PKCE.                                          | SPA, Web                                  |
| Thay mặt (OBO)                      | Truy cập từ một API web "thượng nguồn" đến một API web "hạ nguồn" thay mặt người dùng. Danh tính người dùng và các quyền được ủy quyền được chuyển đến API hạ nguồn từ API thượng nguồn. | API web                                   |
| Tên người dùng/mật khẩu (ROPC)                | Cho phép một ứng dụng đăng nhập người dùng bằng cách trực tiếp xử lý mật khẩu của họ. Luồng ROPC KHÔNG được khuyến nghị.                                                                                 | Máy tính để bàn, Di động                           |
| Xác thực Windows tích hợp (IWA) | Cho phép các ứng dụng trên các máy tính tham gia miền hoặc Microsoft Entra lấy mã thông báo một cách im lặng (không có bất kỳ tương tác UI nào từ người dùng).                                                        | Máy tính để bàn, Di động                           |

##### Các ứng dụng máy khách công cộng và máy khách bí mật

Thư viện xác thực của Microsoft (MSAL) định nghĩa hai loại máy khách; máy khách công cộng và máy khách bí mật. Một máy khách là một thực thể phần mềm có một định danh duy nhất được gán bởi một nhà cung cấp định danh. Các loại máy khách khác nhau dựa trên khả năng của chúng để xác thực một cách an toàn với máy chủ ủy quyền và để giữ thông tin chứng minh định danh nhạy cảm để người dùng không thể truy cập hoặc biết được trong phạm vi truy cập của nó.

Khi kiểm tra bản chất công cộng hay bí mật của một máy khách nhất định, chúng tôi đang đánh giá khả năng của máy khách đó để chứng minh danh tính của mình cho máy chủ ủy quyền. Điều này quan trọng vì máy chủ ủy quyền phải có khả năng tin cậy danh tính của máy khách để cấp mã thông báo truy cập.

- **Các ứng dụng máy khách công cộng** chạy trên các thiết bị, chẳng hạn như máy tính để bàn, các API không có trình duyệt, các ứng dụng di động hoặc các ứng dụng trình duyệt phía máy khách. Chúng không thể được tin cậy để giữ bí mật ứng dụng một cách an toàn, vì vậy chúng chỉ có thể truy cập các API web thay mặt người dùng. Bất cứ khi nào mã nguồn, hoặc mã bytecode đã biên dịch của một ứng dụng nhất định, được truyền đi bất cứ đâu mà nó có thể được đọc, tháo rời, hoặc kiểm tra bằng cách khác bởi các bên không đáng tin cậy. Vì chúng cũng chỉ hỗ trợ các luồng máy khách công cộng và không thể giữ các bí mật thời gian cấu hình, chúng không thể có các bí mật máy khách.
- **Các ứng dụng máy khách bí mật** chạy trên các máy chủ, chẳng hạn như các ứng dụng web, các ứng dụng API web hoặc các ứng dụng dịch vụ/daemon. Chúng được coi là khó truy cập bởi người dùng hoặc kẻ tấn công, và do đó có thể giữ các bí mật thời gian cấu hình một cách đầy đủ để khẳng định bằng chứng về danh tính của nó. ID máy khách được phơi bày thông qua trình duyệt web, nhưng bí mật chỉ được chuyển qua kênh phụ và không bao giờ được phơi bày trực tiếp.

### Khởi tạo các ứng dụng máy khách

Với MSAL.NET 3.x, cách được khuyến nghị để khởi tạo một ứng dụng là sử dụng các trình xây dựng ứng dụng: `PublicClientApplicationBuilder` và `ConfidentialClientApplicationBuilder`. Chúng cung cấp một cơ chế mạnh mẽ để cấu hình ứng dụng từ mã, hoặc từ một tệp cấu hình, hoặc thậm chí bằng cách kết hợp cả hai cách tiếp cận.

Trước khi khởi tạo một ứng dụng, bạn cần đăng ký nó để ứng dụng của bạn có thể được tích hợp với nền tảng định danh của Microsoft. Sau khi đăng ký, bạn có thể cần các thông tin sau (có thể tìm thấy trong cổng thông tin Azure):

- **ID ứng dụng (máy khách)** - Đây là một chuỗi đại diện cho một GUID.
- **ID thư mục (đối tượng thuê)** - Cung cấp các khả năng quản lý định danh và truy cập (IAM) cho các ứng dụng và tài nguyên được sử dụng bởi tổ chức của bạn. Nó có thể chỉ định nếu bạn đang viết một ứng dụng nghiệp vụ chỉ dành riêng cho tổ chức của bạn (còn được gọi là ứng dụng đơn đối tượng thuê).
- URL nhà cung cấp định danh (được đặt tên là **instance**) và đối tượng đăng nhập cho ứng dụng của bạn. Hai tham số này được gọi chung là quyền hạn.
- **Thông tin xác thực máy khách** - có thể ở dạng bí mật ứng dụng (chuỗi bí mật máy khách) hoặc chứng chỉ (thuộc loại `X509Certificate2`) nếu đó là một ứng dụng máy khách bí mật.
- Đối với các ứng dụng web, và đôi khi đối với các ứng dụng máy khách công cộng (đặc biệt là khi ứng dụng của bạn cần sử dụng một broker), bạn cần đặt **URI chuyển hướng** nơi nhà cung cấp định danh sẽ liên hệ lại ứng dụng của bạn bằng các mã thông báo bảo mật.

#### Khởi tạo các ứng dụng máy khách công cộng và bí mật từ mã

Đoạn mã sau khởi tạo một ứng dụng máy khách công cộng, đăng nhập người dùng vào đám mây công cộng Microsoft Azure, bằng tài khoản công việc và trường học của họ, hoặc tài khoản Microsoft cá nhân của họ.

```csharp
IPublicClientApplication app = PublicClientApplicationBuilder.Create(clientId).Build();
```

Tương tự, đoạn mã sau khởi tạo một ứng dụng bí mật (một ứng dụng web nằm tại `https://myapp.azurewebsites.net`) xử lý mã thông báo từ người dùng trong đám mây công cộng Microsoft Azure, bằng tài khoản công việc và trường học của họ, hoặc tài khoản Microsoft cá nhân của họ. Ứng dụng được xác định với nhà cung cấp định danh bằng cách chia sẻ một bí mật máy khách:

```csharp
string redirectUri = "https://myapp.azurewebsites.net";
IConfidentialClientApplication app = ConfidentialClientApplicationBuilder.Create(clientId)
    .WithClientSecret(clientSecret)
    .WithRedirectUri(redirectUri )
    .Build();
```

#### Các sửa đổi của Builder

Trong các đoạn mã sử dụng trình xây dựng ứng dụng, các phương thức `.With` có thể được áp dụng làm các sửa đổi (ví dụ, `.WithAuthority` và `.WithRedirectUri`).

- Sửa đổi `.WithAuthority`: Sửa đổi `.WithAuthority` đặt quyền hạn mặc định của ứng dụng thành một quyền hạn Microsoft Entra, với khả năng chọn Azure Cloud, đối tượng, đối tượng thuê (ID đối tượng thuê hoặc tên miền), hoặc trực tiếp cung cấp URI quyền hạn.

  ```csharp
  IPublicClientApplication app;
  app = PublicClientApplicationBuilder.Create(clientId)
      .WithAuthority(AzureCloudInstance.AzurePublic, tenantId)
      .Build();
  ```

- Sửa đổi `.WithRedirectUri`: Sửa đổi `.WithRedirectUri` ghi đè URI chuyển hướng mặc định.

  ```csharp
  IPublicClientApplication app;
  app = PublicClientApplicationBuilder.Create(client_id)
      .WithAuthority(AzureCloudInstance.AzurePublic, tenant_id)
      .WithRedirectUri("http://localhost")
      .Build();
  ```

#### Các sửa đổi chung cho các ứng dụng máy khách công cộng và bí mật

Bảng dưới đây liệt kê một số sửa đổi mà bạn có thể đặt trên một máy khách công cộng hoặc bí mật.

| Sửa đổi                                            | Mô tả                                                                                                                                                                                                            |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| .WithAuthority()                                    | Đặt quyền hạn mặc định của ứng dụng thành một quyền hạn Microsoft Entra, với khả năng chọn Azure Cloud, đối tượng, đối tượng thuê (ID đối tượng thuê hoặc tên miền), hoặc trực tiếp cung cấp URI quyền hạn. |
| .WithTenantId(string tenantId)                      | Ghi đè ID đối tượng thuê, hoặc mô tả đối tượng thuê.                                                                                                                                                                    |
| .WithClientId(string)                               | Ghi đè ID máy khách.                                                                                                                                                                                               |
| .WithRedirectUri(string redirectUri)                | Ghi đè URI chuyển hướng mặc định. Điều này hữu ích cho các kịch bản yêu cầu một broker.                                                                                                                                   |
| .WithComponent(string)                              | Đặt tên thư viện sử dụng MSAL.NET (vì lý do đo lường từ xa).                                                                                                                                                   |
| .WithDebugLoggingCallback()                         | Nếu được gọi, ứng dụng gọi Debug.Write chỉ đơn giản là bật theo dõi gỡ lỗi.                                                                                                                                         |
| .WithLogging()                                      | Nếu được gọi, ứng dụng gọi một hàm callback với các dấu vết gỡ lỗi.                                                                                                                                                     |
| .WithTelemetry(TelemetryCallback telemetryCallback) | Đặt đại biểu được sử dụng để gửi đo lường từ xa.                                                                                                                                                                              |

#### Các sửa đổi dành riêng cho các ứng dụng máy khách bí mật

Các sửa đổi dành riêng cho trình xây dựng ứng dụng máy khách bí mật có thể tìm thấy trong lớp `ConfidentialClientApplicationBuilder`. Các phương thức khác nhau có thể tìm thấy trong [tài liệu Azure SDK for .NET](https://learn.microsoft.com/en-us/dotnet/api/microsoft.identity.client.confidentialclientapplicationbuilder).

Các sửa đổi như `.WithCertificate(X509Certificate2 certificate)` và `.WithClientSecret(string clientSecret)` loại trừ lẫn nhau. Nếu bạn cung cấp cả hai, MSAL sẽ ném ra một ngoại lệ có ý nghĩa.