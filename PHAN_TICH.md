# Phân tích và thiết kế: thẻ thành viên Highlands

## 1\. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1 | ko nhập  | mỗi hóa đơn 1 dòng | lịch sử rỗng:chưa có hóa đơn nào |
| 2 | string | 
đã thêm hóa đơn :...

điểm mới :...

 | số tiền phải là số nguyê |
| 3 | string  | Có ..hóa đơn từ 60.000đ trở lên | Ngưỡng phải là số nguyên dương |
| 4 | khoong nhập | hóa đơn lớn nhất :.. | llịch sử rỗng:chưa có hóa đơn nào |
| 5 | ko nhập | cảm ơn quý khách | ko hợp lệ  ,vui lòng nhập số |

## 2\. Luồng chương trình

    in menu  
    nếu "1": hiện lịch sử  
    nếu "2": đọc số tiền -> add\_bill  
             hợp lệ: in "Đã thêm hóa đơn ... Điểm mới: total\_points.  
             ValueError: in Lỗi (lịch sử không đổi)  
    nếu "3": count\_menu:hỏi ngưỡng, sai thì in lỗi, đúng thì in count\_big  
    nếu "4": lịch sử rỗng thì in Chưa có hóa đơn nào.ngược lại in largest  
    nếu "5": in lời chào, dừng vòng lặp  
    ngược lại: in "Lựa chọn không hợp lệ, vui lòng nhập số ."

## 3\. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
| --- | --- | --- | --- |
| total\_points | bills rỗng thì trả 0 | bills\[0\] // 10000 + total\_points(bills\[1:\]) | Mỗi lần gọi bỏ đi 1 phần tử đầu, sau len(bills) lần thì rỗng |
| count\_big | bills rỗng thì trả 0 | 1 nếu bills\[0\] >= threshold, ngược lại 0) + count\_big(bills\[1:\], threshold | Mỗi lần gọi bỏ đi 1 phần tử đầu, sau len(bills) lần thì rỗng |
| largest | 
bills rỗng thì trả None

có 1 phần tử thì trả phần tử đó

 | So bills\[0\] với largest(bills\[1:\]), lấy số lớn hơn | List ngắn đi 1 phần tử mỗi lần, gặp 1 phần tử thì dừng  |

Chuỗi lời gọi của total\_points(\[45000, 120000, 59000\]):

## 4\. Hội viên có 5.000 hóa đơn

Nếu một hội viên có 5.000 hóa đơn thì các hàm đệ quy có thể gặp lỗi RecursionError

Vì:

Mỗi lần gọi đệ quy tạo thêm một tầng gọi hàm 

Khi xử lý 5.000 hóa đơn, chương trình có thể phải gọi hàm đệ quy 5.000 lần

Python có giới hạn độ sâu đệ quy, thông thường khoảng 1.000 tầngnên chương trình có thể bị dừng trước khi xử lý hết dữ liệu