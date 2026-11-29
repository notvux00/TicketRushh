# Kịch bản thuyết trình TicketRush

Kịch bản đi theo [bộ 25 slide bảo vệ](ticketrush-bao-ve-aws.html). Thời lượng tập thử là **14 phút**. Slide 25 dùng khi hội đồng hỏi về đề cương hoặc cần xem minh chứng.

| Người trình bày | Slide | Thời lượng | Phần phụ trách |
| --- | --- | ---: | --- |
| **Nguyễn Anh Tuấn** | 1–11 | 4 phút 45 giây | Giới thiệu, bài toán, kiến trúc tổng thể, mạng và đường truy cập |
| **Nguyễn Xuân Thành** | 12–16 | 3 phút 45 giây | Hạ tầng backend, Terraform, IAM, quy trình phát hành và Auto Scaling |
| **Lê Duy Vũ** | 17–24 | 5 phút 30 giây | Dữ liệu đặt vé, bảo trì, giám sát, kiểm thử API, chi phí và kết luận |

## Nguyễn Anh Tuấn · Slide 1–11

### Slide 01 — TicketRush

*15 giây.*

> Em chào thầy cô. Nhóm em xin trình bày TicketRush, hệ thống đặt vé sự kiện triển khai trên AWS. Nhóm chọn tình huống mở bán vé để giải thích cách hạ tầng đám mây xử lý tải tăng và bảo vệ dữ liệu đặt chỗ.

### Slide 02 — Thành viên nhóm

*15 giây.*

> Nhóm em có ba thành viên là Nguyễn Anh Tuấn, Nguyễn Xuân Thành và Lê Duy Vũ. Em là Tuấn và sẽ trình bày phần mạng, Thành trình bày triển khai backend, còn Vũ trình bày dữ liệu, vận hành và kết quả.

### Slide 03 — Mục lục

*15 giây.*

> Nhóm em bắt đầu từ bài toán và kiến trúc tổng thể. Sau đó, tụi em sẽ đi theo đường của một yêu cầu đặt vé, từ lúc khách mở trang web, qua backend, tới lúc ghi dữ liệu. Cuối cùng là kết quả kiểm thử và chi phí.

### Slide 04 — Bài toán và yêu cầu

*30 giây.*

> Khi một sự kiện vừa mở bán, nhiều người có thể vào cùng lúc và chọn đúng một ghế. Backend cần mở rộng để nhận thêm yêu cầu, đồng thời hệ thống cần giữ ghế cho một khách trong lúc thanh toán. Nếu khách bỏ dở đơn, ghế phải được giải phóng để người khác có thể mua. Đây là ba tình huống nhóm dùng để thiết kế hạ tầng.

### Slide 05 — Phạm vi chức năng và yêu cầu

*30 giây.*

> Khách có thể xem sự kiện, vào hàng đợi khi đông người, chọn ghế theo thời gian thực, áp voucher và nhận vé QR sau bước thanh toán mô phỏng. Ban tổ chức có thể tạo sự kiện, dựng sơ đồ ghế và soát vé. Về cloud, nhóm đặt yêu cầu triển khai qua hai vùng sẵn sàng, tách backend và dữ liệu vào mạng riêng, rồi cấp quyền bằng IAM role.

### Slide 06 — Kiến trúc AWS tổng thể

*35 giây. Chỉ lần lượt vào nhánh giao diện và nhánh API.*

> Cả giao diện và API dùng chung một tên miền. Trình duyệt đến CloudFront trước. Với giao diện, CloudFront đọc tệp từ S3. Với yêu cầu API, CloudFront chuyển tiếp sang bộ cân bằng tải ALB, rồi ALB đưa yêu cầu xuống EC2 trong subnet ứng dụng. Backend truy cập PostgreSQL và Redis qua đường nội bộ khi cần kiểm tra ghế, giữ chỗ hoặc lưu đơn.

### Slide 07 — Sơ đồ kiến trúc đầy đủ

*20 giây. Bấm vào ảnh nếu cần phóng to. Chỉ khung VPC màu tím, hai cột AZ, rồi lần lượt chỉ ba hàng subnet từ trên xuống.*

> Khung tím là VPC, mạng riêng của TicketRush. Trong VPC, nhóm dùng hai AZ tại Singapore. Mỗi AZ có ba subnet. Hàng trên là public, nơi cùng một ALB gắn vào cả hai subnet. Hàng giữa là private app cho EC2 chạy backend. Hàng dưới là private data cho RDS và Redis.

### Slide 08 — Tên miền và hai chặng HTTPS

*25 giây. Chỉ luồng DNS trước, sau đó chỉ hai dòng chứng chỉ.*

> Khi khách gõ tên miền, DNS resolver hỏi Cloudflare, nơi quản lý miền cha. Bản ghi NS chỉ nó sang Route 53 để tìm IP của CloudFront. Có IP rồi, trình duyệt kết nối và kiểm tra chứng chỉ có đúng tên miền. CloudFront cũng kiểm tra chứng chỉ của ALB, nên nhóm dùng hai chứng chỉ ACM cho hai chặng.

### Slide 09 — CloudFront chọn nơi xử lý

*30 giây. Chỉ lần lượt ba dòng trong bảng.*

> Giao diện, ảnh và API dùng chung tên miền. CloudFront nhìn đường dẫn để lấy tệp từ đúng bucket S3 hoặc chuyển API và WebSocket tới ALB. Hai bucket giữ riêng tư. CloudFront dùng OAC để ký yêu cầu đọc. Nhóm bật cache cho tệp tĩnh và tắt cache cho API và WebSocket.

### Slide 10 — Route table và đường qua NAT

*35 giây. Chỉ luồng nội bộ trước, rồi chỉ mũi tên đi qua NAT.*

> Khi EC2 trả kết quả API, đích là IP riêng của ALB trong VPC nên gói tin đi theo route local. Khi EC2 chủ động gọi dịch vụ trên Internet, IP đích ở ngoài VPC nên gói đi theo đường mặc định qua NAT rồi qua Internet Gateway. Demo dùng một NAT chung cho hai subnet app để giảm chi phí. Khi EC2 gọi S3 cùng region, bảng định tuyến chọn Gateway Endpoint.

### Slide 11 — ALB kiểm tra và chọn EC2

*35 giây. Chỉ hai cổng trên luồng, rồi chỉ ảnh Target Group.*

> CloudFront gọi ALB qua HTTPS cổng 443. Security Group giới hạn kết nối ở dải IP CloudFront. ALB kiểm tra thêm header X-Origin-Verify rồi chuyển yêu cầu tới EC2 qua HTTP cổng 8080. ALB gọi readiness mỗi 15 giây để đánh giá máy nào sẵn sàng. Lúc nhóm chụp ảnh này, cả hai target đều healthy.

**Chuyển sang Thành**

> Phần em cung cấp các subnet ứng dụng, Security Group của EC2 và định danh target group. Em mời Thành trình bày cách ASG dùng các đầu ra đó để đặt EC2 vào đúng mạng và đăng ký máy với ALB.

## Nguyễn Xuân Thành · Slide 12–16

### Slide 12 — Amazon EC2 và EBS

*35 giây.*

> Em là Thành. Backend Spring Boot chạy trong container Docker trên EC2 ở private app subnet. Khi nhóm cần thay hay thêm máy, Launch Template cung cấp cùng cấu hình, gồm hệ điều hành, ổ đĩa và script khởi động. Ổ EBS gp3 chứa hệ điều hành và các tệp cục bộ của từng máy. Dữ liệu đơn được lưu ở RDS và ảnh sự kiện ở S3, nên vòng đời của EC2 độc lập với các dữ liệu này.

### Slide 13 — Terraform cho môi trường demo

*45 giây. Chọn hai hàng trong bảng để chỉ.*

> Nhóm dùng Terraform để khai báo hạ tầng một cách nhất quán. Các module trao đổi đầu ra để ghép thành môi trường demo. Ví dụ, module mạng cung cấp ID của private app subnet cho module compute đặt EC2. Module edge cung cấp ARN của Target Group để Auto Scaling Group đăng ký máy với ALB. Module dữ liệu cung cấp endpoint RDS và ARN của secret cho Lambda bảo trì. Terraform lưu state trên S3 và dùng DynamoDB để điều phối khóa khi cập nhật state.

### Slide 14 — AWS IAM

*35 giây.*

> Nhóm tách quyền theo thành phần. EC2 dùng instance profile để kéo image, đọc cấu hình và ghi log theo policy. Lambda có role riêng để đọc secret PostgreSQL và ghi log bảo trì. Khi GitHub Actions triển khai, workflow dùng OIDC để nhận quyền tạm thời từ IAM role. Nhờ đó, quyền triển khai gắn với phiên chạy của workflow và quyền của backend gắn với máy EC2.

### Slide 15 — Phát hành backend qua ECR và SSM

*55 giây. Chỉ lần lượt các bước từ trái sang phải.*

> Khi phát hành, GitHub Actions build Docker image và đẩy lên ECR với một tag. ECR giữ image, còn SSM Parameter Store giữ tag mà môi trường cần chạy. Sau khi cập nhật tag, workflow yêu cầu Auto Scaling Group thực hiện Instance Refresh. Các EC2 mới khởi động theo Launch Template, đọc tag từ SSM rồi kéo đúng image từ ECR. Target Group kiểm tra readiness trước khi đưa máy mới vào luồng nhận yêu cầu. Mục đích của lượt refresh này là thay máy theo đợt để đưa bản phát hành mới vào cụm.

### Slide 16 — Amazon EC2 Auto Scaling

*55 giây. Chỉ ba số liệu trên slide rồi đến lịch sử ASG Activity.*

> Khi lượng yêu cầu tăng, Auto Scaling Group có thể thêm máy để chia tải. Demo chạy trong giới hạn từ hai đến bốn EC2, với Target Tracking dùng CPU mục tiêu 70 phần trăm. Để kiểm thử hạ tầng, nhóm chạy hai tiến trình tạo tải CPU trên mỗi EC2 trong 18 phút. Lịch sử ASG ghi nhận số máy đi từ hai lên ba rồi bốn, đạt mức tối đa sau khoảng sáu phút. Khi đó cả bốn target đều healthy. Sau khi dừng tải, nhóm quan sát số máy giảm dần về hai.

**Chuyển sang Vũ**

> Đến đây là cách backend được triển khai và tăng số máy để nhận thêm yêu cầu. Khi nhiều yêu cầu cùng muốn giữ một ghế, tầng dữ liệu sẽ xử lý thế nào? Em mời Vũ trình bày phần này.

## Lê Duy Vũ · Slide 17–24

### Slide 17 — RDS PostgreSQL và ElastiCache Redis

*55 giây. Dùng ghế A12 làm ví dụ xuyên suốt.*

> Em là Vũ. Khi mở bán đông người, Redis điều tiết hàng đợi ảo trước checkout. Giả sử khách đến lượt và chọn ghế A12. Backend kiểm tra dòng dữ liệu của ghế và tạo đơn PENDING trong PostgreSQL, rồi dùng Redis giữ ghế tối đa 10 phút. Sau khi giữ ghế thành công, backend lưu vé gắn với đơn trong PostgreSQL. Khóa dòng PostgreSQL tồn tại trong lúc giao dịch chạy. Khóa Redis có thời hạn riêng để giữ chỗ khi khách chờ thanh toán. RDS dùng primary và standby ở hai AZ, còn Redis có primary và replica để dự phòng.

### Slide 18 — AWS Secrets Manager

*35 giây.*

> Backend cần mật khẩu PostgreSQL, thông tin xác thực Redis và các khóa ký của ứng dụng. Nhóm lưu các giá trị đó trong Secrets Manager. Khi EC2 khởi động, nó dùng IAM role đã gắn để đọc những secret được cấp quyền. Worker Lambda dùng một role riêng để đọc thông tin kết nối PostgreSQL. Nhờ đó, nhóm có thể quản lý quyền đọc bí mật theo đúng phần việc của từng thành phần.

### Slide 19 — EventBridge và Lambda

*55 giây. Đi theo sơ đồ rồi chỉ vào hai ô xử lý lỗi và kiểm tra kết quả.*

> Nếu khách bỏ dở, khóa Redis sẽ hết hạn theo TTL. Đơn và vé trong PostgreSQL vẫn cần được dọn theo quy tắc nghiệp vụ. EventBridge gọi Lambda mỗi 15 phút. Lambda đọc secret bằng IAM role và kết nối PostgreSQL qua cổng 5432. Worker chuyển đơn PENDING đã hết hạn sang EXPIRED, dọn vé thuộc đơn đó, giải phóng ghế bị khóa quá lâu và tắt voucher hết hạn hoặc hết lượt. Các câu SQL chạy trong một giao dịch, có lỗi thì hoàn tác giao dịch. Khi chạy thành công, log Maintenance completed cho biết số bản ghi đã xử lý.

### Slide 20 — CloudWatch và SNS

*50 giây. Chỉ ảnh lịch sử alarm trước, rồi ảnh email bên cạnh.*

> CloudWatch theo dõi CPU trung bình của cả Auto Scaling Group. Alarm vận hành yêu cầu cả ba kỳ, mỗi kỳ năm phút, đều vượt 70 phần trăm. Trong bài thử, ba giá trị lần lượt là 71,64 phần trăm, 99,99 phần trăm và 99,99 phần trăm. CloudWatch chuyển sang ALARM và gửi thông báo tới SNS. SNS chuyển thông báo qua email cho địa chỉ đã xác nhận. Lịch sử alarm và email là hai minh chứng trên slide. Việc điều chỉnh số lượng EC2 do chính sách Target Tracking của ASG thực hiện.

### Slide 21 — Kiểm thử tải trên /api/status

*35 giây.*

> Ngoài bài stress CPU, nhóm dùng ApacheBench gửi 2.000 yêu cầu tới endpoint /api/status, với độ đồng thời 50. Kết quả là khoảng 597 yêu cầu mỗi giây, p95 đạt 122 mili giây và không có yêu cầu lỗi trong lượt đo. Hiểu đơn giản, khoảng 95 phần trăm yêu cầu đo được có độ trễ tối đa 122 mili giây. Con số này mô tả endpoint kiểm tra trạng thái trong bài thử đó.

### Slide 22 — Dự toán chi phí AWS

*30 giây.*

> Theo AWS Pricing Calculator, môi trường demo dự toán khoảng 212 đô một tháng nếu chạy liên tục 730 giờ tại Singapore, trước VAT. Nhóm cũng lập một kịch bản production tham chiếu, khoảng 2.144 đô một tháng cho giả định 150.000 vé. Chi phí thực tế cần đối chiếu với thời gian chạy, mức sử dụng và hóa đơn của môi trường triển khai.

### Slide 23 — Kết quả triển khai

*30 giây. Chỉ lần lượt ảnh dashboard và ảnh soát vé.*

> Nhóm đã triển khai được luồng chọn ghế, giữ chỗ, thanh toán mô phỏng và nhận vé QR. Hai ảnh trên slide cho thấy dashboard của ban tổ chức và màn hình soát vé. Về hạ tầng, nhóm có minh chứng tăng từ hai lên bốn EC2, kiểm tra target healthy và nhận email khi alarm chuyển trạng thái.

### Slide 24 — Giới hạn và hướng phát triển

*40 giây. Kết thúc phần trình bày chính tại đây.*

> Phiên bản demo dùng thanh toán mô phỏng. Phần soát vé đã kiểm thử logic và API, còn nghiệm thu camera trên thiết bị thật là bước tiếp theo. Về cloud, bài stress CPU và bài đo /api/status cho hai góc nhìn khác nhau. Nhóm sẽ cần đo thêm luồng checkout đồng thời, đánh giá phương án NAT theo từng AZ và thử khôi phục để đo RPO và RTO. Nhóm em xin cảm ơn thầy cô và sẵn sàng trả lời câu hỏi.

## Phụ lục · Mở khi được hỏi

### Slide 25 — Đối chiếu 8 hạng mục đề cương

> Slide này ghép từng yêu cầu của đề cương với phần đã triển khai và vị trí ảnh minh chứng trong báo cáo. Nếu thầy cô hỏi về mạng và máy chủ private, nhóm em mở hình VPC và EC2. Nếu hỏi về dữ liệu, nhóm mở cấu hình RDS và Redis. Với co giãn hoặc cảnh báo, nhóm mở lịch sử ASG, CloudWatch và email SNS.

Tuấn trả lời phần mạng. Thành trả lời phần EC2, IAM, Terraform và co giãn. Vũ trả lời phần dữ liệu, cảnh báo và dự toán.
