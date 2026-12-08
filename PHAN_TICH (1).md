# Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

| Lời gọi | Gọi tiếp | Giá trị trả về |
|---|---|---|
| reverse_code("ABC") |reverse_code("BC") |ABC |
|reverse_code("BC")|reverse_code("C")|BC|
|reverse_code("C")| reverse_code("") | C|
|reverse_code("")|Dừng|""

Cách sửa phần ghép:
return reverse_code(code[1:]) + code[0]
## 2. Chạy tay is_symmetric("7887")

| Lời gọi | Chuỗi | Ghi chú |
|---|---|---|
| 1 | "7887" |Ký tự đầu và cuối đều là 7 |
|2| "88" | Ký tự đầu và cuối đều là 8|
|3| "" | Gây lỗi IndexErrror vì ko có ký tự đầu và cuối|

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm
Vì "121" có độ dài lẻ. Sau khi so sánh hai ký tự ngoài cùng, chuỗi còn lại là "2".

Điều kiện len(code) == 1 được thỏa mãn nên hàm trả về True.

Thử thêm mã "123":
- So sánh 1 và 3: khác nhau.
- Hàm trả về False.

## 4. Cơ sở mới; kiểm tra với "", "11", "12"
Sửa điều kiện dừng thành:
if len(code) <= 1:
    return True

|Mã	 |Kết quả mong đợi|	Kết quả sau sửa|
|""	 |True|	True|
|"11"|	True	|True|
|"12"|	False	|False|
## 5. Ba câu hỏi kiểm tra sau khi sửa
Hàm reverse_code:
-Trường hợp cơ sở: Chuỗi rỗng trả về "", đúng yêu cầu.
-Phần ghép: Đảo phần còn lại rồi ghép ký tự đầu vào cuối, đúng thứ tự đảo.
-Tiến về cơ sở: Mỗi lần gọi, chuỗi giảm một ký tự nên cuối cùng về chuỗi rỗng.
Hàm is_symmetric:
-Trường hợp cơ sở: Chuỗi có độ dài 0 hoặc 1 trả về True, đúng yêu cầu.
-Phần ghép: Nếu hai ký tự đầu và cuối bằng nhau thì tiếp tục kiểm tra phần giữa, đúng yêu cầu.
-Tiến về cơ sở: Mỗi lần gọi, chuỗi giảm hai ký tự nên cuối cùng có độ dài 0 hoặc 1.

## 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự
|Hàm	|Số lần gọi với mã dài k ký tự|	Mã dài 5.000 ký tự
|reverse_code|	k + 1|	5.001 lần
|is_symmetric|	Tối đa ⌊k/2⌋ + 1|	Tối đa 2.501 lần