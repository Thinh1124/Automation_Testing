# Selenium IDE test cases cho Coolmate

File `coolmate_selenium_ide.side` chứa bộ kịch bản kiểm thử cho các tính năng:
- Đăng nhập (2 test case)
- Đăng ký (2 test case)
- Lọc sản phẩm (2 test case)
- Tìm kiếm sản phẩm (2 test case)

## Cách dùng nhanh
1. Cài extension **Selenium IDE** trên Chrome/Firefox.
2. Mở Selenium IDE > **Open an existing project** > chọn file `coolmate_selenium_ide.side`.
3. Vào mục **Run all tests** để chạy toàn bộ suite.

## Test data/biến cần cấu hình
Trước khi chạy, khai báo trong Selenium IDE (tab Variables):
- `valid_email`, `valid_password`, `invalid_password`
- `account_expected_text`, `login_error_text`
- `first_name`, `last_name`, `new_email`, `existing_email`, `phone`
- `register_password`, `register_success_text`, `register_error_text`
- `category`, `size`, `color`
- `sort_low_to_high_label`, `sort_low_to_high_value`
- `search_keyword`, `search_no_result_keyword`, `no_result_text`

## Lưu ý
- Một số locator có thể cần điều chỉnh theo DOM thực tế tại thời điểm chạy.
- Nên chạy smoke test từng case trước khi đưa vào CI.
