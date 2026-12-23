# Phân tích lỗi: thứ tự gọi khách lên xe

## 1. Chạy tay mã hiện tại

Kịch bản đầu vào:
- app = [("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")]
- counter = [("07:05", "V108"), ("07:40", "V220"), ("09:10", "V305")]

| Vòng | app còn lại | counter còn lại | Cặp so sánh | result |
|---|---|---|---|---|
| 1 | [("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")] | [("07:05", "V108"), ("07:40", "V220"), ("09:10", "V305")] | ("07:05", "V512") <= ("07:05", "V108") (False do "V512" > "V108") | ["V108"] |
| 2 | [("07:05", "V512"), ("07:20", "V430"), ("08:00", "V601")] | [("07:40", "V220"), ("09:10", "V305")] | ("07:05", "V512") <= ("07:40", "V220") (True) | ["V108", "V512"] |
| 3 | [("07:20", "V430"), ("08:00", "V601")] | [("07:40", "V220"), ("09:10", "V305")] | ("07:20", "V430") <= ("07:40", "V220") (True) | ["V108", "V512", "V430"] |
| 4 | [("08:00", "V601")] | [("07:40", "V220"), ("09:10", "V305")] | ("08:00", "V601") <= ("07:40", "V220") (False) | ["V108", "V512", "V430", "V220"] |
| 5 | [("08:00", "V601")] | [("09:10", "V305")] | ("08:00", "V601") <= ("09:10", "V305") (True) | ["V108", "V512", "V430", "V220", "V601"] |
| Kết thúc while | [] | [("09:10", "V305")] | Điều kiện app and counter sai | ["V108", "V512", "V430", "V220", "V601"] |
| Vòng for 1 | [] | [("09:10", "V305")] | Duyệt app (rỗng, không chạy) | ["V108", "V512", "V430", "V220", "V601"] |
| Vòng for 2 | [] | [("09:10", "V305")] | Vẫn duyệt app (rỗng, không chạy) | ["V108", "V512", "V430", "V220", "V601"] |

## 2. Lỗi cùng giờ đặt

- **Nguyên nhân:** Ở điều kiện if app[0] <= counter[0]:, Python so sánh hai tuple từ phần tử đầu tiên. Khi giờ đặt bằng nhau ("07:05" == "07:05"), Python tiếp tục so sánh phần tử thứ hai là **mã vé**. Vì theo thứ tự bảng chữ cái "V512" > "V108" nên biểu thức trả về False, dẫn đến vé quầy V108 bị đẩy lên trước vé ứng dụng V512.
- **Cách sửa:** Chỉ so sánh phần tử giờ đặt (chỉ số 0): if app[i][0] <= counter[j][0]:.

## 3. Lỗi bỏ sót khách

- **Dòng gây lỗi:** Vòng for thứ hai ở cuối hàm bị chép nhầm thành for time, code in app: thay vì duyệt qua counter.
- **Vì sao lỗi không lộ khi quầy hết vé trước ứng dụng:** Nếu counter hết trước, phần tử còn sót lại nằm trong app, mà vòng for thứ nhất đã duyệt và thêm hết phần còn lại của app vào result, nên result vẫn đủ khách.

## 4. Lỗi sửa list vào và cách dùng chỉ số

- **Lý do dòng in cuối ra 0 và 1:** Mã cũ dùng app.pop(0) và counter.pop(0), rút trực tiếp phần tử khỏi hai list gốc truyền vào. Khi kết thúc vòng while, app đã bị rút hết (còn 0 phần tử) và counter còn lại đúng 1 phần tử chưa được duyệt tới là ("09:10", "V305") (vì app hết trước và vòng for cuối không duyệt counter).
- **Cách viết lại bằng hai chỉ số i, j:**
  python
  i = 0
  j = 0
  while i < len(app) and j < len(counter):
      if app[i][0] <= counter[j][0]:
          result.append(app[i][1])
          i += 1
      else:
          result.append(counter[j][1])
          j += 1
  while i < len(app):
      result.append(app[i][1])
      i += 1
  while j < len(counter):
      result.append(counter[j][1])
      j += 1