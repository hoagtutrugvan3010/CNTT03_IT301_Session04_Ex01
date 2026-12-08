# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| reverse_code("ABC") | | |

Cách sửa phần ghép:

## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú |
|---|---|---|
| 1 | "7887" | |

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm
- is_symmetric("121"): '1' == '1' -> gọi is_symmetric("2")
- is_symmetric("2"): len = 1 -> True
- Chuỗi độ dài lẻ rút về đúng 1 ký tự nên chạm được cơ sở len == 1, vì vậy không lỗi nghĩa là code cũ chỉ ăn may với mã độ dài lẻ

Thử thêm mã lẻ không đối xứng "12341":

"12341": '1' == '1' -> gọi "234"
"234": '2' != '4' -> lỗi

Kết quả lỗi->với độ dài lẻ thì code cũ không sai lỗi chỉ nằm ở độ dài chẵn
## 4. Cơ sở mới; kiểm tra với "", "11", "12"
- Đổi if len(code) == 1: thành:
if len(code) <= 1:
    return True
## 5. Ba câu hỏi kiểm tra sau khi sửa
- Cơ sở: chuỗi rỗng trả về "" - đúng, đảo chuỗi rỗng thì vẫn rỗng.
Phần ghép: nếu reverse_code(code[1:]) đã đảo đúng phần còn lại thì cộng thêm code[0] vào cuối sẽ ra chuỗi đảo của cả code - đúng.
Tiến về cơ sở: mỗi lần gọi bỏ đi 1 ký tự (code[1:]) nên chắc chắn về "".

is_symmetric

Cơ sở: độ dài 0 hoặc 1 trả True - đúng, chuỗi rỗng và chuỗi 1 ký tự đọc xuôi ngược như nhau.
Phần ghép: chuỗi đối xứng khi và chỉ khi ký tự đầu = ký tự cuối VÀ phần giữa cũng đối xứng. Nếu đầu khác cuối thì trả False luôn, còn không thì lấy kết quả của phần giữa - đúng.
Tiến về cơ sở: mỗi lần bớt 2 ký tự (code[1:-1]), dộ dài lẻ về 1, độ dài chẵn về 0, cả hai đều nằm trong len <= 1 nên luôn dừng
## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự
Với mã dài k ký tự:

reverse_code: gọi k lần đệ quy (cộng lần gọi đầu là k + 1 lần, tính cả lần chạm chuỗi rỗng).
is_symmetric: mỗi lần bớt 2 ký tự nên khoảng k/2 lần (tệ nhất là khi mã đối xứng, phải đi hết; nếu đầu cuối khác nhau sớm thì dừng sớm).

Mã thật chỉ dài 1-20 ký tự nên tối đa khoảng 20 lần, không vấn đề gì.

Mã dài 5.000 ký tự: Python giới hạn độ sâu đệ quy mặc định khoảng 1000 (Lesson 03).

reverse_code cần ~5000 tầng -> vượt giới hạn, báo RecursionError: maximum recursion depth exceeded.
is_symmetric với mã đối xứng cần ~2500 tầng -> cũng vượt, bị RecursionError.

Mình đã thử chạy với "A" * 5000 và cả hai hàm đều báo RecursionError. Ngoài ra mỗi lần cắt chuỗi (code[1:], code[1:-1]) là tạo chuỗi mới nên với chuỗi dài cũng tốn thêm bộ nhớ. Với bài này thì mã tối đa 20 ký tự nên vẫn ổn, nhưng nếu sau này mã dài hơn thì không nên dùng đệ quy kiểu này
