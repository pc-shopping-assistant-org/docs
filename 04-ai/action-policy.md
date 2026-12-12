# Context-aware Action Policy

Phạm vi gồm UC-AI-001 đến UC-AI-005. Policy áp dụng cho lượt chat Stateful ReAct của khách hàng đã đăng nhập, với catalog và quyền thực thi do ứng dụng xác nhận.

## Nguyên nhân

- `prepare_agent()` từng cho phép bộ requirements sẵn có kích hoạt optimizer trước quyết định đầu tiên. Requirements sẵn sàng chỉ cho biết optimizer có thể chạy với dữ liệu nào.
- `agent()` giảm danh sách tool sau khi build xong, trong khi `validate()` dùng danh sách nghiệp vụ rộng hơn. Control actions được cấp và chuẩn hóa riêng trong provider.
- `FlexibleRuntime.registered_tasks()` có thể suy ra nghĩa vụ BUILD từ ledger hoặc action. Nghĩa vụ hoàn thành đó xuất hiện sau quyết định và không chứng minh người dùng đã yêu cầu build.

## Đường thực thi

1. Graph xác định phạm vi lượt hiện tại. PC Builder cần yêu cầu build hoặc tiếp tục build đã xác thực và requirements sẵn sàng. Khi thiếu dữ liệu để build, câu hỏi làm rõ được lưu cùng tác vụ để nhận câu trả lời ở lượt sau. Câu hỏi phụ chỉ đọc được kiểm chứng rồi lưu phản hồi cùng pending task.
2. Mỗi lần gọi model lấy các action đủ quyền và điều kiện nghiệp vụ. Soft Routing thu hẹp nếu hành động, đối tượng và ngữ cảnh cung cấp đủ căn cứ. Yêu cầu có nhiều mục đích giữ hợp các nhóm cần thiết. Các câu còn mơ hồ giữ danh sách rộng.
3. Native provider cấp schema từ cùng danh sách được ghi trong checkpoint của bước. Graph kiểm tra phản hồi theo danh sách đó. Dispatcher và Requirement Admission tiếp tục kiểm tra quyền, trạng thái và đối tượng ở lúc thực thi. Accepted Snapshot chỉ nhận kết quả qua publication đã kiểm chứng.
4. Routing Recovery mở lại tối đa một tool đọc bị lọc trong một run khi có bằng chứng độc lập cho thấy còn cần kết quả của tool đó. Semantic Repair xử lý các lời gọi đủ schema và nằm trong offer nhưng mâu thuẫn với yêu cầu rõ ràng hoặc đối tượng đã chọn. Ví dụ, một nghiên cứu driver không trả lời được câu hỏi tương thích vật lý giữa CPU và mainboard khi không có yêu cầu về phần mềm. Hai cơ chế dùng phản hồi sửa lỗi và ledger hiện có. Kết quả hợp lệ của các lời gọi khác trong batch vẫn được lưu.

Policy version và flags được chốt ở checkpoint bắt đầu run. Offer được ghi theo lần gọi model. Các run cũ thiếu cấu hình policy tiếp tục với tối ưu tắt và dùng vòng kiểm tra hiện hành. Khi thay đổi quy tắc routing làm thay đổi ý nghĩa quyết định, cần giữ cách đọc phiên bản còn có run đang phục hồi.

## Cấu hình

| Biến | Mặc định | Phạm vi |
|---|---|---|
| `AI_ACTION_SOFT_ROUTING` | `false` | Thu hẹp Business Tools và Control Actions trước khi cấp schema |
| `AI_ACTION_ROUTING_RECOVERY` | `false` | Mở lại tool đọc đã bị soft routing loại khi có căn cứ |
| `AI_ACTION_SEMANTIC_REPAIR` | `false` | Từ chối cặp hành động và đối tượng mâu thuẫn với yêu cầu rõ ràng |

Runtime Correctness luôn hoạt động. Observer ghi các event `action_schema`, `action_offer`, `action_rejected`, `routing_recovery` và `semantic_repair`. Token schema là ước tính có nhãn tokenizer. Tổng token thực tế dùng usage từ provider.

## Kiểm chứng

Chạy B với tối ưu tắt, C với soft routing, D với soft routing và hai cơ chế repair. A dùng commit chỉ bổ sung Observer vào runtime gốc. Dùng cùng runner, provider, manifest và fixtures. Xem `benchmark/README.md` của AI Service để tái lập phép đo.
