# Cập nhật danh mục video nhúng 18+

- `video.html`: danh mục video, tìm kiếm và lọc theo 5 nhóm: JAV, JAV HD, JAV Mom, Japan Mom, Japanese Mom.
- `video-data.js`: dữ liệu tĩnh. Mặc định rỗng.
- `quan-tri-video.html`: công cụ nhập metadata và xuất `video-data.js`.

## Cách thêm
1. Mở `quan-tri-video.html` trên website đã xuất bản.
2. Nhập tiêu đề, danh mục và URL nhúng HTTPS dạng `https://xhamster.com/embed/VIDEO_ID`.
3. Nhấn Thêm video, sau đó Xuất file video-data.js.
4. Thay file `video-data.js` trong repository bằng file vừa xuất.

Công cụ quản trị lưu danh sách tạm trong localStorage của trình duyệt đang dùng; nó không tự ghi lên GitHub. Danh mục chỉ tải iframe từ đúng hostname `xhamster.com`, không tự tìm kiếm hay tải video. Quản trị viên phải xác minh quyền nhúng/chia sẻ, độ tuổi, điều khoản nền tảng và luật áp dụng trước khi thêm nội dung.

## Chính sách
Trang là 18+. Video được cung cấp từ nền tảng bên ngoài; Idol-Nhat không lưu trữ tệp video. Việc nhúng không đồng nghĩa nội dung đã được kiểm duyệt hoặc được website sở hữu.


## Danh sách diễn viên Nhật Bản

Trang `dien-vien-nhat-xhamster.html` dẫn tới danh mục quốc gia Nhật Bản do XHamster quản lý. Trang này mở nguồn gốc; có thể thử hiển thị iframe, nhưng nền tảng có thể chặn nhúng. Idol-Nhat không tự động sao chép hoặc thu thập dữ liệu/hình ảnh từ danh mục.
