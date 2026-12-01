# AH-GPU-Runtime

Repo chứa các gói GPU runtime tùy chọn cho ứng dụng AndroidHarness.

Các file `.gz` trong release này được tải xuống động bởi app khi người dùng yêu cầu xử lý tăng tốc bằng GPU, giúp giữ kích thước APK ban đầu nhẹ hơn.

## Cách sử dụng

Workflow **Publish GPU runtime packages** trong repo `AH-MAD` sẽ build và upload các gói GPU lên release 1 của repo này.

Nếu không có token publish, các gói GPU vẫn được đính kèm vào artifact build của workflow nightly.
