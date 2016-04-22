# Docker là gì?
- Một công cụ tạo môi trường được "đóng gói" (còn gọi là Container) trên máy tính mà không làm tác động tới môi trường hiện tại của máy, môi trường trong Docker sẽ chạy độc lập.
- Thường được tạo sẵn các môi trường này, và upload lên mạng để có thể lấy về dùng, và mấy cái này gọi là các Images.

# Docker khác máy ảo ra sao?
> ## Máy ảo

![virtualmachine_image](https://4.bp.blogspot.com/-LAeYmjceju4/VnZXDlR9hNI/AAAAAAAAMGk/be31bdghXhM/s1600/what-is-docker-diagram.png)

- Mỗi máy ảo chứa ứng dụng, kèm theo các thư viện và hệ điều hành, mỗi ứng dụng như vậy chiếm hàng chục GBs.

> ## Docker

![docker_image](https://1.bp.blogspot.com/-L1MR5K0rxCA/VnZW_3dldeI/AAAAAAAAMGY/c2mwzOvr0W0/s1600/what-is-vm-diagram.png)

- Với các containers khác. Mỗi kernel được chạy trong các môi trường độc lập với nhau. Docker infrastructure chạy được trên mọi máy tính, đám mây hay nền tảng nào. Vì vậy bạn có thể vận chuyển ứng dụng đến bất cứ đâu và không cần phải quan tâm đến môi trường phát triển, thiếu thư viện, ...

> ## Tóm lại

- Docker rất tốt tại việc xây dựng và chia sẻ Disk Image qua hệ thống Docker Index
- Docker là một phần mềm quản lý cơ sở hạ tầng.
- Docker làm việc tuyệt vời với các công cụ quản lý file config (vd: Chef, Puppet)
- Docker sử dụng btrfs để giảm sát các file hệ thống và có thể được chia sẻ với user khác. (Như cách hoạt động của Git)
- Docker có một bộ kho trung tâm của các Disk Images (có thể được public hoặc private), điều này cho phép bạn dễ dàng chạy trên nhiều hệ điều hành khác nhau (Ubuntu, Centos, Fedora, Gentoo).

# Khi nào sử dụng docker?

- Docker là một công cụ đơn giản, như Git hay Java, mà cho phép bạn kết hợp chặt chẽ tới công việc phát triển hay điều hành hàng ngày của bạn.
- Sử dụng Docker như là một phần mềm quản lý phiên bản (version control system) cho toàn hệ điều hành của bạn.
- Sử dụng Docker khi bạn muốn đóng góp hay hợp tác hệ điều hành của bạn với một nhóm nào đó.
- Sử dụng Docker để chạy những dòng code trên laptop của bạn trong môi trường giống hệt như trên server của bạn.
- Sử dụng Docker khi app của bạn cần trải qua nhiều giai đoạn khác nhau của quá trình phát triển

# Các thành phần chính

- Docker Engine: là thành phần chính của Docker, như một công cụ để đóng gói ứng dụng
- Docker Hub: là dịch vụ cloud để chia sẻ ứng dụng và tự động hóa chuỗi các công việc liên tục, có thể thao tác pull/push với các images

# Một số khái niệm

- Docker images: là một “read-only template”. Chẳng hạn, một image chứa hệ điều hành Ubuntu đã cài đặt sẵn Apache và ứng dụng web
- Docker registries: Là kho chứa images. Người dùng có thể tạo ra các images của mình và tải lên đây hoặc tải về các images được chia sẻ
- Docker container: hoạt động giống như một thư mục (directory), chứa tất cả những thứ cần thiết để một ứng dụng có thể chạy được. Mỗi một docker container được tạo ra từ một docker image. Các thao tác với một container: chạy, bật, dừng, di chuyển, và xóa
- Dockerfile: là một file chứa tập hợp các lệnh để Docker có thể đọc và thực hiện để đóng gói một image theo yêu cầu người dùng
- Orchestration : là các công cụ, dịch vụ dùng để điều phối và quản lý nhiều containers sao cho chúng làm việc hiệu quả nhất

# Các lệnh cơ bản

> Pull một image từ Docker Hub

```ruby
docker pull <image name>
```

> Tạo một container từ image có sẵn

```ruby
docker run -v <thư mục trên máy tính>:<thư mục trong container> -it <image name> /bin/bash
```

Ý nghĩa của câu lệnh trên:
- `docker run`: lệnh tạo một container cho Docker
- Tham số `-v <thư mục trên máy tính>:<thư mục trong container>`: để liên kết thư mục ở máy tính hiện tại, vào thư mục của container.
- Tham số `-it <image name>`: Để chỉ định images cần tạo và tự động chạy
- Lệnh `/bin/bash` sau khi khởi tạo xong, nhờ đó chúng ta sẽ truy cập được vào chế độ dòng lệnh của container và quản lý nó giống như một máy tính thông thường

> Liệt kê các images hiện có

```ruby
docker images
```

Trong kết quả trả về của lệnh này, chúng ta lưu ý các thông số:
- TAG: là tên của image, ví dụ scubism/docker-micro 
- IMAGE ID: là ID của image lưu trong hệ thống, ví dụ 91e54dfb1179

> Liệt kê các container đang chạy

```ruby
docker ps
docker ps -a # liệt kê các container đã tắt
```
> Khởi động và truy cập lại vào một container đã tắt

```ruby
docker start <ID hoặc NAME>
docker exec -it <ID hoặc NAME> /bin/bash 
```

> Xoá một container

```ruby
docker rm <ID hoặc NAME>
```

Nếu container đang chạy, có thể xoá nhưng phải thêm tham số `-f` vào sau rm để force remove:

```ruby
docker rm -f <ID hoặc NAME>
```

> Xoá một image

```ruby
docker rmi <ID hoặc NAME>
# or
docker rmi -f <ID hoặc NAME>
```