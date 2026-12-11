# Adaptive System Design — hướng dẫn dùng

Skill giúp agent thiết kế vừa đủ cho yêu cầu và điều kiện của dự án. Hướng dẫn cho agent dùng tiếng Anh đơn giản; agent được yêu cầu trả lời theo ngôn ngữ của anh.

## Stack ưu tiên

- Backend: **Go**.
- Client: **Next.js hoặc React SPA**, chọn theo nhu cầu render, tương tác và triển khai. Next.js được xây trên React.
- Ngôn ngữ client đề xuất: **TypeScript**; đây là mặc định gợi ý, không bắt buộc chuyển dự án JavaScript hiện có.
- Khi dùng Go làm backend, Go sở hữu nghiệp vụ và ghi dữ liệu chính. Next.js đảm nhiệm giao diện/render và lớp trung gian khi cần; tránh lặp nghiệp vụ ở hai nơi.

Ưu tiên này áp dụng cho dự án mới. Yêu cầu cụ thể và ràng buộc dự án được xét trước; agent không tự chuyển công nghệ của một dự án đang hoạt động chỉ vì skill có stack yêu thích.

## Cài vào dự án

Chép **toàn bộ thư mục `adaptive-system-design`**, giữ nguyên thư mục `references` bên trong, vào một vị trí phù hợp:

- Cursor: `.cursor/skills/adaptive-system-design/`
- Claude Code: `.claude/skills/adaptive-system-design/`

Đường dẫn tính từ thư mục gốc dự án. Đây là gói bàn giao; chưa tự cài vào cấu hình cá nhân của anh. Nếu thư mục đích đã có skill cùng tên, so sánh và hợp nhất trước khi ghi đè.

Có thể dùng cho mọi dự án trên máy bằng vị trí cá nhân `~/.cursor/skills/adaptive-system-design/` hoặc `~/.claude/skills/adaptive-system-design/`.

Nguồn hướng dẫn cài: [Cursor](https://cursor.com/docs/skills), [Claude Code](https://code.claude.com/docs/en/skills). Khả năng tự chọn skill phụ thuộc công cụ và cấu hình. Khi cần chắc chắn, gọi tên skill trong yêu cầu.

Với agent khác: dùng cơ chế Agent Skills của công cụ đó. Nếu công cụ không hỗ trợ, yêu cầu nó đọc `SKILL.md` và các tài liệu được dẫn theo nhu cầu. Không cần đổi nội dung skill sang định dạng riêng của từng hãng.

## Dùng ngay

Trong Cursor hoặc Claude Code, gọi `/adaptive-system-design` rồi mô tả việc cần làm, ví dụ:

> Dùng adaptive-system-design để đọc dự án trước khi thêm chức năng đặt hàng. Xác định mức thiết kế cần thiết, giải thích bằng tiếng Việt dễ hiểu, rồi triển khai và kiểm tra. Nhóm có hai người, ưu tiên dễ vận hành.

Khi chỉ muốn học và thiết kế:

> Dùng adaptive-system-design để thiết kế ứng dụng quản lý kho cho năm nhân viên. Chưa viết code. Giải thích mỗi lựa chọn, một phương án thay thế và một bài thực hành nhỏ để em hiểu nguyên lý.

Khi muốn cải thiện hệ thống hiện có:

> Dùng adaptive-system-design để tìm nguyên nhân API tìm kiếm chậm. Dựa trên code và số đo; đề xuất thay đổi có lợi nhất và kiểm tra lại kết quả.

## Cách skill thích nghi

- Việc nhỏ: kiểm tra tác động ngắn gọn rồi làm.
- Thay đổi dữ liệu, API hoặc tích hợp: thiết kế tập trung vào phần bị ảnh hưởng.
- Tiền, dữ liệu nhạy cảm, phục hồi hoặc hệ phân tán: phân tích kỹ các tình huống lỗi.
- Thiếu thông tin: ghi rõ giả định có thể thay đổi; chỉ hỏi khi câu trả lời quyết định một lựa chọn quan trọng.
- Yêu cầu code: sau phần thiết kế cần thiết, tiếp tục triển khai và kiểm tra.

Skill không mặc định thêm microservices, Redis, Kafka hoặc Kubernetes. Agent phải nối mỗi thành phần với một nhu cầu cụ thể và giải thích chi phí đi kèm. Quy mô người dùng không thay thế việc đánh giá rủi ro.

Skill chỉ xử lý bảo mật ở mức kiến trúc: dữ liệu nhạy cảm, trust boundary, yêu cầu xác thực, phân quyền, cô lập và audit. Với login, admin, dữ liệu người dùng, API public, payment, upload, webhook hoặc secret, dùng thêm skill `adaptive-web-security` để review cách triển khai và kiểm thử lỗ hổng.

Với landing, dashboard, mobile, login UI, wireframe hoặc prototype giao diện, dùng thêm skill `adaptive-ui-design`. Skill này chỉ chạm UI ở mức ranh giới client và lựa chọn stack.

## Các tệp

- `SKILL.md`: quy trình chính và điều kiện áp dụng.
- `references/go-react-stack.md`: lựa chọn Go, Next.js/React và ranh giới giữa backend với client.
- `references/implementation-profile.md`: baseline Go, PostgreSQL, HTTP/JSON và TypeScript có thể ghi đè.
- `references/api-contracts.md`: hợp đồng API, compatibility, contract test, và cách chọn xuất schema theo ngôn ngữ cùng framework đang dùng.
- `references/deployment-and-operations.md`: topology, rollout, migration, observability và recovery.
- `references/design-depth.md`: mức độ phân tích, ước lượng và điều kiện mở rộng.
- `references/component-decisions.md`: chọn thành phần theo nhu cầu.
- `references/data-and-failures.md`: tính đúng đắn, retry, lỗi, migration và phục hồi.
- `references/output-and-examples.md`: cách trình bày và ví dụ áp dụng.
- `references/sources.md`: nguồn, ghi công và phần bổ sung so với Primer.
- `references/acceptance-scenarios.md`: tình huống đánh giá hành vi khi bảo trì skill; không dùng làm mẫu trả lời hằng ngày.

Đây là khung hỗ trợ quyết định, không phải bản tóm tắt đầy đủ mọi mục của Primer. Sau khi dùng trên một dự án thật, có thể chỉnh các nguyên tắc theo hạn chế và phản hồi cụ thể của dự án đó.

## Bảo trì skill

Khi sửa skill, dùng [references/acceptance-scenarios.md](references/acceptance-scenarios.md). Chạy theo đợt: **1, 5, 3** trước (CSS, backend không-Go, thanh toán), rồi 2/4/10, rồi 6–9. Chấm quyết định và artifact, không chấm câu chữ.

Ghi biên bản theo mẫu trong tệp đó: prompt, agent, references đã tải, quyết định, pass/fail, sửa hẹp. Một lần sai bất thường không đủ để thêm luật toàn cục. Chỉ sửa hẹp đúng chỗ fail lặp.

Không đưa checklist kịch bản vào câu trả lời dự án hằng ngày. Không thêm chương Primer hay tệp reference mới trừ khi cùng một lỗ hổng lặp lại.
