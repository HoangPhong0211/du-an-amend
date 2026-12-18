# Báo cáo thực hành: Unstaging và git commit --amend

## Bài tập 1
- Đã tạo 3 tệp .txt, .txt, c.txt.
- Dùng git restore --staged b.txt để loại .txt khỏi Staging Area.
- Đã commit thành công .txt và c.txt.

## Bài tập 2: So sánh SHA-1 và rủi ro khi amend commit đã push
- Khi chạy git commit --amend, Git không sửa trực tiếp commit cũ mà **tạo ra một commit hoàn toàn mới** có mã băm SHA-1 khác để thay thế.
- **Lý do không nên amend commit đã push lên GitHub:** Lịch sử cục bộ và lịch sử trên remote bị lệch (diverged). Nếu người khác đã pull commit cũ về làm việc, việc bắt buộc dùng git push --force sẽ ghi đè và làm hỏng lịch sử làm việc của cả nhóm.
