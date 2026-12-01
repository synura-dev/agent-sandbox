# Agent Sandbox

Sandbox Linux cô lập để agent AI chạy các tác vụ rủi ro hoặc thường ngày. Agent kết nối tới một endpoint MCP từ xa và có công cụ tạo sandbox, chạy lệnh, quản lý file.

Endpoint: `https://sandbox.synura.dev/mcp` (Streamable HTTP, OAuth 2.1 với PKCE; discovery tại `/.well-known/oauth-protected-resource`)

## Bắt đầu nhanh

1. Đăng nhập bằng GitHub hoặc Google tại https://sandbox.synura.dev/login.
2. Trong dashboard, tạo MCP client. Bạn nhận `client_id` và một secret chỉ hiện một lần.
3. Kết nối agent: bấm "Sao chép lời nhắc cài đặt" rồi dán cho agent, hoặc dùng cấu hình trong [configs/](configs/) ([Claude Code](configs/claude-code.md), [Cursor](configs/cursor.json), [n8n](configs/n8n.md), [Claude Desktop](configs/claude-desktop.md)). Mẫu: [setup-prompt.md](setup-prompt.md).

## Công cụ

- Sandbox: `sandbox_create`, `sandbox_delete`, `list`, `inspect`, `start`, `stop`, `restart`, `logs`, `stats`, `quota`
- Lệnh: `exec` (argv, không qua shell)
- File: `file_read`, `file_write`, `file_list`
- Tác vụ nền: `job_start`, `job_status`, `job_logs`, `job_kill`

Xem [examples/](examples/) để có prompt mẫu.

## Mô hình bảo mật

- Mỗi sandbox được cô lập; các sandbox không truy cập được nhau hay máy chủ.
- Lưu lượng ra ngoài đi qua proxy.
- Bạn chỉ thấy và điều khiển sandbox của mình.
- Truy cập dùng OAuth 2.1 với PKCE; giữ kín client secret.

## Gói, giới hạn và giờ mở cửa

Có gói miễn phí. Giới hạn tài nguyên tùy gói và có thể thay đổi; xem trong dashboard. Trong đợt chạy miễn phí, dịch vụ có thể chỉ mở trong một số giờ mỗi ngày; đây là chính sách của đợt này, được ghi trên trang web.

## Liên kết

Trang và dashboard: https://sandbox.synura.dev. Báo lỗi bảo mật: [SECURITY.md](SECURITY.md). Giấy phép: [MIT](LICENSE).
