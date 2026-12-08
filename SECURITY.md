# Chính sách bảo mật

## Phạm vi sử dụng

Multi-Agent SOAR Wazuh n8n là dự án thực nghiệm phục vụ nghiên cứu và học tập về giám sát, phân tích cảnh báo và ứng phó sự cố an ninh mạng. Hệ thống được thiết kế cho môi trường lab có kiểm soát, chưa được kiểm chứng để triển khai trong môi trường production và không có cam kết thời hạn hỗ trợ bảo mật (SLA).

## Báo cáo lỗ hổng

Nếu phát hiện lỗ hổng, vui lòng báo cáo qua mục [Security](https://github.com/dan2022005/Multi-Agent-SOAR-Wazuh-n8n/security) của repository nếu tính năng báo cáo riêng tư được bật. Nếu không, hãy tạo Issue để đề nghị một kênh trao đổi riêng, không công khai chi tiết khai thác hoặc thông tin nhạy cảm.

Nội dung báo cáo nên bao gồm workflow và phiên bản bị ảnh hưởng, mức độ tác động, các bước tái hiện trong môi trường được phép kiểm thử và đề xuất khắc phục. Cần ẩn thông tin xác thực, dữ liệu cá nhân và nhật ký nhạy cảm; dành thời gian hợp lý để xử lý trước khi công bố.

## Lưu ý khi triển khai

- Quản lý API key, Telegram Bot Token và thông tin xác thực SSH bằng Credentials của n8n; không đưa bí mật hoặc nhật ký nhạy cảm lên GitHub.
- Thay thế địa chỉ IP và định danh mẫu, cấu hình lại Credentials sau khi import workflow. Chỉ kích hoạt workflow sau khi kiểm thử.
- Xác thực Webhook, giới hạn truy cập mạng và xác minh chứng chỉ TLS khi kết nối Wazuh Indexer.
- Coi cảnh báo, kết quả từ công cụ và đầu ra AI là dữ liệu chưa đáng tin cậy. Kiểm tra IP mục tiêu, đối chiếu bằng chứng sự cố và danh sách địa chỉ cần bảo vệ trước khi thực thi Active Response.
- Yêu cầu người có thẩm quyền phê duyệt theo từng sự cố và hành động; giới hạn thời gian phê duyệt và ngăn thực thi lặp lại.
- Áp dụng nguyên tắc đặc quyền tối thiểu cho SSH và sudo, lưu nhật ký xử lý và kiểm thử cơ chế hoàn tác.
- Rà soát các thành phần bên thứ ba và dữ liệu gửi tới dịch vụ AI hoặc Threat Intelligence bên ngoài.

## Hạn chế hiện tại

Các workflow thực nghiệm vẫn cần hoàn thiện cơ chế xác thực Webhook, xác minh TLS, kiểm tra đầu vào Active Response và kiểm soát phê duyệt. Kết quả phân tích của AI có thể không chính xác, kể cả khi đúng cấu trúc JSON. Không kích hoạt phản hồi tự động có đặc quyền trong môi trường production khi chưa triển khai và kiểm thử đầy đủ các biện pháp bảo mật.

## Sử dụng có trách nhiệm

Chỉ triển khai và kiểm thử trên hệ thống thuộc quyền sở hữu hoặc được cấp phép quản trị. Các thành phần bên thứ ba tuân theo giấy phép và chính sách bảo mật tương ứng.
