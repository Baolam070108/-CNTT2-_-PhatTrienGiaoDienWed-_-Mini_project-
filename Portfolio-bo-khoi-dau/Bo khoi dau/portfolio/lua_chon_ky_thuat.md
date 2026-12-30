# Lựa chọn kỹ thuật và lý do

Mức AI: AI-0 (tự viết, không nhờ AI viết hộ). Viết ít nhất 3 mục, mỗi mục một tiêu đề cấp hai `##`, từ 25 từ trở lên, có phần "Lý do".
Mỗi mục trả lời: bạn chọn cách nào, có cách nào khác, vì sao chọn cách này, kiểm bằng gì (số đo ở một bề rộng cụ thể).
Xóa các dòng hướng dẫn trong dấu chú thích khi viết xong.

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Lựa chọn: Em dùng Flexbox kết hợp flex-wrap để sắp xếp thẻ dự án theo từng màn hình

Lý do: Cách này giúp thẻ tự xuống dòng khi thiếu chỗ, dễ thay đổi số thẻ mỗi hàng và phù hợp với cả điện thoại lẫn máy tính

## 2. Cách đặt điểm ngắt và thứ tự viết

Lựa chọn: Em chọn Mobile-First, sử dụng hai điểm ngắt 768px và 1024px

Lý do: Em ưu tiên điện thoại trước vì màn hình nhỏ cần bố cục đơn giản. Khi màn hình rộng hơn, Media Query sẽ điều chỉnh cách sắp xếp nội dung phù hợp

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Lựa chọn: Em dùng .container với max-width: 1152px, margin: 0 auto và ảnh có max-width: 100%

Lý do: Cách này giúp nội dung được căn giữa, không quá rộng trên máy tính. Ảnh tự co theo vùng chứa nên hạn chế tràn ngang trên điện thoại