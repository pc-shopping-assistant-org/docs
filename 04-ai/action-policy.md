# Context-aware Action Policy

Phạm vi gồm UC-AI-001 đến UC-AI-005. Policy áp dụng cho lượt chat Stateful ReAct của khách hàng đã đăng nhập, với catalog và quyền thực thi do ứng dụng xác nhận.

## Điều kiện công bố câu trả lời

Runtime xác định bằng chứng cần có từ câu hỏi và ngữ cảnh đã xác nhận. Quy tắc này chạy cả khi tắt Policy D. Với câu hỏi phụ, hệ thống kiểm tra nội dung lượt mới và giữ tác vụ đang chờ. Khi tiếp tục tác vụ, yêu cầu ban đầu vẫn có hiệu lực.

| Yêu cầu | Bằng chứng cần chọn |
| --- | --- |
| Chào hỏi, giải thích khái niệm | Có thể trả lời trực tiếp |
| Thông số theo hãng | Trích dẫn hoặc dữ kiện đúng model và thuộc tính trên tên miền hãng sau chuyển hướng |
| Driver | Nguồn chính thức đúng thiết bị và hệ điều hành nếu được chỉ định |
| Giá hoặc tồn kho tại shop | Sản phẩm catalog có giá hoặc trạng thái tồn kho tương ứng. `ACTIVE` chỉ cho biết sản phẩm đang được công bố |
| Tương thích | Kết quả kiểm tra đúng linh kiện hoặc nguồn đọc được có thông tin tương thích |

`RESPOND` và `FINAL_ANSWER` dùng chung `require_evidence` khi kiểm tra quyết định và khi công bố. Mỗi yêu cầu trong lượt kết hợp phải có bằng chứng được chọn từ đúng run và revision. Khi thiếu dữ liệu, hệ thống cho phép hỏi rõ hoặc báo chưa xác minh được. Kết quả chưa đủ bằng chứng không hoàn thành tác vụ.

Phạm vi kiểm tra phụ thuộc vào mẫu nhận diện model, thuộc tính và danh sách tên miền hiện có. Phần diễn giải tự do vẫn cần đánh giá chất lượng riêng.

## Nguyên nhân

- `prepare_agent()` từng cho phép bộ requirements sẵn có kích hoạt optimizer trước quyết định đầu tiên. Requirements sẵn sàng chỉ cho biết optimizer có thể chạy với dữ liệu nào.
- `agent()` giảm danh sách tool sau khi build xong, trong khi `validate()` dùng danh sách nghiệp vụ rộng hơn. Control actions được cấp và chuẩn hóa riêng trong provider.
- `FlexibleRuntime.registered_tasks()` có thể suy ra nghĩa vụ BUILD từ ledger hoặc action. Nghĩa vụ hoàn thành đó xuất hiện sau quyết định và không chứng minh người dùng đã yêu cầu build.

## Đường thực thi

1. Graph xác định phạm vi lượt hiện tại. PC Builder cần yêu cầu build hoặc tiếp tục build đã xác thực và requirements sẵn sàng. Khi thiếu dữ liệu để build, câu hỏi làm rõ được lưu cùng tác vụ để nhận câu trả lời ở lượt sau. Câu hỏi phụ chỉ đọc được kiểm chứng rồi lưu phản hồi cùng pending task.
2. Mỗi lần gọi model lấy các action đủ quyền và điều kiện nghiệp vụ. Soft Routing thu hẹp nếu hành động, đối tượng và ngữ cảnh cung cấp đủ căn cứ. Yêu cầu có nhiều mục đích giữ hợp các nhóm cần thiết. Các câu còn mơ hồ giữ danh sách rộng.
3. Native provider cấp schema từ cùng danh sách được ghi trong checkpoint của bước. Graph kiểm tra phản hồi theo danh sách đó. Dispatcher và Requirement Admission tiếp tục kiểm tra quyền, trạng thái và đối tượng ở lúc thực thi. Accepted Snapshot chỉ nhận kết quả qua publication đã kiểm chứng.
4. Routing Recovery mở lại tối đa một tool đọc bị lọc trong một run khi có bằng chứng độc lập cho thấy còn cần kết quả của tool đó. Semantic Repair xử lý các lời gọi đủ schema và nằm trong offer nhưng mâu thuẫn với yêu cầu rõ ràng hoặc đối tượng đã chọn. Ví dụ, một nghiên cứu driver không trả lời được câu hỏi tương thích vật lý giữa CPU và mainboard khi không có yêu cầu về phần mềm. Hai cơ chế dùng phản hồi sửa lỗi và ledger hiện có. Kết quả hợp lệ của các lời gọi khác trong batch vẫn được lưu.

Yêu cầu driver độc lập vẫn được cấp tool khi đi cùng câu hỏi tương thích. Khi tra cứu catalog lặp lại mà ledger không có thêm bằng chứng, agent nhận gợi ý tiếp tục hoặc trả kết quả chưa đủ dữ liệu. Gợi ý vẫn cho phép chạy lại truy vấn. Khi một đối tượng so sánh không tìm thấy, agent có thể nộp lần tra cứu thất bại để trả kết quả chưa hoàn thành.

Với `submit_result`, hệ thống có thể khôi phục refs còn thiếu từ quote khớp với nguồn đọc được và thuộc ledger của lượt hiện tại. Refs do model cung cấp vẫn được kiểm tra như trước. Requirement Admission trả item, quote và toán tử ngân sách được hỗ trợ khi dữ liệu nhập không hợp lệ.

Policy version và flags được chốt ở checkpoint bắt đầu run. Offer được ghi theo lần gọi model. Các run cũ thiếu cấu hình policy tiếp tục với tối ưu tắt và dùng vòng kiểm tra hiện hành. Khi thay đổi quy tắc routing làm thay đổi ý nghĩa quyết định, cần giữ cách đọc phiên bản còn có run đang phục hồi.

## Bằng chứng catalog

Khi tìm sản phẩm, dùng mã sản phẩm hoặc dung lượng làm từ khóa. Đặt loại sản phẩm ở `category`. Tra thông số trong kết quả. Ví dụ, khi hỏi độ ồn của nguồn 750W, tìm `750W` trong `PSU`. Thêm từ khóa về quạt có thể loại mất cả sản phẩm phù hợp.

Ở bước sửa chỉ còn hành động nộp kết quả, chế độ `constrained` có thể cấp danh sách bằng chứng đánh số từ 1 cho một tác vụ tra cứu catalog. Số chỉ có nghĩa trong lần gọi đó. Runtime kiểm tra lại run, tác vụ, revision và danh sách trước khi đổi số thành ID trong Ledger. Grounding và Completion Validation vẫn kiểm tra kết quả.

| Bằng chứng | Kết quả |
| --- | --- |
| Truy vấn đúng đối tượng trả rỗng | `UNRESOLVED / NO_RESULTS` |
| Có sản phẩm nhưng catalog thiếu thông số được hỏi về tốc độ quạt hoặc độ ồn | `UNRESOLVED / PRODUCT_FOUND_BUT_SPEC_MISSING` |
| Truy vấn sai đối tượng | Yêu cầu sửa truy vấn trong ngân sách hiện có |

## Cấu hình

Khi người dùng nhờ tư vấn trọn bộ PC, policy nhận diện cả hành động và đối
tượng của câu. Tư vấn nguồn cho một bộ PC, hỏi về cấu hình đã lưu hoặc chỉ
có sẵn ngân sách không đủ để khởi chạy optimizer.

Với sản phẩm tại shop, policy ưu tiên tìm kiếm và chi tiết catalog. Nếu người
dùng cũng muốn đối chiếu thông số hãng, agent có thể tra thêm nguồn kỹ thuật.
Khi xác nhận kết quả tại shop, graph kiểm tra ref sản phẩm được chọn trong
ledger của lượt hiện tại. Kết quả web riêng lẻ không đủ. Khi không tìm được
sản phẩm, cần nộp mã lần tra cứu catalog để kiểm tra kết quả thiếu dữ liệu.

| Biến | Mặc định | Phạm vi |
|---|---|---|
| `AI_ACTION_ROUTING_MODE` | Chưa đặt | Chọn `off`, `rule_based` hoặc `llm`. Ưu tiên hơn `AI_ACTION_SOFT_ROUTING` |
| `AI_ACTION_SOFT_ROUTING` | `false` | Thu hẹp Business Tools và Control Actions trước khi cấp schema |
| `AI_ACTION_ROUTING_RECOVERY` | `false` | Mở lại tool đọc đã bị soft routing loại khi có căn cứ |
| `AI_ACTION_SEMANTIC_REPAIR` | `false` | Từ chối cặp hành động và đối tượng mâu thuẫn với yêu cầu rõ ràng |

Runtime Correctness luôn hoạt động. Observer ghi các event `action_schema`, `action_offer`, `action_rejected`, `routing_recovery` và `semantic_repair`. Token schema là ước tính có nhãn tokenizer. Tổng token thực tế dùng usage từ provider.

## Khi nào cần gọi Router?

Ở lượt mới, ReAct có thể nhận yêu cầu trực tiếp. Bước đăng ký tác vụ chỉ diễn ra nếu quyết định của agent cần đăng ký hoặc hội thoại có tác vụ chờ xử lý. Bước diễn giải câu trả lời làm rõ chỉ phục vụ yêu cầu đang chờ. Hai bước này không cung cấp sẵn intent trước lần chọn tool đầu tiên.

- `off` giữ tập hành động đủ điều kiện. `rule_based` thu hẹp bằng quy tắc hiện tại.
- `llm` dùng provider của lượt chat để trích xuất đồng thời mục đích, phạm vi nguồn và các cụm từ nguyên văn. Đầu vào gồm câu hỏi, các yêu cầu gần đây, trích dẫn đã chấp nhận, linh kiện đã lưu và câu hỏi đang chờ. Các slot chỉ dùng cho điều hướng và kiểm tra, không được ghi vào yêu cầu mua hàng.
- Graph chỉ đi qua `route_turn` trước lần gọi agent đầu tiên. Nó lưu `turn_route` trước khi agent chạy. Nhiều mục đích dùng hợp các nhóm tool rồi lọc theo quyền hiện tại. Ví dụ, hỏi giá tại shop và tìm driver cần cả nhóm catalog lẫn driver.
- Nếu provider lỗi, trích dẫn sai, kết quả mơ hồ hoặc worker dừng sau khi reserve mà chưa ghi checkpoint, graph giữ tập đủ điều kiện. PostgreSQL chặn reserve Router lần hai trong cùng run. Lỗi mất lease và hết ngân sách vẫn ngăn thực thi.

Router dùng một lượt trong ngân sách model. Recovery dùng cấu hình và kết quả trong checkpoint. Quyền sửa cấu hình, điều kiện chạy optimizer, kiểm tra bằng chứng và công bố vẫn do Runtime quyết định.

## Kiểm chứng

Chạy B với tối ưu tắt, C với soft routing, D với soft routing và hai cơ chế repair. A dùng commit chỉ bổ sung Observer vào runtime gốc. Dùng cùng runner, provider, manifest và fixtures. Xem `benchmark/README.md` của AI Service để tái lập phép đo.
