<img src="docs/icon.png" width="96" alt="CRemote">

# CRemote

Xem và điều khiển máy Windows từ máy Mac, và ngược lại, qua mạng UltraViewer. Đây là bản dùng cá nhân, không thuộc UltraViewer.

## Tải về

Vào [bản mới nhất](https://github.com/cuonghm89/CRemote/releases/latest):

- **Mac** (macOS 12 trở lên): tải `CRemote-….zip`, giải nén, kéo CRemote vào Applications.
- **Windows** (Windows 10 trở lên): tải và chạy `CRemote-Setup-….exe`.

Sau lần cài đầu, CRemote tự tìm và tải bản mới.

## Giấy phép

MIT, xem [LICENSE](LICENSE). Thư viện đi kèm: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Điều khiển từ điện thoại

Khi đang chia sẻ, CRemote trên Windows có sẵn một trang web ở `http://localhost:8377`, chỉ chính máy đó mở được. Trang chỉ cho vào khi đã bật **Ask for a code once a day**. Để mở từ ngoài, cần một tên miền trên Cloudflare:

1. Trong Cloudflare Zero Trust, tạo ứng dụng Access kiểu self-hosted cho địa chỉ sẽ dùng, chỉ cho phép email của bạn. Làm bước này trước để địa chỉ không lúc nào mở cho mọi người.
2. Tạo một Tunnel (cloudflared), cài trên máy Windows bằng lệnh mà Cloudflare đưa ra.
3. Trong Tunnel, trỏ địa chỉ đó tới `http://localhost:8377` và bật phần kiểm tra Access JWT (Protect with Access).

Trang này luôn cần mật khẩu của máy và mã 6 số của ngày, và không mở nếu thiếu Access. Trên điện thoại, một ngón di con trỏ như bàn rê, chạm để bấm, hai ngón để cuộn, chụm để phóng to; chạm hai ngón hoặc giữ để bấm chuột phải, giữ rồi kéo để kéo thả. Khi máy có nhiều màn hình, nút **Screen** chuyển lần lượt từng màn hình rồi tới tất cả. Nút **Pointer** đổi sang chạm thẳng vào chỗ cần bấm, **More** có các phím tắt, khóa máy và ngắt kết nối. Vào từ điện thoại thì phiên đang mở ở máy khác bị ngắt. Cloudflare đứng giữa nên giải mã được dữ liệu đi qua, khác với kết nối trực tiếp trong mạng nội bộ.
