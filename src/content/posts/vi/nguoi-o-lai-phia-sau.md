---
title: Người ở lại phía sau
description: "Hồ sơ C-0001: Vì sao một phép LEFT JOIN trả về NULL cho cột khóa chính và khiến cả bản xuất Vùng Tây thất bại?"
pubDate: 2026-12-16
lang: vi
translationKey: nguoi-o-lai-phia-sau
draft: false
---

*Hồ sơ điều tra. Mọi tên kỹ thuật và tên dự án (thủ tục, bảng, cột, màn hình, mã khóa, số liệu) đã được thay bằng tên giả. Cấu trúc logic của vụ việc giữ nguyên.*

## I. Lời khai đầu tiên

Vụ án đến vào buổi sáng, bằng một dòng ngắn:

> *Msg 5xx. Cannot insert the value NULL into column ‘PK\_TheTenTau’, table ‘@bangkhoa\_thetentau’; column does not allow nulls. INSERT fails.*

Người cộng sự đặt lên bàn lệnh anh vừa chạy: **Vùng Tây**, kỳ **Giêng-cũ**, chế độ `HAIDANG`, mức vùng. Không ai sửa mã nguồn, và thủ tục `gp_XuLyHonDaoChoXuatByTieuChi` vẫn nằm yên ở đó như mọi ngày.

“Nó chết ở dòng 612,” anh nói.

Tôi mở bản đã commit và đếm tới dòng 612. Đúng chỗ đó là một câu lệnh `INSERT`. Thủ tục không bị ai đụng vào. Nó chỉ gặp một thứ mà nó không biết cách đối xử.

Trong nghề này, tôi học được một điều: **một cột không cho NULL mà lại nhận NULL thì không phải lỗi của cột. Ai đó đã đưa nó một thứ không tồn tại.**

---

## II. Hiện trường

Tôi không tin lời khai. Tôi tin dấu vết.

Dấu vết thứ nhất nằm ngay trong định nghĩa bảng. Cột `PK_TheTenTau` của bảng gốc `TheTenTau` là `INT NOT NULL IDENTITY`. Không có đường nào để một dòng thẻ tên thật mang khóa NULL.

Vậy NULL không đến từ một dòng hỏng. **NULL đến từ một dòng không có.**

Tôi lần theo câu lệnh. Thủ tục lấy các con tàu trong bảng `SoDuTau`, rồi nối sang bảng `TheTenTau` bằng `LEFT JOIN`. Con tàu nào không tìm thấy thẻ tên thì mọi cột bên thẻ tên trả về trống. `SELECT DISTINCT` gộp tất cả những khoảng trống đó thành một giá trị NULL duy nhất. Một mình nó đủ làm cột khóa chính từ chối cả câu lệnh.

Điều kiện nối gồm: cảng, kỳ, mã tàu, ngôn ngữ, ngoại lệ theo đội.

“Cảng nào?” người cộng sự hỏi.

Tôi chỉ vào một dòng:

```
tt.FK_CangTheTen = d.FK_CangTheTen
```

“Cảng **của đội, lúc này**,” tôi nói. “Không phải cảng của đội lúc con tàu được ghi vào sổ.”

Anh im lặng. Tôi cũng chưa hiểu hết ý nghĩa của câu đó.

---

## III. Hai nghi phạm đầu tiên

Có hai đội trong Vùng Tây không có cảng nào. **Đội Mưa** và **Đội Gió**: cột `FK_CangTheTen` của cả hai đều NULL. Nghi phạm hoàn hảo: không có cảng thì không có thẻ tên.

Tôi gần như đã viết tên họ vào báo cáo. Rồi người cộng sự gửi kết quả đếm số tàu:

| Đội | Cảng | Số tàu ở kỳ Giêng-cũ |
| ----------- | ------------ | -------------------- |
| Đội Mưa | không có | **0** |
| Đội Gió | không có | **0** |
| Đội Mây | Cảng Mới | **0** |
| **Đội Sao** | **Cảng Mới** | **N** |

Hai đội không cảng có chứng cứ ngoại phạm. Họ **không có con tàu nào** ở kỳ này, nên không có gì để nối, và không có gì để thành NULL. Đội Mây cũng ngoại phạm vì cùng lý do.

Chỉ còn một đội có tàu mà ngón tay chỉ vào Cảng Mới: **Đội Sao**.

---

## IV. Lời khai của số liệu

Tôi không hỏi con người. Tôi hỏi dữ liệu. Câu hỏi đơn giản: *con tàu nào mất thẻ tên, và vì sao?*

Truy vấn trả về đúng một đội. N dòng. Tất cả cùng một lý do: **cảng của đội không có thẻ tên nào cho mã tàu này, ở bất kỳ kỳ nào.**

Rồi tôi so hai cảng:

|  | Cảng Cũ | Cảng Mới |
| ---------------------- | ---------- | -------------- |
| Thẻ tên ở kỳ Giêng-cũ | hàng nghìn | **0** |
| Kỳ đầu tiên có thẻ tên | từ rất sớm | một kỳ gần đây |

Cảng Mới sinh ra sau khi kỳ Giêng-cũ đã đóng. Nó chưa bao giờ biết đến những con tàu này.

Người cộng sự hỏi câu mà tôi chờ từ lâu: “Vậy N con tàu của Đội Sao thật sự không có thẻ tên ở đâu cả?”

Tôi gõ truy vấn cuối cùng và đọc kết quả hai lần:

```
TauCuaDoiSao   CoTheTenOCangCu   CoTheTenOCangMoi
N              N                 0
```

**N trên N.** Thẻ tên có đủ. Nó không bị mất. Nó nằm ở **Cảng Cũ**, còn Đội Sao đã dời sang bến mới mà **không mang theo thứ gì**.

Nạn nhân không bị giết. Nó bị **bỏ lại**.

---

## V. Bức tường kính

Đến đây, tôi muốn người cộng sự tự nhìn thấy bằng mắt mình. Tôi chỉ cho anh đường đi trên giao diện: mở **Kho &gt; Tàu**, chọn cảng, chọn kỳ.

Anh quay lại sau mười phút. “Không tìm thấy kỳ Giêng-cũ trong danh sách.”

Tất nhiên. Danh sách kỳ ở trang này chỉ liệt kê kỳ **đang mở**. Kỳ Giêng-cũ đã đóng từ rất lâu. **Hiện trường nằm sau một bức tường kính**: nhìn thấy trong SQL, vô hình trên màn hình.

Anh thử mở kỳ khác. Cảng Mới hiện ra trống trơn. Đúng như dự đoán, nhưng không chứng minh được gì về kỳ Giêng-cũ.

Hai ngày sau, anh mở trang **Danh mục tàu** của Đội Sao. Cột **Mục K.7 - Tên gọi tàu** trống ở mọi dòng. Anh nhập thử một giá trị. Nút Lưu sáng lên, bản xuất chạy trở lại.

Nhưng khi anh xóa trắng ô để tái hiện lỗi, nút Lưu **tắt**.

“Tại sao nó chặn tôi xóa, mà không chặn ai làm cho nó trống?” anh hỏi.

Câu hỏi hay nhất cả vụ án. Tôi lục mã giao diện và thấy `TRUONG_BAT_BUOC = [‘tenGoi’]`. Chốt chặn này **chỉ nằm ở giao diện**. Ở phía máy chủ, trong phạm vi tôi đã tìm, không có chốt tương đương.

Chốt chặn đứng ở cửa trước, trong khi nhà có hai cửa sau.

---

## VI. Hai cánh cửa sau

Tôi không để người cộng sự chỉ tin lời tôi. Tôi đưa cho anh hai kịch bản.

**Cánh cửa thứ nhất: xóa thẻ tên.** Vào **Kho &gt; Tàu**, xóa thẻ tên của một con tàu đang có trong sổ. Giao diện không hỏi con tàu có đang được dùng không. Cơ sở dữ liệu cũng không hỏi, vì `SoDuTau` và `TheTenTau` chỉ gặp nhau qua một phép nối, không có khóa ngoại giữa hai bên.

Anh làm. Cột Mục K.7 trống. Bản xuất lỗi, **cùng một thông báo**.

**Cánh cửa thứ hai: đổi cảng của đội.** Anh tạo một cảng mới tinh, rỗng. Rồi vào **Cấu hình Đội &gt; Thiết lập Báo cáo**, đổi cảng của một đội test sang cảng đó. Giao diện không cảnh báo, không hỏi lại. Chỉ một cú Lưu.

Anh quay lại trang Danh mục tàu. **Mọi ô Mục K.7 trống.** Bản xuất báo lỗi ngay.

Hai cánh cửa, một căn phòng, cùng một thi thể.

---

## VII. Kết án

Hung thủ không phải một người. **Hung thủ là sự im lặng.**

Một thao tác hợp lệ ở một màn hình, đổi cảng hoặc xóa thẻ tên, âm thầm làm đứt sợi dây nối giữa con tàu và thẻ tên. Không màn hình nào cảnh báo. Không ràng buộc nào ngăn lại. Và **thủ tục không có lớp phòng vệ nào** cho trường hợp đó.

Bằng chứng cuối cùng nằm ở một chỗ khác trong chính thủ tục. Ở nhánh `DAOBAC` có một dòng mà nhánh `HAIDANG` không có:

```
WHERE PK_TheTenTau IS NOT NULL
```

Ai đó từng biết, và đã tự vệ ở một nhánh. Nhánh còn lại bị bỏ quên.

Kẻ bị nghi oan thì đã rõ: Đội Mưa, Đội Gió, Đội Mây. Họ không có con tàu nào. Và cả mã nguồn thủ tục, vốn chưa bao giờ đổi.

---

## VIII. Những cánh cửa còn đóng

Vụ án chưa khép hoàn toàn. Còn những điều tôi chưa được phép kết luận:

- **Ai đổi cảng của Đội Sao, và khi nào?** Chưa có nhật ký thay đổi trước mặt. Số liệu chỉ cho thấy *chuyện gì đã xảy ra*, không cho biết *ai làm*.
- **Nạp sổ tàu lỗi giữa chừng có để lại tàu mồ côi không?** Thủ tục ghi sổ tàu trước, thẻ tên sau. Tôi chưa đọc phần xử lý lỗi.
- **Thủ tục nhập số dư có tạo thẻ tên không?** Tôi mới chỉ thấy nó ghi vào `SoDuTau`.
- **Nút “Đẩy cấu hình” ở cấp vùng** có thể đổi cảng của nhiều đội trong một lần bấm. Nếu đúng, một cú bấm có thể gây ra nhiều thi thể. Tôi chưa mở cánh cửa đó.
- **Bản sao của thủ tục** (gắn cờ tính năng) có cùng lỗi ở dòng kế bên. Chưa biết nơi nào đang chạy bản sao.
- **Máy chủ làm gì khi nhận `pK_TheTenTau = 0`?** Tôi suy ra nó tạo dòng thẻ tên mới, nhưng chưa đọc mã.

---

## IX. Bản án đề xuất

Chưa thi hành. Chưa sửa một dòng mã nào.

1. **Đặt lính gác ngay tại hiện trường.** Thêm `AND tt.PK_TheTenTau IS NOT NULL` vào đúng một lệnh `INSERT`. Kết quả đầu ra không đổi, vì con tàu không thẻ tên vốn đã bị loại ở phần chọn kết quả. Cái giá: **thi thể sẽ biến mất âm thầm**. Bản xuất chạy, nhưng thiếu tàu mà không ai biết.
2. **Chặn tận cửa sau**, ở phía máy chủ chứ không chỉ giao diện: cảnh báo khi đổi cảng làm tàu mất thẻ tên; chặn hoặc cảnh báo khi xóa thẻ tên đang được dùng. Việc này đổi hành vi nghiệp vụ, cần chủ sản phẩm quyết.
3. **Đưa Đội Sao về đúng bến.** Trả về Cảng Cũ, hoặc nạp thẻ tên cho Cảng Mới. Cần chủ dữ liệu đồng ý.

**Phép thử hồi quy:** tái hiện một trong hai cánh cửa trên đội test. Trước khi sửa phải lỗi. Sau khi sửa phải chạy xong và không có con tàu nào của đội test. Vùng đủ thẻ tên phải cho kết quả y hệt cũ.

---

## Ghi chú cuối hồ sơ

1. **Kẻ bị nghi đầu tiên hiếm khi là hung thủ.** Hai đội không cảng trông có tội nhất, nhưng họ không có tàu. Hãy đếm trước khi buộc tội.
2. **NULL không phải lúc nào cũng là dữ liệu hỏng.** Ở đây, NULL là hình dạng của một **thứ không còn ở đó**. Cột không sai. Phép nối đang hỏi nhầm chỗ.
3. **Con tàu không nhớ nó thuộc cảng nào.** Mọi chuyện nằm ở chỗ đó. Ai đổi bến của đội cũng làm các con tàu cũ mồ côi.
4. **Chốt chặn ở cửa trước không bảo vệ được căn nhà.** Giao diện chặn ô trống, nhưng không chặn được hai thao tác dẫn tới đúng kết quả đó.
5. **Hãy so hai nhánh của cùng một thủ tục.** Một nhánh đã tự vệ, nhánh kia thì không. Câu trả lời đôi khi nằm ngay trên cùng trang mã.

Còn hai đội khác trong Vùng Tây chưa có cảng, và các vùng khác chưa được quét. Truy vấn quét toàn bộ đã sẵn sàng.

Có thể ở đâu đó, ngay lúc này, một đội khác vừa đổi bến, và một thi thể khác đang chờ.

*Hồ sơ C-0001: nguyên nhân đã xác định, hai lối vào đã tái hiện. Bản án: chờ phê duyệt.*

---