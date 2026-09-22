# Adaptive Web Security — hướng dẫn dùng

Skill này review và củng cố bảo mật cho web app và HTTP API, ưu tiên Go backend cùng Next.js hoặc React client. Nó tách khỏi `adaptive-system-design` (kiến trúc) và `adaptive-ui-design` (giao diện) để mỗi skill giữ một trách nhiệm rõ ràng.

## Cài đặt

Chép nguyên thư mục `adaptive-web-security` vào:

- Cursor: `.cursor/skills/adaptive-web-security/`
- Claude Code: `.claude/skills/adaptive-web-security/`

Có thể dùng ở mức cá nhân bằng `~/.cursor/skills/adaptive-web-security/` hoặc `~/.claude/skills/adaptive-web-security/`.

Không cài song song skill cũ `web-security-libraries`. Skill đó đã deprecated và chỉ còn pointer. Rule `web-security-hardening` (nếu có) chỉ được trỏ sang skill này — không được bảo agent tự thêm package.

## Khi dùng

Skill phù hợp với login, OAuth/OIDC, session, admin, permission, dữ liệu người dùng hoặc tenant, API public, payment, business workflow, WebSocket/SSE, cache, third-party script, webhook, file upload, URL do người dùng cung cấp, API key, secret và production hardening.

Ví dụ:

> Dùng adaptive-web-security để review luồng đăng nhập Next.js và Go. Kiểm tra session, CSRF, quyền truy cập, secret và negative tests; sửa các lỗi xác nhận được trong phạm vi yêu cầu.

> Dùng adaptive-web-security để kiểm tra API tải file. Giải thích attack path, sửa lỗi quan trọng và chạy kiểm tra phù hợp; không in nội dung secret.

Skill không tự cho phép rotate credential, thay đổi production, xóa log hoặc rewrite lịch sử Git. Khi phát hiện secret có thể đã lộ, nó ưu tiên báo phạm vi và đề xuất containment/rotation trước.

Khi thiếu một control, agent phải kiểm tra framework và thư viện dự án đang có trước. Nếu cần thêm giải pháp, agent tìm từ tài liệu và registry chính thức, đánh giá maintenance, advisory, compatibility, license, dependency cost và vận hành; sau đó đề xuất lựa chọn phù hợp thay vì tự viết cryptography, OAuth/OIDC, session, JWT verification, CSRF, WebAuthn hoặc sanitizer. Với yêu cầu triển khai đã được cho phép, agent có thể tích hợp lựa chọn đã xác minh và phải cập nhật manifest/lockfile cùng kiểm thử thực tế.

Mọi dữ liệu đi qua trust boundary đều phải được kiểm tra theo trách nhiệm của boundary hiện tại; validation, authentication, chữ ký, mạng nội bộ, database hoặc service phía trước không tự động chuyển giao niềm tin. Agent đồng thời phải đo chi phí của control, giới hạn công việc đắt tiền và tối ưu bằng reuse, cache đúng phạm vi, index hoặc xử lý bất đồng bộ an toàn. Không được bỏ control bắt buộc chỉ để giảm latency.

## Phối hợp với system design và UI

`adaptive-system-design` quyết định ranh giới, ownership, consistency, scaling và vận hành. `adaptive-web-security` kiểm tra các trust boundary và cách triển khai control. `adaptive-ui-design` lo giao diện, prototype và visual craft; màn login/form chỉ là UI trừ khi anh yêu cầu review bảo mật. Có thể gọi các skill này cùng nhau cho tính năng như authentication, payment, multi-tenancy hoặc public API; với thay đổi nhỏ chỉ gọi skill liên quan.
