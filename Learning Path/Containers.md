# Containers

## Quản lý hình ảnh container trong Azure Container Registry

Azure Container Registry (ACR) là một dịch vụ đăng ký Docker riêng tư, được quản lý dựa trên Docker Registry 2.0 mã nguồn mở. Tạo và duy trì các sổ đăng ký container Azure để lưu trữ và quản lý các hình ảnh container Docker riêng tư của bạn.

### Khám phá Azure Container Registry

Azure Container Registry (ACR) là một dịch vụ đăng ký được quản lý dựa trên Docker Registry 2.0 mã nguồn mở. Tạo và duy trì các sổ đăng ký container Azure để lưu trữ và quản lý các hình ảnh container và các tạo phẩm liên quan của bạn.

Sử dụng dịch vụ ACR với các quy trình phát triển và triển khai container hiện có của bạn, hoặc sử dụng Azure Container Registry Tasks để xây dựng hình ảnh container trong Azure. Xây dựng theo yêu cầu, hoặc tự động hóa hoàn toàn các bản dựng với các trình kích hoạt như commit mã nguồn và cập nhật hình ảnh cơ sở.

#### Các trường hợp sử dụng

Kéo hình ảnh từ một sổ đăng ký container Azure đến các mục tiêu triển khai khác nhau:

- **Hệ thống điều phối có thể mở rộng** quản lý các ứng dụng được đóng gói trên các cụm máy chủ, bao gồm Kubernetes, DC/OS và Docker Swarm.
- **Các dịch vụ Azure** hỗ trợ xây dựng và chạy các ứng dụng ở quy mô lớn, bao gồm Azure Kubernetes Service (AKS), App Service, Batch và Service Fabric.

Các nhà phát triển cũng có thể đẩy lên một sổ đăng ký container như một phần của quy trình phát triển container. Ví dụ, nhắm mục tiêu một sổ đăng ký container từ một công cụ tích hợp và phân phối liên tục như Azure Pipelines hoặc Jenkins.

Định cấu hình ACR Tasks để tự động xây dựng lại các hình ảnh ứng dụng khi các hình ảnh cơ sở của chúng được cập nhật, hoặc tự động hóa việc xây dựng hình ảnh khi nhóm của bạn commit mã vào một kho Git. Tạo các tác vụ nhiều bước để tự động hóa việc xây dựng, kiểm tra và vá nhiều hình ảnh container song song trên đám mây.

#### Các bậc dịch vụ của Azure Container Registry

Azure Container Registry có sẵn ở nhiều bậc dịch vụ. Các bậc này cung cấp giá cả có thể dự đoán và một số tùy chọn để phù hợp với dung lượng và các mẫu sử dụng của sổ đăng ký Docker riêng tư của bạn trong Azure.

| Bậc     | Mô tả                                                                                                                                                                                                                                                                                                                                                                                  |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cơ bản    | Một điểm khởi đầu được tối ưu hóa về chi phí cho các nhà phát triển đang tìm hiểu về Azure Container Registry. Các sổ đăng ký cơ bản có cùng khả năng lập trình như Standard và Premium (chẳng hạn như tích hợp xác thực Microsoft Entra, xóa hình ảnh và webhook). Tuy nhiên, dung lượng lưu trữ và thông lượng hình ảnh đi kèm phù hợp nhất cho các kịch bản sử dụng thấp hơn.                                 |
| Tiêu chuẩn | Các sổ đăng ký tiêu chuẩn cung cấp các khả năng tương tự như Cơ bản, với dung lượng lưu trữ và thông lượng hình ảnh đi kèm tăng lên. Các sổ đăng ký tiêu chuẩn sẽ đáp ứng nhu cầu của hầu hết các kịch bản sản xuất.                                                                                                                                                                                                   |
| Cao cấp  | Các sổ đăng ký cao cấp cung cấp dung lượng lưu trữ đi kèm và các hoạt động đồng thời cao nhất, cho phép các kịch bản khối lượng lớn. Ngoài thông lượng hình ảnh cao hơn, Premium còn bổ sung các tính năng như: sao chép địa lý để quản lý một sổ đăng ký duy nhất trên nhiều khu vực, tin cậy nội dung để ký thẻ hình ảnh và liên kết riêng với các điểm cuối riêng tư để hạn chế quyền truy cập vào sổ đăng ký. |

#### Các hình ảnh và tạo phẩm được hỗ trợ

Khi các hình ảnh được nhóm trong một kho lưu trữ, mỗi hình ảnh là một ảnh chụp nhanh chỉ đọc của một container tương thích với Docker. Các sổ đăng ký container Azure có thể bao gồm cả hình ảnh Windows và Linux. Ngoài các hình ảnh container Docker, Azure Container Registry còn lưu trữ các định dạng nội dung liên quan như [biểu đồ Helm](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-helm-repos) và các hình ảnh được xây dựng theo [Đặc tả định dạng hình ảnh của Sáng kiến Container Mở (OCI)](https://github.com/opencontainers/image-spec/blob/master/spec.md).

#### Xây dựng hình ảnh tự động

Sử dụng [Azure Container Registry Tasks](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-overview) (ACR Tasks) để hợp lý hóa việc xây dựng, kiểm tra, đẩy và triển khai các hình ảnh trong Azure. Định cấu hình các tác vụ xây dựng để tự động hóa quy trình vá hệ điều hành và framework container của bạn, và tự động xây dựng các hình ảnh khi nhóm của bạn commit mã vào kiểm soát nguồn.

### Khám phá các khả năng lưu trữ

Tất cả các bậc Azure Container Registry đều được hưởng lợi từ các tính năng lưu trữ Azure nâng cao như mã hóa khi nghỉ để bảo mật dữ liệu hình ảnh và sao chép địa lý để bảo vệ dữ liệu hình ảnh.

- **Mã hóa khi nghỉ:** Tất cả các hình ảnh container và các tạo phẩm khác trong sổ đăng ký của bạn đều được mã hóa khi nghỉ. Azure tự động mã hóa một hình ảnh trước khi lưu trữ nó, và giải mã nó ngay lập tức khi bạn hoặc các ứng dụng và dịch vụ của bạn kéo hình ảnh. Tùy chọn áp dụng một lớp mã hóa bổ sung với một khóa do khách hàng quản lý.
- **Lưu trữ theo khu vực:** Azure Container Registry lưu trữ dữ liệu trong khu vực nơi sổ đăng ký được tạo, để giúp khách hàng đáp ứng các yêu cầu về nơi cư trú dữ liệu và tuân thủ. Ở tất cả các khu vực ngoại trừ Brazil South và Southeast Asia, Azure cũng có thể lưu trữ dữ liệu sổ đăng ký ở một khu vực được ghép nối trong cùng một khu vực địa lý. Ở các khu vực Brazil South và Southeast Asia, dữ liệu sổ đăng ký luôn được giới hạn trong khu vực, để đáp ứng các yêu cầu về nơi cư trú dữ liệu cho các khu vực đó.

  Nếu một sự cố khu vực xảy ra, dữ liệu đăng ký có thể không khả dụng và không được tự động khôi phục. Những khách hàng muốn dữ liệu đăng ký của họ được lưu trữ ở nhiều khu vực để có hiệu suất tốt hơn trên các khu vực địa lý khác nhau, hoặc những người muốn có khả năng phục hồi trong một sự kiện mất điện khu vực, nên bật tính năng sao chép địa lý.

- **Sao chép địa lý:** Đối với các kịch bản yêu cầu đảm bảo tính sẵn sàng cao, hãy xem xét sử dụng tính năng sao chép địa lý của các sổ đăng ký Premium. Sao chép địa lý giúp bảo vệ chống lại việc mất quyền truy cập vào sổ đăng ký của bạn trong một sự kiện lỗi khu vực. Sao chép địa lý cũng cung cấp các lợi ích khác, chẳng hạn như lưu trữ hình ảnh gần mạng để đẩy và kéo nhanh hơn trong các kịch bản phát triển hoặc triển khai phân tán.

- **Dự phòng theo vùng**: Một tính năng của bậc dịch vụ Premium, dự phòng theo vùng sử dụng các vùng sẵn sàng của Azure để sao chép sổ đăng ký của bạn đến tối thiểu ba vùng riêng biệt trong mỗi khu vực được bật.

- **Lưu trữ có thể mở rộng**: Azure Container Registry cho phép bạn tạo bao nhiêu kho lưu trữ, hình ảnh, lớp hoặc thẻ tùy thích, cho đến giới hạn [lưu trữ](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-skus#service-tier-features-and-limits) của sổ đăng ký.

  Số lượng lớn kho lưu trữ và thẻ có thể ảnh hưởng đến hiệu suất của sổ đăng ký của bạn. Định kỳ xóa các kho lưu trữ, thẻ và hình ảnh không sử dụng như một phần của quy trình bảo trì sổ đăng ký của bạn. Các tài nguyên đăng ký đã xóa như kho lưu trữ, hình ảnh và thẻ không thể được khôi phục sau khi xóa.

### Xây dựng và quản lý các container với các tác vụ

Các tác vụ Azure Container Registry (ACR) là một bộ tính năng:

- Cung cấp xây dựng hình ảnh container dựa trên đám mây cho các nền tảng như Linux, Windows và Advanced RISC Machines (Arm).
- Mở rộng các phần đầu của chu kỳ phát triển ứng dụng lên đám mây với việc xây dựng hình ảnh container theo yêu cầu.
- Cho phép các bản dựng tự động được kích hoạt bởi các bản cập nhật mã nguồn, các bản cập nhật cho hình ảnh cơ sở của một container, hoặc các bộ định thời.

#### Các kịch bản tác vụ

ACR Tasks hỗ trợ một số kịch bản để xây dựng và duy trì các hình ảnh container và các tạo phẩm khác.

- **Tác vụ nhanh** - Xây dựng và đẩy một hình ảnh container duy nhất đến một sổ đăng ký container theo yêu cầu, trong Azure, mà không cần cài đặt Docker Engine cục bộ. Hãy nghĩ đến `docker build`, `docker push` trên đám mây.

- **Các tác vụ được kích hoạt tự động** - Bật một hoặc nhiều trình kích hoạt để xây dựng một hình ảnh:

  - Kích hoạt khi cập nhật mã nguồn
  - Kích hoạt khi cập nhật hình ảnh cơ sở
  - Kích hoạt theo lịch trình

- **Tác vụ nhiều bước** - Mở rộng khả năng xây dựng và đẩy hình ảnh đơn của ACR Tasks với các quy trình làm việc dựa trên nhiều bước, nhiều container.

Mỗi Tác vụ ACR có một bối cảnh mã nguồn được liên kết - vị trí của một tập hợp các tệp nguồn được sử dụng để xây dựng một hình ảnh container hoặc tạo phẩm khác. Các bối cảnh ví dụ bao gồm một kho Git hoặc một hệ thống tệp cục bộ.

#### Tác vụ nhanh

Chu trình phát triển _vòng lặp bên trong_ là quá trình lặp đi lặp lại của việc viết mã, xây dựng và kiểm tra ứng dụng của bạn trước khi commit vào kiểm soát nguồn. Đó thực sự là sự khởi đầu của việc quản lý vòng đời container.

Trước khi bạn commit dòng mã đầu tiên của mình, tính năng tác vụ nhanh của ACR Tasks có thể cung cấp một trải nghiệm phát triển tích hợp bằng cách chuyển việc xây dựng hình ảnh container của bạn sang Azure. Với các tác vụ nhanh, bạn có thể xác minh các định nghĩa xây dựng tự động của mình và phát hiện các vấn đề tiềm ẩn trước khi commit mã của bạn.

Sử dụng định dạng `docker build` quen thuộc, lệnh [az acr build](https://learn.microsoft.com/en-us/cli/azure/acr#az-acr-build) trong Azure CLI nhận một ngữ cảnh (tập hợp các tệp để xây dựng), gửi nó đến ACR Tasks và, theo mặc định, đẩy hình ảnh đã xây dựng đến sổ đăng ký của nó sau khi hoàn thành.

#### Kích hoạt tác vụ khi cập nhật mã nguồn

Kích hoạt một bản dựng hình ảnh container hoặc một tác vụ nhiều bước khi mã được commit, hoặc một yêu cầu kéo được thực hiện hoặc cập nhật, vào một kho Git trong GitHub hoặc Azure DevOps Services. Ví dụ, định cấu hình một tác vụ xây dựng với lệnh Azure CLI `az acr task create` bằng cách chỉ định một kho Git và tùy chọn một nhánh và Dockerfile. Khi nhóm của bạn cập nhật mã trong kho, một webhook do ACR Tasks tạo sẽ kích hoạt một bản dựng của hình ảnh container được định nghĩa trong repo.

#### Kích hoạt khi cập nhật hình ảnh cơ sở

Bạn có thể thiết lập một tác vụ ACR để theo dõi một sự phụ thuộc vào một hình ảnh cơ sở khi nó xây dựng một hình ảnh ứng dụng. Khi hình ảnh cơ sở được cập nhật được đẩy đến sổ đăng ký của bạn, hoặc một hình ảnh cơ sở được cập nhật trong một repo công cộng như trong Docker Hub, ACR Tasks có thể tự động xây dựng bất kỳ hình ảnh ứng dụng nào dựa trên nó.

#### Lên lịch cho một tác vụ

Tùy chọn lên lịch cho một tác vụ bằng cách thiết lập một hoặc nhiều trình kích hoạt hẹn giờ khi bạn tạo hoặc cập nhật tác vụ. Lên lịch cho một tác vụ rất hữu ích để chạy các khối lượng công việc container theo một lịch trình xác định, hoặc chạy các hoạt động bảo trì hoặc kiểm tra trên các hình ảnh được đẩy thường xuyên đến sổ đăng ký của bạn.

#### Các tác vụ nhiều bước

Các tác vụ nhiều bước, được định nghĩa trong một tệp [YAML](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-tasks-reference-yaml) chỉ định các hoạt động xây dựng và đẩy riêng lẻ cho các hình ảnh container hoặc các tạo phẩm khác. Chúng cũng có thể định nghĩa việc thực thi một hoặc nhiều container, với mỗi bước sử dụng container làm môi trường thực thi của nó. Ví dụ, bạn có thể tạo một tác vụ nhiều bước tự động hóa những điều sau đây:

- Xây dựng một hình ảnh ứng dụng web
- Chạy container ứng dụng web
- Xây dựng một hình ảnh kiểm tra ứng dụng web
- Chạy container kiểm tra ứng dụng web, thực hiện các bài kiểm tra đối với container ứng dụng đang chạy
- Nếu các bài kiểm tra vượt qua, hãy xây dựng một gói lưu trữ biểu đồ Helm
- Thực hiện một `helm upgrade` bằng cách sử dụng gói lưu trữ biểu đồ Helm mới

#### Nền tảng hình ảnh

Theo mặc định, ACR Tasks xây dựng các hình ảnh cho HĐH Linux và kiến trúc amd64. Chỉ định thẻ `--platform` để xây dựng các hình ảnh Windows hoặc các hình ảnh Linux cho các kiến trúc khác. Chỉ định HĐH và tùy chọn một kiến trúc được hỗ trợ ở định dạng HĐH/kiến trúc (ví dụ, `--platform Linux/arm`). Đối với các kiến trúc ARM, tùy chọn chỉ định một biến thể ở định dạng HĐH/kiến trúc/biến thể (ví dụ, `--platform Linux/arm64/v8`):

| HĐH      | Kiến trúc |
| ------- | ------------ |
| Linux   | AMD64        |
|         | Arm          |
|         | Arm64        |
|         | 386          |
| Windows | AMD64        |

### Khám phá các thành phần của một Dockerfile

Một Dockerfile là một tập lệnh chứa một chuỗi các hướng dẫn được sử dụng để xây dựng một hình ảnh Docker. Dockerfiles thường bao gồm các thông tin sau:

- Hình ảnh cơ sở hoặc cha mà chúng tôi sử dụng để tạo hình ảnh mới
- Các lệnh để cập nhật HĐH cơ sở và cài đặt phần mềm khác
- Các tạo phẩm xây dựng để bao gồm, chẳng hạn như một ứng dụng đã phát triển
- Các dịch vụ để phơi bày, chẳng hạn như cấu hình lưu trữ và mạng
- Lệnh để chạy khi container được khởi chạy

#### Tạo một Dockerfile

Bước đầu tiên trong việc tạo một Dockerfile là chọn một hình ảnh cơ sở đóng vai trò là nền tảng cho ứng dụng của bạn. Ví dụ, nếu bạn đang xây dựng một ứng dụng .NET, bạn có thể chọn một hình ảnh Microsoft .NET làm cơ sở của mình.

```Dockerfile
# Use the .NET 6 runtime as a base image
FROM mcr.microsoft.com/dotnet/runtime:6.0

# Set the working directory to /app
WORKDIR /app

# Copy the contents of the published app to the container's /app directory
COPY bin/Release/net6.0/publish/ .

# Expose port 80 to the outside world
EXPOSE 80

# Set the command to run when the container starts
CMD ["dotnet", "MyApp.dll"]
```

Hãy cùng xem qua từng dòng để xem nó làm gì:

- **`FROM mcr.microsoft.com/dotnet/runtime:6.0`**: Lệnh này đặt hình ảnh cơ sở thành thời gian chạy .NET 6, cần thiết để chạy các ứng dụng .NET 6.
- **`WORKDIR /app`**: Đặt thư mục làm việc thành `/app`, là nơi các tệp ứng dụng được sao chép.
- **`COPY bin/Release/net6.0/publish/ .`**: Sao chép nội dung của ứng dụng đã xuất bản vào thư mục `/app` của container. Chúng tôi giả định rằng ứng dụng .NET 6 được xây dựng và xuất bản vào thư mục `bin/Release/net6.0/publish`.
- **`EXPOSE 80`**: Phơi bày cổng 80, là cổng HTTP mặc định, ra thế giới bên ngoài. Thay đổi dòng này cho phù hợp nếu ứng dụng của bạn lắng nghe trên một cổng khác.
- **`CMD ["dotnet", "MyApp.dll"]`**: Lệnh để chạy khi container khởi động. Trong trường hợp này, chúng ta đang chạy lệnh dotnet với tên của tệp DLL của ứng dụng của chúng ta (`MyApp.dll`). Thay đổi dòng này để khớp với tên và điểm vào của ứng dụng của bạn.

Chúng tôi sẽ không đề cập đến đặc tả tệp Dockerfile. Truy cập [tham chiếu Dockerfile](https://docs.docker.com/engine/reference/builder/) để biết thêm thông tin. Mỗi bước này tạo ra một hình ảnh container được lưu vào bộ nhớ đệm khi chúng tôi xây dựng hình ảnh container cuối cùng. Các hình ảnh tạm thời này được xếp lớp lên trên hình ảnh trước đó và được trình bày dưới dạng một hình ảnh duy nhất sau khi tất cả các bước hoàn tất.

#### Tài nguyên

- [Tham chiếu chạy Docker (CLI)](https://docs.docker.com/engine/reference/run/)
- [Tham chiếu xây dựng Docker](https://docs.docker.com/engine/reference/commandline/build/)

### Khám phá Azure Container Instances

Azure Container Instances (ACI) là một giải pháp tuyệt vời cho bất kỳ kịch bản nào có thể hoạt động trong các container bị cô lập, bao gồm các ứng dụng đơn giản, tự động hóa tác vụ và các công việc xây dựng. Dưới đây là một số lợi ích:

- **Khởi động nhanh**: ACI có thể khởi động các container trong Azure trong vài giây, mà không cần tạo và quản lý một máy ảo (VM)
- **Truy cập container**: ACI cho phép phơi bày các nhóm container của bạn trực tiếp ra internet với một địa chỉ IP và một tên miền đủ điều kiện (FQDN)
- **Bảo mật cấp hypervisor**: Cô lập ứng dụng của bạn hoàn toàn như thể nó ở trong một máy ảo
- **Dữ liệu khách hàng**: Dịch vụ ACI lưu trữ dữ liệu khách hàng tối thiểu cần thiết để đảm bảo các nhóm container của bạn đang chạy như mong đợi
- **Kích thước tùy chỉnh**: ACI cung cấp việc sử dụng tối ưu bằng cách cho phép các thông số kỹ thuật chính xác của các lõi CPU và bộ nhớ
- **Lưu trữ liên tục**: Gắn kết các chia sẻ Azure Files trực tiếp vào một container để truy xuất và duy trì trạng thái
- **Linux và Windows**: Lên lịch cho cả container Windows và Linux bằng cùng một API.

Đối với các kịch bản mà bạn cần điều phối container đầy đủ, bao gồm khám phá dịch vụ trên nhiều container, tự động thay đổi quy mô và nâng cấp ứng dụng được phối hợp, chúng tôi khuyên dùng [Azure Kubernetes Service (AKS)](https://learn.microsoft.com/en-us/azure/aks/).

#### Nhóm container

Tài nguyên cấp cao nhất trong Azure Container Instances là _nhóm container_. Một nhóm container là một tập hợp các container được lên lịch trên cùng một máy chủ. Các container trong một nhóm container chia sẻ vòng đời, tài nguyên, mạng cục bộ và khối lượng lưu trữ. Nó tương tự về khái niệm với một _pod_ trong Kubernetes.

Sơ đồ sau đây cho thấy một ví dụ về một nhóm container bao gồm nhiều container:

![Example container group with two containers, one listening on port 80 and the other listening on port 5000.](https://learn.microsoft.com/en-us/training/wwl-azure/create-run-container-images-azure-container-instances/media/container-groups-example.png)

Nhóm container ví dụ này:

- Được lên lịch trên một máy chủ duy nhất.
- Được gán một nhãn tên DNS.
- Phơi bày một địa chỉ IP công cộng duy nhất, với một cổng được phơi bày.
- Bao gồm hai container. Một container lắng nghe trên cổng 80, trong khi container kia lắng nghe trên cổng 5000.
- Bao gồm hai chia sẻ tệp Azure làm các điểm gắn kết khối lượng, và mỗi container gắn kết một trong các chia sẻ cục bộ.

:information_source: Các nhóm đa container hiện chỉ hỗ trợ các container Linux. Đối với các container Windows, Azure Container Instances chỉ hỗ trợ triển khai một phiên bản duy nhất.

#### Triển khai

Có hai cách phổ biến để triển khai một nhóm đa container: sử dụng một mẫu Resource Manager hoặc một tệp YAML. Một mẫu Resource Manager được khuyến nghị khi bạn cần triển khai thêm các tài nguyên dịch vụ Azure khi bạn triển khai các phiên bản container. Do tính chất súc tích hơn của định dạng YAML, một tệp YAML được khuyến nghị khi việc triển khai của bạn chỉ bao gồm các phiên bản container.

#### Phân bổ tài nguyên

Azure Container Instances phân bổ các tài nguyên như CPU, bộ nhớ và tùy chọn GPU (xem trước) cho một nhóm container bằng cách cộng các yêu cầu tài nguyên của các phiên bản trong nhóm. Lấy tài nguyên CPU làm ví dụ, nếu bạn tạo một nhóm container với hai phiên bản, mỗi phiên bản yêu cầu một CPU, thì nhóm container được phân bổ hai CPU.

#### Mạng

Các nhóm container chia sẻ một địa chỉ IP và một không gian tên cổng trên địa chỉ IP đó. Để cho phép các máy khách bên ngoài tiếp cận một container trong nhóm, bạn phải phơi bày cổng trên địa chỉ IP và từ container. Bởi vì các container trong nhóm chia sẻ một không gian tên cổng, việc ánh xạ cổng không được hỗ trợ. Các container trong một nhóm có thể tiếp cận nhau thông qua localhost trên các cổng mà chúng đã phơi bày, ngay cả khi các cổng đó không được phơi bày ra bên ngoài trên địa chỉ IP của nhóm.

#### Lưu trữ

Bạn có thể chỉ định các ổ đĩa ngoài để gắn kết trong một nhóm container. Bạn có thể ánh xạ các ổ đĩa đó vào các đường dẫn cụ thể trong các container riêng lẻ trong một nhóm. Các ổ đĩa được hỗ trợ bao gồm:

- Chia sẻ tệp Azure
- Bí mật
- Thư mục trống
- Kho git được nhân bản

#### Các kịch bản phổ biến

Các nhóm đa container hữu ích trong các trường hợp bạn muốn chia một tác vụ chức năng duy nhất thành một vài hình ảnh container. Các hình ảnh này sau đó có thể được phân phối bởi các nhóm khác nhau và có các yêu cầu tài nguyên riêng biệt.

Ví dụ sử dụng có thể bao gồm:

- Một container phục vụ một ứng dụng web và một container kéo nội dung mới nhất từ kiểm soát nguồn.
- Một container ứng dụng và một container ghi nhật ký. Container ghi nhật ký thu thập các nhật ký và số liệu do ứng dụng chính xuất ra và ghi chúng vào bộ nhớ dài hạn.
- Một container ứng dụng và một container giám sát. Container giám sát định kỳ thực hiện một yêu cầu đến ứng dụng để đảm bảo rằng nó đang chạy và phản hồi chính xác, và đưa ra một cảnh báo nếu không.
- Một container front-end và một container back-end. Front-end có thể phục vụ một ứng dụng web, với back-end chạy một dịch vụ để truy xuất dữ liệu.

### Chạy các tác vụ được đóng gói với các chính sách khởi động lại

Sự dễ dàng và tốc độ triển khai các container trong Azure Container Instances cung cấp một nền tảng hấp dẫn để thực thi các tác vụ chạy một lần như xây dựng, kiểm tra và kết xuất hình ảnh trong một phiên bản container.

Với một chính sách khởi động lại có thể định cấu hình, bạn có thể chỉ định rằng các container của bạn sẽ bị dừng khi các quy trình của chúng đã hoàn thành. Bởi vì các phiên bản container được tính phí theo giây, bạn chỉ bị tính phí cho các tài nguyên tính toán được sử dụng trong khi container thực thi tác vụ của bạn đang chạy.

#### Chính sách khởi động lại container

Khi bạn tạo một nhóm container trong Azure Container Instances, bạn có thể chỉ định một trong ba cài đặt chính sách khởi động lại.

| Chính sách khởi động lại | Mô tả                                                                                                                                                                                |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Luôn luôn         | Các container trong nhóm container luôn được khởi động lại. Đây là cài đặt mặc định được áp dụng khi không có chính sách khởi động lại nào được chỉ định tại thời điểm tạo container.                                     |
| Không bao giờ          | Các container trong nhóm container không bao giờ được khởi động lại. Các container chạy nhiều nhất một lần.                                                                                                    |
| Khi thất bại      | Các container trong nhóm container chỉ được khởi động lại khi quy trình được thực thi trong container không thành công (khi nó kết thúc với một mã thoát khác không). Các container được chạy ít nhất một lần. |

#### Chỉ định một chính sách khởi động lại

Chỉ định tham số `--restart-policy` khi bạn gọi `az container create`.

```sh
az container create \
    --resource-group myResourceGroup \
    --name mycontainer \
    --image mycontainerimage \
    --restart-policy OnFailure
```

#### Chạy đến khi hoàn thành

Azure Container Instances khởi động container, và sau đó dừng nó khi ứng dụng, hoặc tập lệnh của nó, thoát ra. Khi Azure Container Instances dừng một container có chính sách khởi động lại là `Never` hoặc `OnFailure`, trạng thái của container được đặt thành **Đã kết thúc**.

### Đặt các biến môi trường trong các phiên bản container

Việc đặt các biến môi trường trong các phiên bản container của bạn cho phép bạn cung cấp cấu hình động của ứng dụng hoặc tập lệnh do container chạy. Các biến môi trường này tương tự như đối số dòng lệnh `--env` của `docker run`.

Nếu bạn cần chuyển các bí mật dưới dạng các biến môi trường, Azure Container Instances hỗ trợ các giá trị an toàn cho cả container Windows và Linux.

Trong ví dụ sau, hai biến được chuyển đến container khi nó được tạo. Ví dụ giả định bạn đang chạy CLI trong một Bash shell hoặc Cloud Shell, nếu bạn sử dụng Dấu nhắc lệnh Windows, hãy chỉ định các biến bằng dấu ngoặc kép, chẳng hạn như `--environment-variables "NumWords"="5" "MinLength"="8"`.

```sh
az container create \
    --resource-group myResourceGroup \
    --name mycontainer2 \
    --image mcr.microsoft.com/azuredocs/aci-wordcount:latest
    --restart-policy OnFailure \
    --environment-variables 'NumWords'='5' 'MinLength'='8'\
```

#### Các giá trị an toàn

Các đối tượng có các giá trị an toàn được dùng để giữ thông tin nhạy cảm như mật khẩu hoặc các khóa cho ứng dụng của bạn. Việc sử dụng các giá trị an toàn cho các biến môi trường vừa an toàn hơn vừa linh hoạt hơn so với việc bao gồm nó trong hình ảnh của container của bạn.

Các biến môi trường có các giá trị an toàn không hiển thị trong các thuộc tính của container của bạn. Các giá trị của chúng chỉ có thể được truy cập từ bên trong container. Ví dụ, các thuộc tính của container được xem trong cổng thông tin Azure hoặc Azure CLI chỉ hiển thị tên của một biến an toàn, chứ không phải giá trị của nó.

Đặt một biến môi trường an toàn bằng cách chỉ định thuộc tính secureValue thay vì `value` thông thường cho loại của biến. Hai biến được định nghĩa trong YAML sau đây minh họa hai loại biến.

```yaml
apiVersion: 2018-10-01
location: eastus
name: securetest
properties:
  containers:
    - name: mycontainer
      properties:
        environmentVariables:
          - name: "NOTSECRET"
            value: "my-exposed-value"
          - name: "SECRET"
            secureValue: "my-secret-value"
        image: nginx
        ports: []
        resources:
          requests:
            cpu: 1.0
            memoryInGB: 1.5
  osType: Linux
  restartPolicy: Always
tags: null
type: Microsoft.ContainerInstance/containerGroups
```

Bạn sẽ chạy lệnh sau để triển khai nhóm container với YAML:

```sh
az container create --resource-group myResourceGroup \
    --file secure-env.yaml \
```

### Gắn một chia sẻ tệp Azure trong Azure Container Instances

Theo mặc định, Azure Container Instances là không trạng thái. Nếu container bị lỗi hoặc dừng, tất cả trạng thái của nó sẽ bị mất. Để duy trì trạng thái vượt quá vòng đời của container, bạn phải gắn một ổ đĩa từ một kho lưu trữ bên ngoài. Như được hiển thị trong đơn vị này, Azure Container Instances có thể gắn một chia sẻ tệp Azure được tạo bằng Azure Files. Azure Files cung cấp các chia sẻ tệp được quản lý hoàn toàn trên đám mây có thể truy cập được thông qua giao thức Server Message Block (SMB) tiêu chuẩn ngành. Việc sử dụng một chia sẻ tệp Azure với Azure Container Instances cung cấp các tính năng chia sẻ tệp tương tự như việc sử dụng một chia sẻ tệp Azure với các máy ảo Azure.

#### Hạn chế

- Bạn chỉ có thể gắn các chia sẻ Azure Files vào các container Linux.
- Việc gắn ổ đĩa chia sẻ tệp Azure yêu cầu container Linux chạy với quyền root.
- Việc gắn ổ đĩa chia sẻ tệp Azure bị giới hạn ở hỗ trợ CIFS.

#### Triển khai container và gắn kết ổ đĩa

Để gắn một chia sẻ tệp Azure làm một ổ đĩa trong một container bằng cách sử dụng Azure CLI, hãy chỉ định điểm chia sẻ và điểm gắn kết ổ đĩa khi bạn tạo container bằng `az container create`. Sau đây là một ví dụ về lệnh:

```sh
az container create \
    --resource-group $ACI_PERS_RESOURCE_GROUP \
    --name hellofiles \
    --image mcr.microsoft.com/azuredocs/aci-hellofiles \
    --dns-name-label aci-demo \
    --ports 80 \
    --azure-file-volume-account-name $ACI_PERS_STORAGE_ACCOUNT_NAME \
    --azure-file-volume-account-key $STORAGE_KEY \
    --azure-file-volume-share-name $ACI_PERS_SHARE_NAME \
    --azure-file-volume-mount-path /aci/logs/ 
```

Giá trị `--dns-name-label` phải là duy nhất trong khu vực Azure nơi bạn tạo phiên bản container. Cập nhật giá trị trong lệnh trên nếu bạn nhận được một thông báo lỗi **DNS name label** khi bạn thực thi lệnh.

#### Triển khai container và gắn kết ổ đĩa - YAML

Bạn cũng có thể triển khai một nhóm container và gắn một ổ đĩa trong một container với Azure CLI và một mẫu YAML. Triển khai bằng mẫu YAML là phương pháp được ưu tiên khi triển khai các nhóm container bao gồm nhiều container.

Mẫu YAML sau đây định nghĩa một nhóm container với một container được tạo bằng hình ảnh `aci-hellofiles`. Container gắn kết chia sẻ tệp Azure acishare được tạo trước đó làm một ổ đĩa. Sau đây là một tệp YAML ví dụ.

```yaml
apiVersion: "2019-12-01"
location: eastus
name: file-share-demo
properties:
  containers:
    - name: hellofiles
      properties:
        environmentVariables: []
        image: mcr.microsoft.com/azuredocs/aci-hellofiles
        ports:
          - port: 80
        resources:
          requests:
            cpu: 1.0
            memoryInGB: 1.5
        volumeMounts:
          - mountPath: /aci/logs/
            name: filesharevolume
  osType: Linux
  restartPolicy: Always
  ipAddress:
    type: Public
    ports:
      - port: 80
    dnsNameLabel: aci-demo
  volumes:
    - name: filesharevolume
      azureFile:
        sharename: acishare
        storageAccountName: <Storage account name>
        storageAccountKey: <Storage account key>
tags: {}
type: Microsoft.ContainerInstance/containerGroups
```

#### Gắn nhiều ổ đĩa

Để gắn nhiều ổ đĩa trong một phiên bản container, bạn phải triển khai bằng cách sử dụng một mẫu Azure Resource Manager hoặc một tệp YAML. Để sử dụng một mẫu hoặc tệp YAML, hãy cung cấp chi tiết về chia sẻ và định nghĩa các ổ đĩa bằng cách điền vào mảng `volumes` trong phần `properties` của mẫu.

Ví dụ, nếu bạn đã tạo hai chia sẻ Azure Files có tên là _share1_ và _share2_ trong tài khoản lưu trữ _myStorageAccount_, mảng `volumes` trong một mẫu Resource Manager sẽ xuất hiện tương tự như sau:

```json
"volumes": [{
  "name": "myvolume1",
  "azureFile": {
    "shareName": "share1",
    "storageAccountName": "myStorageAccount",
    "storageAccountKey": "<storage-account-key>"
  }
},
{
  "name": "myvolume2",
  "azureFile": {
    "shareName": "share2",
    "storageAccountName": "myStorageAccount",
    "storageAccountKey": "<storage-account-key>"
  }
}]
```

Tiếp theo, đối với mỗi container trong nhóm container mà bạn muốn gắn các ổ đĩa, hãy điền vào mảng `volumeMounts` trong phần `properties` của định nghĩa container. Ví dụ, điều này gắn hai ổ đĩa, _myvolume1_ và _myvolume2_, đã được định nghĩa trước đó:

```json
"volumeMounts": [{
  "name": "myvolume1",
  "mountPath": "/mnt/share1/"
},
{
  "name": "myvolume2",
  "mountPath": "/mnt/share2/"
}]
```

## Triển khai Azure Container Apps

Azure Container Apps cung cấp sự linh hoạt bạn cần với một dịch vụ container không máy chủ được xây dựng cho các ứng dụng vi dịch vụ và các khả năng tự động thay đổi quy mô mạnh mẽ mà không có gánh nặng quản lý cơ sở hạ tầng phức tạp.

### Khám phá Azure Container Apps

Azure Container Apps cho phép bạn chạy các vi dịch vụ và các ứng dụng được đóng gói trên một nền tảng không máy chủ chạy trên Azure Kubernetes Service. Các ứng dụng phổ biến của Azure Container Apps bao gồm:

- Triển khai các điểm cuối API
- Lưu trữ các ứng dụng xử lý nền
- Xử lý xử lý theo sự kiện
- Chạy các vi dịch vụ

Các ứng dụng được xây dựng trên Azure Container Apps có thể tự động thay đổi quy mô dựa trên: lưu lượng truy cập HTTP, xử lý theo sự kiện, tải CPU hoặc bộ nhớ và bất kỳ [bộ chia tỷ lệ được KEDA hỗ trợ](https://keda.sh/docs/scalers/).

Với Azure Container Apps, bạn có thể:

- Chạy nhiều phiên bản sửa đổi của container và quản lý vòng đời ứng dụng của container.
- Tự động thay đổi quy mô ứng dụng của bạn dựa trên bất kỳ trình kích hoạt thay đổi quy mô nào được KEDA hỗ trợ. Hầu hết các ứng dụng có thể thay đổi quy mô về không. (Các ứng dụng thay đổi quy mô dựa trên tải CPU hoặc bộ nhớ không thể thay đổi quy mô về không.)
- Bật HTTPS ingress mà không cần phải quản lý cơ sở hạ tầng Azure khác.
- Phân chia lưu lượng truy cập trên nhiều phiên bản của một ứng dụng cho các kịch bản triển khai Blue/Green và thử nghiệm A/B.
- Sử dụng ingress nội bộ và khám phá dịch vụ cho các điểm cuối chỉ nội bộ an toàn với khám phá dịch vụ dựa trên DNS tích hợp sẵn.
- Xây dựng các vi dịch vụ với [Dapr](https://docs.dapr.io/concepts/overview/) và truy cập vào bộ API phong phú của nó.
- Chạy các container từ bất kỳ sổ đăng ký nào, công cộng hoặc riêng tư, bao gồm Docker Hub và Azure Container Registry (ACR).
- Sử dụng tiện ích mở rộng Azure CLI, cổng thông tin Azure hoặc các mẫu ARM để quản lý các ứng dụng của bạn.
- Cung cấp một mạng ảo hiện có khi tạo một môi trường cho các ứng dụng container của bạn.
- Quản lý bí mật một cách an toàn trực tiếp trong ứng dụng của bạn.
- Giám sát nhật ký bằng Azure Log Analytics.

#### Môi trường Azure Container Apps

Các ứng dụng container riêng lẻ được triển khai đến một môi trường Container Apps duy nhất, hoạt động như một ranh giới an toàn xung quanh các nhóm ứng dụng container. Các ứng dụng container trong cùng một môi trường được triển khai trong cùng một mạng ảo và ghi nhật ký vào cùng một không gian làm việc Log Analytics. Bạn có thể cung cấp một mạng ảo hiện có khi bạn tạo một môi trường.

Các lý do để triển khai các ứng dụng container vào cùng một môi trường bao gồm các tình huống khi bạn cần:

- Quản lý các dịch vụ liên quan
- Triển khai các ứng dụng khác nhau vào cùng một mạng ảo
- Đo lường các ứng dụng [Dapr](https://docs.dapr.io/concepts/overview/) giao tiếp thông qua API gọi dịch vụ Dapr
- Có các ứng dụng chia sẻ cùng một cấu hình Dapr
- Có các ứng dụng chia sẻ cùng một không gian làm việc phân tích nhật ký

Các lý do để triển khai các ứng dụng container vào các môi trường khác nhau bao gồm các tình huống khi bạn muốn đảm bảo:

- Hai ứng dụng không bao giờ chia sẻ cùng một tài nguyên tính toán
- Hai ứng dụng Dapr không thể giao tiếp thông qua API gọi dịch vụ Dapr

#### Các vi dịch vụ với Azure Container Apps

Kiến trúc vi dịch vụ cho phép bạn phát triển, nâng cấp, phiên bản và mở rộng quy mô các lĩnh vực chức năng cốt lõi một cách độc lập trong một hệ thống tổng thể. Azure Container Apps cung cấp nền tảng để triển khai các vi dịch vụ có tính năng:

- Thay đổi quy mô, phiên bản và nâng cấp độc lập
- Khám phá dịch vụ
- Tích hợp [Dapr](https://docs.dapr.io/concepts/overview/) gốc

#### Tích hợp Dapr

Khi bạn triển khai một hệ thống bao gồm các vi dịch vụ, các lệnh gọi hàm được phân tán trên mạng. Để hỗ trợ bản chất phân tán của các vi dịch vụ, bạn cần tính đến các lỗi, thử lại và hết thời gian chờ. Mặc dù Container Apps có các khối xây dựng để chạy các vi dịch vụ, việc sử dụng Dapr cung cấp một mô hình lập trình vi dịch vụ thậm chí còn phong phú hơn. Dapr bao gồm các tính năng như khả năng quan sát, pub/sub, và gọi dịch vụ-đến-dịch vụ với TLS tương hỗ, thử lại, và nhiều hơn nữa.

### Khám phá các container trong Azure Container Apps

Azure Container Apps quản lý các chi tiết của Kubernetes và điều phối container cho bạn. Các container trong Azure Container Apps có thể sử dụng bất kỳ thời gian chạy, ngôn ngữ lập trình hoặc ngăn xếp phát triển nào bạn chọn.

![Diagram showing how containers for an Azure Container App are grouped together in pods inside revision snapshots.](https://learn.microsoft.com/en-us/training/wwl-azure/implement-azure-container-apps/media/azure-container-apps-containers.png)

Azure Container Apps hỗ trợ bất kỳ hình ảnh container dựa trên Linux x86-64 (`linux/amd64`) nào. Không có hình ảnh container cơ sở bắt buộc, và nếu một container bị lỗi, nó sẽ tự động khởi động lại.

#### Cấu hình

Đoạn mã sau đây là một ví dụ về mảng `containers` trong phần `properties.template` của một mẫu tài nguyên ứng dụng container. Đoạn trích cho thấy một số tùy chọn cấu hình có sẵn khi thiết lập một container khi sử dụng các mẫu Azure Resource Manager (ARM). Các thay đổi đối với phần cấu hình ARM của mẫu sẽ kích hoạt một bản sửa đổi ứng dụng container mới.

```jsonc
"containers": [
  {
       "name": "main",
       "image": "[parameters('container_image')]",
    "env": [
      {
        "name": "HTTP_PORT",
        "value": "80"
      },
      {
        "name": "SECRET_VAL",
        "secretRef": "mysecret"
      }
    ],
    "resources": {
      "cpu": 0.5,
      "memory": "1Gi"
    },
    "volumeMounts": [
      {
        "mountPath": "/myfiles",
        "volumeName": "azure-files-volume"
      }
    ]
    "probes":[
        {
            "type":"liveness",
            "httpGet":{
            "path":"/health",
            "port":8080,
            "httpHeaders":[
                {
                    "name":"Custom-Header",
                    "value":"liveness probe"
                }]
            },
            "initialDelaySeconds":7,
            "periodSeconds":3
// file is truncated for brevity
```

#### Nhiều container

Bạn có thể định nghĩa nhiều container trong một ứng dụng container duy nhất để triển khai [mẫu sidecar](https://learn.microsoft.com/en-us/azure/architecture/patterns/sidecar). Các container trong một ứng dụng container chia sẻ tài nguyên đĩa cứng và mạng và trải qua cùng một vòng đời ứng dụng.

Các ví dụ về các container sidecar bao gồm:

- Một tác nhân đọc nhật ký từ container ứng dụng chính trên một ổ đĩa được chia sẻ và chuyển tiếp chúng đến một dịch vụ ghi nhật ký.
- Một quy trình nền làm mới một bộ đệm được sử dụng bởi container ứng dụng chính trong một ổ đĩa được chia sẻ.

:information_source: Việc chạy nhiều container trong một ứng dụng container duy nhất là một trường hợp sử dụng nâng cao. Trong hầu hết các tình huống bạn muốn chạy nhiều container, chẳng hạn như khi triển khai một kiến trúc vi dịch vụ, hãy triển khai mỗi dịch vụ như một ứng dụng container riêng biệt.

Để chạy nhiều container trong một ứng dụng container, hãy thêm nhiều hơn một container vào mảng containers của mẫu ứng dụng container.

#### Sổ đăng ký container

Bạn có thể triển khai các hình ảnh được lưu trữ trên các sổ đăng ký riêng tư bằng cách cung cấp thông tin xác thực trong cấu hình Container Apps.

Để sử dụng một sổ đăng ký container, bạn định nghĩa các trường bắt buộc trong mảng registries trong phần properties.configuration của mẫu tài nguyên ứng dụng container. Trường passwordSecretRef xác định tên của bí mật trong tên mảng secrets nơi bạn đã định nghĩa mật khẩu.

```jsonc
{
  // ...
  "registries": [
    {
      "server": "docker.io",
      "username": "my-registry-user-name",
      "passwordSecretRef": "my-password-secret-name"
    }
  ]
}
```

Với thông tin đăng ký được thêm vào, thông tin xác thực đã lưu có thể được sử dụng để kéo một hình ảnh container từ sổ đăng ký riêng tư khi ứng dụng của bạn được triển khai.

#### Hạn chế

Azure Container Apps có các hạn chế sau:

- Các container đặc quyền: Azure Container Apps không thể chạy các container đặc quyền. Nếu chương trình của bạn cố gắng chạy một quy trình yêu cầu quyền truy cập root, ứng dụng bên trong container sẽ gặp lỗi thời gian chạy.
- Hệ điều hành: Yêu cầu các hình ảnh container dựa trên Linux (`linux/amd64`).

### Triển khai xác thực và ủy quyền trong Azure Container Apps

Azure Container Apps cung cấp các tính năng xác thực và ủy quyền tích hợp sẵn để bảo mật ứng dụng container có thể truy cập từ bên ngoài của bạn với mã tối thiểu hoặc không cần mã. Tính năng xác thực tích hợp sẵn cho Container Apps có thể giúp bạn tiết kiệm thời gian và công sức bằng cách cung cấp xác thực sẵn dùng với các nhà cung cấp danh tính liên kết, cho phép bạn tập trung vào phần còn lại của ứng dụng của mình.

- Azure Container Apps cung cấp quyền truy cập vào các nhà cung cấp xác thực tích hợp sẵn khác nhau.
- Các tính năng xác thực tích hợp sẵn không yêu cầu bất kỳ ngôn ngữ, SDK, chuyên môn bảo mật cụ thể nào, hoặc thậm chí bất kỳ mã nào bạn phải viết.

Tính năng này chỉ nên được sử dụng với HTTPS. Đảm bảo `allowInsecure` bị tắt trên cấu hình ingress của ứng dụng container của bạn. Bạn có thể định cấu hình ứng dụng container của mình để xác thực có hoặc không có hạn chế quyền truy cập vào nội dung trang web và API của bạn.

- Để hạn chế quyền truy cập ứng dụng chỉ cho những người dùng đã được xác thực, hãy đặt cài đặt Hạn chế quyền truy cập của nó thành **Yêu cầu xác thực**.
- Để xác thực nhưng không hạn chế quyền truy cập, hãy đặt cài đặt Hạn chế quyền truy cập của nó thành **Cho phép truy cập không được xác thực**.

#### Nhà cung cấp danh tính

Container Apps sử dụng danh tính liên kết, trong đó một nhà cung cấp danh tính bên thứ ba quản lý danh tính người dùng và luồng xác thực cho bạn. Các nhà cung cấp danh tính sau đây có sẵn theo mặc định:

| Nhà cung cấp                    | Điểm cuối đăng nhập              | Hướng dẫn cách thực hiện                                                                                                             |
| --------------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Microsoft Identity Platform | `/.auth/login/aad`            | [Microsoft Identity Platform](https://learn.microsoft.com/en-us/azure/container-apps/authentication-azure-active-directory) |
| Facebook                    | `/.auth/login/facebook`       | [Facebook](https://learn.microsoft.com/en-us/azure/container-apps/authentication-facebook)                                  |
| GitHub                      | `/.auth/login/github`         | [GitHub](https://learn.microsoft.com/en-us/azure/container-apps/authentication-github)                                      |
| Google                      | `/.auth/login/google`         | [Google](https://learn.microsoft.com/en-us/azure/container-apps/authentication-google)                                      |
| X                           | `/.auth/login/twitter`        | [X](https://learn.microsoft.com/en-us/azure/container-apps/authentication-twitter)                                          |
| Bất kỳ nhà cung cấp OpenID Connect nào | `/.auth/login/<providerName>` | [OpenID Connect](https://learn.microsoft.com/en-us/azure/container-apps/authentication-openid)                              |

Khi bạn sử dụng một trong các nhà cung cấp này, điểm cuối đăng nhập có sẵn để xác thực người dùng và xác thực mã thông báo xác thực từ nhà cung cấp. Bạn có thể cung cấp cho người dùng của mình bất kỳ số lượng tùy chọn nhà cung cấp nào trong số này.

#### Kiến trúc tính năng

Thành phần phần mềm trung gian xác thực và ủy quyền là một tính năng của nền tảng chạy dưới dạng một container sidecar trên mỗi bản sao trong ứng dụng của bạn. Khi được bật, mọi yêu cầu HTTP đến sẽ đi qua lớp bảo mật trước khi được ứng dụng của bạn xử lý.

![Diagram showing requests being intercepted by a sidecar container interacting with identity providers before allowing traffic to the app container.](https://learn.microsoft.com/en-us/training/wwl-azure/implement-azure-container-apps/media/container-apps-authorization-architecture.png)

Phần mềm trung gian nền tảng xử lý một số việc cho ứng dụng của bạn:

- Xác thực người dùng và máy khách với các nhà cung cấp danh tính được chỉ định
- Quản lý phiên đã xác thực
- Chèn thông tin nhận dạng vào các tiêu đề yêu cầu HTTP

Mô-đun xác thực và ủy quyền chạy trong một container riêng biệt, bị cô lập khỏi mã ứng dụng của bạn. Vì container bảo mật không chạy trong tiến trình, nên không thể tích hợp trực tiếp với các framework ngôn ngữ cụ thể. Tuy nhiên, thông tin liên quan mà ứng dụng của bạn cần được cung cấp trong các tiêu đề yêu cầu.

#### Luồng xác thực

Luồng xác thực giống nhau cho tất cả các nhà cung cấp, nhưng khác nhau tùy thuộc vào việc bạn muốn đăng nhập bằng SDK của nhà cung cấp hay không:

- **Không có SDK của nhà cung cấp** (luồng do máy chủ chỉ đạo hoặc luồng máy chủ): Ứng dụng ủy quyền đăng nhập liên kết cho Container Apps. Việc ủy quyền thường là trường hợp với các ứng dụng trình duyệt, trình bày trang đăng nhập của nhà cung cấp cho người dùng.

- **Với SDK của nhà cung cấp** (luồng do máy khách chỉ đạo hoặc luồng máy khách): Ứng dụng đăng nhập người dùng vào nhà cung cấp theo cách thủ công và sau đó gửi mã thông báo xác thực đến Container Apps để xác thực. Cách tiếp cận này là điển hình cho các ứng dụng không có trình duyệt không trình bày trang đăng nhập của nhà cung cấp cho người dùng. Một ví dụ là một ứng dụng di động gốc đăng nhập người dùng bằng SDK của nhà cung cấp.

### Quản lý các bản sửa đổi và bí mật trong Azure Container Apps

Azure Container Apps triển khai việc phiên bản ứng dụng container bằng cách tạo các bản sửa đổi. Một bản sửa đổi là một ảnh chụp nhanh bất biến của một phiên bản ứng dụng container. Bạn có thể sử dụng các bản sửa đổi để phát hành một phiên bản mới của ứng dụng của mình, hoặc nhanh chóng hoàn nguyên về một phiên bản cũ hơn của ứng dụng. Các bản sửa đổi mới được tạo khi bạn cập nhật ứng dụng của mình với [các thay đổi phạm vi bản sửa đổi](https://learn.microsoft.com/en-us/azure/container-apps/revisions#revision-scope-changes). Bạn cũng có thể cập nhật ứng dụng container của mình dựa trên một bản sửa đổi cụ thể.

Bạn có thể kiểm soát các bản sửa đổi nào đang hoạt động và lưu lượng truy cập bên ngoài được định tuyến đến mỗi bản sửa đổi đang hoạt động. Tên bản sửa đổi được sử dụng để xác định một bản sửa đổi, và trong URL của bản sửa đổi. Bạn có thể tùy chỉnh tên bản sửa đổi bằng cách đặt hậu tố bản sửa đổi.

Theo mặc định, Container Apps tạo một tên bản sửa đổi duy nhất với một hậu tố bao gồm một chuỗi ký tự chữ và số bán ngẫu nhiên. Ví dụ, đối với một ứng dụng container có tên _album-api_, việc đặt tên hậu tố bản sửa đổi thành _1st-revision_ sẽ tạo ra một bản sửa đổi có tên _album-api--1st-revision_. Bạn có thể đặt hậu tố bản sửa đổi trong mẫu ARM, thông qua các lệnh Azure CLI `az containerapp create` và `az containerapp update`, hoặc khi tạo một bản sửa đổi thông qua cổng thông tin Azure.

#### Cập nhật ứng dụng container của bạn

Với lệnh `az containerapp update`, bạn có thể sửa đổi các biến môi trường, tài nguyên tính toán, các tham số tỷ lệ, và triển khai một hình ảnh khác. Nếu bản cập nhật ứng dụng container của bạn bao gồm [các thay đổi phạm vi bản sửa đổi](https://learn.microsoft.com/en-us/azure/container-apps/revisions#revision-scope-changes), một bản sửa đổi mới sẽ được tạo.

```sh
az containerapp update \
  --name <APPLICATION_NAME> \
  --resource-group <RESOURCE_GROUP_NAME> \
  --image <IMAGE_NAME>
```

Bạn có thể liệt kê tất cả các bản sửa đổi được liên kết với ứng dụng container của mình bằng lệnh `az containerapp revision list`.

```sh
az containerapp revision list \
  --name <APPLICATION_NAME> \
  --resource-group <RESOURCE_GROUP_NAME> \
  -o table
```

Để biết thêm thông tin về các lệnh Container Apps, hãy truy cập tham chiếu [`az containerapp`](https://learn.microsoft.com/en-us/cli/azure/containerapp).

#### Quản lý bí mật trong Azure Container Apps

Azure Container Apps cho phép ứng dụng của bạn lưu trữ các giá trị cấu hình nhạy cảm một cách an toàn. Khi các bí mật được định nghĩa ở cấp độ ứng dụng, các giá trị được bảo mật sẽ có sẵn cho các ứng dụng container. Cụ thể, bạn có thể tham chiếu các giá trị được bảo mật bên trong các quy tắc tỷ lệ.

- Các bí mật được giới hạn trong một ứng dụng, bên ngoài bất kỳ bản sửa đổi cụ thể nào của một ứng dụng.
- Việc thêm, xóa hoặc thay đổi các bí mật không tạo ra các bản sửa đổi mới.
- Mỗi bản sửa đổi ứng dụng có thể tham chiếu một hoặc nhiều bí mật.
- Nhiều bản sửa đổi có thể tham chiếu cùng một bí mật.

Một bí mật được cập nhật hoặc bị xóa không tự động ảnh hưởng đến các bản sửa đổi hiện có trong ứng dụng của bạn. Khi một bí mật được cập nhật hoặc bị xóa, bạn có thể phản ứng với các thay đổi theo một trong hai cách:

1. Triển khai một bản sửa đổi mới.
1. Khởi động lại một bản sửa đổi hiện có.

Trước khi bạn xóa một bí mật, hãy triển khai một bản sửa đổi mới không còn tham chiếu đến bí mật cũ. Sau đó, hủy kích hoạt tất cả các bản sửa đổi tham chiếu đến bí mật.

:information_source: Container Apps không hỗ trợ tích hợp Azure Key Vault. Thay vào đó, hãy bật danh tính được quản lý trong ứng dụng container và sử dụng SDK Key Vault trong ứng dụng của bạn để truy cập các bí mật.

#### Định nghĩa bí mật

Khi bạn tạo một ứng dụng container, các bí mật được định nghĩa bằng cách sử dụng tham số `--secrets`.

- Tham số chấp nhận một tập hợp các cặp tên/giá trị được phân tách bằng dấu cách.
- Mỗi cặp được phân tách bằng một dấu bằng (`=`).

Trong ví dụ dưới đây, một chuỗi kết nối đến một tài khoản lưu trữ hàng đợi được khai báo trong tham số `--secrets`. Giá trị cho queue-connection-string đến từ một biến môi trường có tên là `$CONNECTION_STRING`.

```sh
az containerapp create \
  --resource-group "my-resource-group" \
  --name queuereader \
  --environment "my-environment-name" \
  --image demos/queuereader:v1 \
  --secrets "queue-connection-string=$CONNECTION_STRING"
```

Sau khi khai báo các bí mật ở cấp độ ứng dụng, bạn có thể tham chiếu chúng trong các biến môi trường khi bạn tạo một bản sửa đổi mới trong ứng dụng container của mình. Khi một biến môi trường tham chiếu đến một bí mật, giá trị của nó được điền bằng giá trị được định nghĩa trong bí mật. Để tham chiếu đến một bí mật trong một biến môi trường trong Azure CLI, hãy đặt giá trị của nó thành `secretref:`, theo sau là tên của bí mật.

Ví dụ sau đây cho thấy một ứng dụng khai báo một chuỗi kết nối ở cấp độ ứng dụng. Kết nối này được tham chiếu trong một biến môi trường của container.

```sh
az containerapp create \
  --resource-group "my-resource-group" \
  --name myQueueApp \
  --environment "my-environment-name" \
  --image demos/myQueueApp:v1 \
  --secrets "queue-connection-string=$CONNECTIONSTRING" \
  --env-vars "QueueName=myqueue" "ConnectionString=secretref:queue-connection-string"
```

### Khám phá sự tích hợp của Dapr với Azure Container Apps

Distributed Application Runtime (Dapr) là một tập hợp các tính năng có thể áp dụng dần dần giúp đơn giản hóa việc tạo các ứng dụng phân tán, dựa trên vi dịch vụ. Dapr cung cấp các khả năng cho phép giao tiếp giữa các ứng dụng thông qua nhắn tin qua pub/sub hoặc các cuộc gọi dịch vụ-đến-dịch vụ đáng tin cậy và an toàn.

Dapr là một dự án mã nguồn mở, [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io/projects/dapr/). CNCF là một phần của Linux Foundation và cung cấp hỗ trợ, giám sát và định hướng cho các dự án gốc đám mây đang phát triển nhanh chóng. Là một giải pháp thay thế cho việc tự triển khai và quản lý dự án Dapr OSS, nền tảng Container Apps:

- Cung cấp một tích hợp Dapr được quản lý và hỗ trợ
- Xử lý các bản nâng cấp phiên bản Dapr một cách liền mạch
- Phơi bày một mô hình tương tác Dapr đơn giản hóa để tăng năng suất của nhà phát triển

#### Các API Dapr

![Screenshot of Decorative.](https://learn.microsoft.com/en-us/training/wwl-azure/implement-azure-container-apps/media/azure-container-apps-dapr-building-blocks.png)

| Dapr API                                                                                                                                      | Mô tả                                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| [Gọi dịch vụ-đến-dịch vụ](https://docs.dapr.io/developing-applications/building-blocks/service-invocation/service-invocation-overview/) | Khám phá các dịch vụ và thực hiện các cuộc gọi dịch vụ-đến-dịch vụ trực tiếp, đáng tin cậy với xác thực và mã hóa mTLS tự động.                 |
| [Quản lý trạng thái](https://docs.dapr.io/developing-applications/building-blocks/state-management/state-management-overview/)                  | Cung cấp các khả năng quản lý trạng thái cho các giao dịch và các hoạt động CRUD.                                                               |
| [Pub/sub](https://docs.dapr.io/developing-applications/building-blocks/pubsub/pubsub-overview)                                                | Cho phép các ứng dụng container của nhà xuất bản và người đăng ký giao tiếp với nhau thông qua một nhà môi giới tin nhắn trung gian.                                     |
| [Ràng buộc](https://docs.dapr.io/developing-applications/building-blocks/bindings/bindings-overview/)                                          | Kích hoạt các ứng dụng của bạn dựa trên các sự kiện.                                                                                                 |
| [Các tác nhân](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/)                                                | Các tác nhân Dapr là các đơn vị công việc được điều khiển bằng tin nhắn, đơn luồng, được thiết kế để mở rộng quy mô nhanh chóng. Ví dụ, trong các tình huống khối lượng công việc nặng. |
| [Khả năng quan sát](https://learn.microsoft.com/en-us/azure/container-apps/observability)                                                         | Gửi thông tin theo dõi đến một backend của Application Insights.                                                                               |
| [Bí mật](https://docs.dapr.io/developing-applications/building-blocks/secrets/secrets-overview/)                                             | Truy cập các bí mật từ mã ứng dụng của bạn hoặc tham chiếu các giá trị an toàn trong các thành phần Dapr của bạn.                                              |
| [Cấu hình](https://docs.dapr.io/developing-applications/building-blocks/configuration/)                                                  | Truy xuất và đăng ký các mục cấu hình ứng dụng cho các kho cấu hình được hỗ trợ.                                              |

:information_source: Bảng này bao gồm các API Dapr ổn định. Để tìm hiểu thêm về việc sử dụng các API và tính năng alpha, [truy cập các giới hạn](https://learn.microsoft.com/en-us/azure/container-apps/dapr-overview?tabs=bicep1%2Cyaml#unsupported-dapr-capabilities).

#### Các khái niệm cốt lõi của Dapr

Ví dụ sau đây dựa trên API Pub/sub được sử dụng để minh họa các khái niệm cốt lõi liên quan đến Dapr trong Azure Container Apps.

![Diagram that shows the Dapr pub/sub A P I and how it works in Container Apps.](https://learn.microsoft.com/en-us/training/wwl-azure/implement-azure-container-apps/media/distributed-application-runtime-container-apps.png)

| Nhãn | Cài đặt Dapr                    | Mô tả                                                                                                                                                                                                                                                                  |
| ----- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Container Apps với Dapr được bật | Dapr được bật ở cấp độ ứng dụng container bằng cách định cấu hình một tập hợp các đối số Dapr. Các giá trị này áp dụng cho tất cả các bản sửa đổi của một ứng dụng container nhất định khi chạy ở chế độ nhiều bản sửa đổi.                                                                                     |
| 2     | Dapr                             | Các API Dapr được quản lý hoàn toàn được phơi bày cho mỗi ứng dụng container thông qua một sidecar Dapr. Các API Dapr có thể được gọi từ ứng dụng container của bạn thông qua HTTP hoặc gRPC. Sidecar Dapr chạy trên cổng HTTP 3500 và cổng gRPC 50001.                                                    |
| 3     | Cấu hình thành phần Dapr     | Dapr sử dụng một thiết kế mô-đun trong đó chức năng được cung cấp dưới dạng một thành phần. Các thành phần Dapr có thể được chia sẻ trên nhiều ứng dụng container. Các định danh ứng dụng Dapr được cung cấp trong mảng phạm vi quyết định các ứng dụng container hỗ trợ dapr nào tải một thành phần nhất định tại thời gian chạy. |

#### Bật Dapr

Bạn có thể định cấu hình Dapr bằng cách sử dụng các [đối số và chú thích](https://docs.dapr.io/reference/arguments-annotations-overview/) khác nhau dựa trên ngữ cảnh thời gian chạy. Azure Container Apps cung cấp ba kênh mà qua đó bạn có thể định cấu hình Dapr:

- Container Apps CLI
- Các mẫu Cơ sở hạ tầng dưới dạng Mã (IaC), như trong các mẫu Bicep hoặc Azure Resource Manager (ARM)
- Cổng thông tin Azure

#### Các thành phần và phạm vi của Dapr

Dapr sử dụng một thiết kế mô-đun trong đó chức năng được cung cấp dưới dạng một thành phần. Việc sử dụng các thành phần Dapr là tùy chọn và được quyết định hoàn toàn bởi nhu cầu của ứng dụng của bạn.

Các thành phần Dapr trong các ứng dụng container là các tài nguyên cấp môi trường:

- Có thể cung cấp một mô hình trừu tượng có thể cắm để kết nối với các dịch vụ bên ngoài hỗ trợ.
- Có thể được chia sẻ trên các ứng dụng container hoặc được giới hạn trong các ứng dụng container cụ thể.
- Có thể sử dụng các bí mật Dapr để truy xuất siêu dữ liệu cấu hình một cách an toàn.

Theo mặc định, tất cả các ứng dụng container hỗ trợ Dapr trong cùng một môi trường đều tải toàn bộ tập hợp các thành phần đã triển khai. Để đảm bảo các thành phần được tải tại thời gian chạy bởi chỉ các ứng dụng container thích hợp, nên sử dụng các phạm vi ứng dụng.

```