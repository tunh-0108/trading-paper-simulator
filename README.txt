PAPER TRADER — PWA OFFLINE

FILES
- index.html: ứng dụng Paper Trader (IndexedDB, replay, import CSV, hotkeys)
- manifest.webmanifest: thông tin cài đặt PWA
- service-worker.js: lưu app shell để mở lại khi offline
- icons/: biểu tượng ứng dụng

DEPLOY
1. Upload toàn bộ nội dung thư mục này lên một hosting static có HTTPS.
   Có thể dùng GitHub Pages (miễn phí). Giữ nguyên cấu trúc thư mục.
2. Trên iPhone, mở URL bằng Safari khi đang có Internet.
3. Chờ app tải xong và service worker cài đặt. Mở app thêm một lần nếu cần.
4. Safari > Share > Add to Home Screen > bật Open as Web App (nếu có) > Add.
5. Mở biểu tượng Paper Trader từ Home Screen. Thử bật Airplane Mode và mở lại.

LƯU Ý OFFLINE
- App shell được cache sau lần truy cập đầu tiên. CSV và dữ liệu giao dịch lưu trong IndexedDB trên chính thiết bị/trình duyệt đó.
- Không có đồng bộ giữa iPhone và máy tính; hãy export/backup CSV.
- Cập nhật app cần kết nối mạng ít nhất một lần để tải phiên bản mới.
- Dữ liệu không phải lưu trữ vô hạn; iOS có thể áp dụng giới hạn/quản lý dung lượng.
- Nếu xóa dữ liệu website hoặc gỡ app, dữ liệu cục bộ có thể mất.
- PWA cần HTTPS (hoặc localhost) để Service Worker hoạt động.
