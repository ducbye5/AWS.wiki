### EC2 là dịch vụ do AWS cung cấp, giúp bạn có thể nhanh chóng triển khai một server mới trên môi trường Cloud, ngoài ra có thể tùy chỉnh cấu hình của server theo như bạn mong muốn. Hệ thống có tính chịu lỗi cao và chi phí cần trả tùy thuộc vào lựa chọn thuê. Có những hình thức chi trả như sau
1. Pricing model
* On demand
    > người dùng chỉ cần trả số tiền cố định theo giờ, giây - dùng bao nhiêu trả bấy nhiêu
* Reserved
    > người dùng sẽ phải cam kết thời gian sử dụng. Có 3 mức Upfront(trả trước) khác nhau với mức ưu đãi giảm dần: All Upfront(trả hết), Partial Upfront(trả một phần, phần còn lại tính theo giờ), No Upfront(như On demand nhưng mức giá hourly sẽ được discount so với On demand)
    > Khi người dùng cần nâng cấp cấu hình thì có 2 lựa chọn sau: Standard(có thể thay đổi size ví dụ từ t2 sang t3 nhưng không thể thay đổi Family), Convertible( sẽ có chi phí cao hơn nhưng có thể linh hoạt chuyển đổi từ size, family, type,...)
* Spot
    > Spot Instances là hình thức tiết kiệm chi phí nhất, đem lại hiệu năng của Server cao nhất so với chi phí bỏ ra. Tuy nhiên, nó cũng có một số giới hạn với người dùng

        * Chi phí có thể thấp hơn 90% so với On demand bởi thực chất Spot Instances chính là những EC2 mà đang không được sử dụng của Amazon
        * Chi phí mỗi giờ sử dụng Spot Instance là Spot Price. Chi phí này sẽ được quy định bởi AWS tùy vào từng region
        * Spot Instance có thể dừng bất kể khi nào AWS có request sử dụng hoặc Spot Price vượt ngưỡng mà người dùng đấu giá. Ví dụ: Người dùng đấu giá 0.5$ per hour. Chừng nào Spot Price ở mức < 0.5$ thì Instance vẫn sẽ được chạy
        * Khi Spot Instance dừng lại, tùy thuộc vào việc dừng lại này là do AWS hay do người dùng chủ động mà việc tính chi phí tiền sẽ khác nhau.
* Dedicated Hosts
    > Dedicated Hosts là option với mức giá cao nhất. AWS sẽ cung cấp cho người dùng một Server Vật Lí thực sự, với khả năng tính toán lớn. Người dùng có thể sử dụng những license sẵn có vể Server như VM, Window Server, Linux Enterprise Server, … Dedicated Hosts được sử dụng trong trường hợp mà ứng dụng không hỗ trợ môi trường máy ảo hoặc yêu cầu có một server vật lí. Ngoài ra người dùng có thể thuê server giống như On-demand Instances. Dedicated Hosts sẽ sẵn có cho những Family instances sau : C5, M5, R5, C5n, R5n, M5n

### Một số loại instance
- Standard instance mã M1: cân đối giữa năng lực tính toán và giá thành thấp
- Standard instance mã M3: năng lực tính toán cao hơn M1, phù hợp ứng dụng yêu cầu nhiều memory và cpu
- High memory instance: cung cấp nhiều memory, phù hợp ứng dngj có throw/push cao như database
- High cpu instance: cung cấp nhiều cpu phù hợp ứng dụng có nhu cầu tính toán cao
- Một số loại instance khác cho lưu trữ, tạo cluster