### EBS - Elastic Block Store là một ổ đĩa ảo, được tạo ra và attach cho mỗi EC2 Instances. Ổ đĩa này có thể sử dụng để chứa những file hệ thống, lưu trữ database hay sử dụng cho những công việc khác tương tự như một ổ đĩa thông thường. EBS Volume sẽ được khởi tạo ở một Availability Zone cố định, sau đó sẽ tự động nhân bản để đảm bảo dữ liệu được an toàn nếu có sự cố xảy ra

### EBS Volume Types

1. General Purpose SSD
    > Đây là loại EBS cơ bản, cân bằng giữa chi phí và hiệu năng. Đại diện cho loại EBS này là GP2 - default EBS volume cho EC2. GP2 sử dụng ổ solid-state drives (SSD) mang lại tốc độ truy cập cao, phù hợp cho đại đa số nhu cầu phổ thông

2. Provisioned IOPS SSD
    > Đại diện cho loại EBS này là IO1. Tương tự như GP2, IO1 là loại EBS - SSD-based volumes, cho tốc độ truy cập cao. Tuy nhiên, IO1 phục vụ cho công việc yêu cầu có mức IOPS cao, thông lượng cao như I/O intensive database, application workloads và throughput-intensive database

3. Throughput Optimized HHD
    > đây là loại EBS tối ưu cho ứng dụng yêu cầu về throughput như: Log processing, Data warehouse, MapReduce, Big data

    > loại EBS này KHÔNG THỂ sử dụng làm Boot Volume

4. Cold HDD
    > là loại HDD thông dụng, phù hợp dùng cho mục đích lưu trữ dữ liệu. Đây là loại EBS có chi phí thấp nhất hiện tại

    > loại EBS này KHÔNG THỂ sử dụng làm Boot Volume