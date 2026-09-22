# Adaptive UI Design — hướng dẫn dùng

Skill giúp agent thiết kế và dựng giao diện web/app vừa đủ cho brief, dùng craft rules và mẫu hoàn thiện lấy từ [nexu-io/open-design](https://github.com/nexu-io/open-design). Hướng dẫn cho agent dùng tiếng Anh đơn giản; agent trả lời theo ngôn ngữ của anh.

## Stack ưu tiên

- Client: **Next.js hoặc React SPA**, chọn theo nhu cầu render và triển khai.
- Backend khi cần: **Go**.
- Ngôn ngữ client đề xuất: **TypeScript**.
- Skill này lo giao diện, tương tác và visual craft. Nghiệp vụ và ghi dữ liệu chính vẫn thuộc Go khi dự án dùng Go.

Không cần cài Open Design desktop app, daemon, hay MCP. Gói này chạy như skill Cursor/Claude Code thông thường.

## Cài vào dự án

Chép **toàn bộ thư mục `adaptive-ui-design`**, giữ nguyên `craft/`, `templates/`, `upstream/`, và `references/`, vào:

- Cursor: `.cursor/skills/adaptive-ui-design/`
- Claude Code: `.claude/skills/adaptive-ui-design/`

Có thể dùng ở mức cá nhân bằng `~/.cursor/skills/adaptive-ui-design/` hoặc `~/.claude/skills/adaptive-ui-design/`.

Nếu thư mục đích đã có skill cùng tên, so sánh và hợp nhất trước khi ghi đè.

## Dùng ngay

Trong Cursor hoặc Claude Code, gọi `/adaptive-ui-design` rồi mô tả việc cần làm, ví dụ:

> Dùng adaptive-ui-design để làm landing SaaS cho công cụ quản lý kho. Xuất `index.html`, hướng tối giản, một accent xanh đậm.

> Dùng adaptive-ui-design để thiết kế dashboard đơn hàng trong dự án Next.js hiện có. Tái sử dụng component và token của repo; chưa đụng backend.

> Dùng adaptive-ui-design để polish màn login mobile. Chỉ UI; bảo mật session để adaptive-web-security xử lý sau.

## Cách skill thích nghi

- Chỉnh nhỏ: đọc craft cần thiết rồi sửa tại chỗ.
- Màn hình mới rõ loại: chọn một template trong `templates/`, dùng seed/layout nếu có.
- Redesign hoặc brand system: thêm đúng một skill trong `upstream/` khi brief cần parse, design system, review, hoặc hướng dẫn nền tảng.
- Template Open Design: dùng nhịp layout và seed; bỏ qua `DESIGN.md` bắt buộc, thẻ `<artifact>`, và `data-od-id`. Xem `references/template-overrides.md`.
- Trong repo React/Next.js: ưu tiên sửa code dự án, không tạo HTML song song trừ khi anh yêu cầu prototype tách.
- Login/form: làm UI và state hiển thị; không tự invent CSRF, session, hay cryptography.

## Các thư mục

- `SKILL.md`: quy trình chính.
- `craft/`: quy tắc craft phổ quát (typography, color, anti-slop, state, form, a11y, …).
- `templates/`: mẫu hoàn thiện kèm `example.html`, seed HTML, checklist.
- `upstream/`: skill gốc dùng làm tài liệu tham chiếu khi brief sâu hơn.
- `references/`: bảng chọn template, routing craft, overlay Cursor, Path B React, Go/React UI, output, nguồn, acceptance.
- `LICENSE`, `SOURCE.md`: Apache-2.0 và commit nguồn.

## Phối hợp bộ ba skill

| Skill | Trách nhiệm |
| --- | --- |
| `adaptive-system-design` | Kiến trúc, API, dữ liệu, vận hành |
| `adaptive-web-security` | Trust boundary, auth, XSS/CSRF, secret |
| `adaptive-ui-design` | Giao diện, prototype, visual craft |

Có thể gọi cả ba cho tính năng lớn như đăng nhập hoặc dashboard có dữ liệu nhạy cảm; với việc nhỏ chỉ gọi skill liên quan.

## Bảo trì

Khi sửa skill, dùng [references/acceptance-scenarios.md](references/acceptance-scenarios.md). Không đưa checklist kịch bản vào câu trả lời dự án hằng ngày. Không sửa nội dung file gốc trong `craft/`, `templates/`, `upstream/` trừ khi cập nhật có chủ đích từ upstream và ghi lại commit trong `SOURCE.md`.
