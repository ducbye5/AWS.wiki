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

### So sánh S3 và EBS
1. S3
- Paradigm: object store
- Performance: Fast
- Redundancy: Across data center
- Security: Public Key/ Private Key
- Access form the net: 0.125$/GB/Month stored
- Typical use case: Only with proper credentials, unless ACLs are world readable
- Read/ Write: đọc ghi ở mức object, mỗi object là một file và mỗi lần đọc ghi thì phải đọc ghi cả một file. Ghi nhiều lần vào một object thì giá cả sẽ tăng. S3 phù hợp với các usecase đọc ghi một lần
- Price: Dựa trên số GB sử dụng
2. EBS
- Paradigm: file system
- Performance: Very Fast
- Redundancy: Within data center
- Security: Visible only to your EC2
- Access form the net: 0.10$/GB/Month allocated
- Typical use case: Accessible form net if mounted to server and set up as FTP,etc
- Read/ Write: EBS volume đơn giản là một ở cứng block level bạn có thể attach vào máy ảo và đọc ghi ở mức block level
- Price: Dựa trên số GB tạo ra

### Snapshots
- Là bản ghi lưu trữ của EBS volume được lưu trên S3. Mục đích của snapshot là tránh mất dữ liệu khi EBS bị xóa do nhầm lẫn, bị tấn công hoặc bị sự cố. Snapshot sẽ chỉ lưu các block có dữ liệu của EBS chứ không lưu các block rỗng nên size của snapshot sẽ có thể bé hơn size của EBS. Khi bạn snapshot EBS lần đầu tiên thì snapshot sẽ lưu trữ toàn bộ dữ liệu của EBS, khi bạn snapshot lần thứ 2 thì nó sẽ chỉ lưu trữ những phần dữ liệu có thay đổi so với lần sbapshot trước. 
- Khi bạn xóa một snapshot thì chỉ có những dữ liệu không được sử dụng trong các snapshot khác mới bị xóa, do đó dù bất cứ snapshot nào bị xóa thì các snapshot còn lại cũng chứa tất cả những dữ liệu bạn cần khi restore. Ngoài ra thời gian để bạn restore bất kì bạn snapshot nào cũng là như nhau, kể cả bản full backup và bản incremental backup
- Khi restore EBS volume thông qua snapshot thì S3 sẽ nạp dữ liệu một cách không đồng bộ, nghĩa là EBS được tạo bạn không cần đợi đến khi toàn bộ dữ liệu được tạo. Khi bạn truy cập vào một dữ liệu chưa dc load về, s3 sẽ download phần dữ liệu đó trước và phần còn lại sau