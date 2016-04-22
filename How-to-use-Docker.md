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
