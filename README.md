# vietnamese-it

Skill viết tiếng Việt cho sản phẩm phần mềm và nhóm phát triển: chat và báo cáo, mô tả PR, đặc tả, nội dung giao diện và trang công khai.

Skill gồm chín thói quen viết, rút ra từ cách tiếng Việt truyền đạt thông tin. Mỗi thói quen đều có câu ví dụ do một người bản ngữ chấm từng câu.

## Vì sao có bản này

Bản trước (STE-VI) chuyển các quy tắc của tiếng Anh kỹ thuật sang tiếng Việt: nêu rõ chủ thể, dùng câu chủ động, dịch từng thuật ngữ. Câu viết theo cách đó đúng ngữ pháp nhưng không ai viết như vậy. Trong các cặp câu được chấm, câu viết theo cách đó chưa lần nào được chọn.

Bản STE-VI vẫn có tại commit `f0fc2de`.

## Chín thói quen

| #   | Thói quen                                    | Ví dụ được chọn                                                    |
| --- | -------------------------------------------- | ------------------------------------------------------------------ |
| 1   | Sự vật là chủ đề của câu                     | Tên doanh nghiệp chỉ hiển thị với đối tác được chọn.               |
| 2   | Không nêu chủ thể khi người đọc không cần    | Lời mời mới sẽ được gửi qua đường dẫn của đối tác tuyển dụng.      |
| 3   | Chỉ viết điều người đọc không tự suy ra được | Hạn gửi hồ sơ: hết ngày 20/12/2026.                                |
| 4   | Từ thông dụng, đúng nghĩa                    | Trang này không tồn tại hoặc tài khoản của bạn không có quyền xem. |
| 5   | Từ của lập trình viên giữ nguyên tiếng Anh   | 982 test pass.                                                     |
| 6   | Nối các câu, mỗi câu một quan hệ             | Do không đổi code của app nên không chạy test.                     |
| 7   | Đánh dấu thời điểm và mức độ bắt buộc        | Ứng viên sẽ phải nhập đúng số điện thoại này để mở đường dẫn.      |
| 8   | Mỗi câu chỉ có một cách hiểu                 | "đối tác vừa được tạo", không viết "đối tác mới"                   |
| 9   | Gọi tên các bên, không dùng "bên kia"        | Đánh giá chỉ được hiển thị khi bạn và đối tác đều đã gửi.          |

Toàn bộ nội dung nằm trong [SKILL.md](SKILL.md) (tiếng Anh, cho tác tử AI đọc): năm bước viết, chín thói quen kèm câu bị loại và câu được chọn, ví dụ theo từng loại văn bản. File [words.md](words.md) là danh sách từ theo từng loại văn bản, mỗi dự án sẽ sửa lại theo từ của mình.

## Cách kiểm tra

Một người bản ngữ, product owner của một nền tảng tuyển dụng, đã chấm 13 đợt, từng câu một. Có hai loại bài: chọn một trong các phương án không ghi nguồn, và chấm cả đoạn do một tác tử AI viết khi chỉ được đọc SKILL.md. Ở đợt kiểm tra chín thói quen, 9 trên 10 đoạn mới đạt và không có đoạn nào bị loại.

Sau đó, skill được dùng để sửa 186 câu trong app của một sản phẩm khác và 49 tên thành phần giao diện. Người chấm xem 14 câu đã sửa, không biết câu nào cũ, câu nào mới: câu mới được chọn 10 lần, câu cũ không được chọn lần nào. Các nhận xét đó đã được đưa vào SKILL.md. Ở đợt kiểm tra tiếp theo, cả 10 câu mới trong app đều đạt. Khi rà soát 20 câu cũ, tác tử không sửa câu nào trong 10 câu đã ổn. Trong 10 câu được sửa, 9 câu đạt.

Bản trong repo này đã bỏ tên sản phẩm và tên người. Bản này chưa được chấm lại.

## Cài đặt

Claude Code, cho mọi dự án:

```
git clone https://github.com/lagz0ne/vietnamese-it ~/.claude/skills/vietnamese-it
```

Claude Code, cho một dự án: sao chép `SKILL.md` và `words.md` vào `.claude/skills/vietnamese-it/` của dự án.

Tác tử AI khác: cho tác tử đọc `SKILL.md` trước khi viết tiếng Việt.

## Sử dụng

1. Yêu cầu tác tử viết tiếng Việt. Tác tử sẽ đọc `SKILL.md` trước khi viết.
2. Từ ngữ của sản phẩm được ưu tiên hơn skill: bảng thuật ngữ, tên vai trò, cách xưng hô.
3. Khi người bản ngữ trong nhóm sửa một câu, lưu câu đó cùng nhận xét, sau đó cập nhật thói quen tương ứng trong bản của nhóm. Cách thêm thói quen và cách kiểm tra có trong mục "Use it in your project" của `SKILL.md`.

## English

A skill for writing Vietnamese in a software product and its team: chat and reports, PR text, specs, app copy and public pages. It has nine habits of how Vietnamese carries information, each backed by sentences that a native reader judged one by one. It replaces the earlier STE-VI version (ASD-STE100 mapped onto Vietnamese), which is still at commit `f0fc2de`. Install: clone into `~/.claude/skills/vietnamese-it`.

## Giấy phép

MIT.
