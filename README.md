# VLTK2 Bot - Võ Lâm Truyền Kỳ 2 (VNG)

<p align="center">
  <img src="GameBot_VLTK2-logo.png" width="600">
</p>


## Yêu cầu
- .NET 9 SDK: https://dotnet.microsoft.com/download/dotnet/9.0
- VLTK2 VNG client (process: game / vltk2client)

## Build
```
build_VLTK2.bat
```

## tessdata (OCR tọa độ/tên map)
Cần 2 file trong `libs\tessdata\`:
- `eng.traineddata` — đã có sẵn
- `vie.traineddata` — tải tại:
  https://github.com/tesseract-ocr/tessdata/raw/main/vie.traineddata

## ⚠️ HUD Coords — đã đối chiếu với ảnh gameplay bạn gửi

**Quan trọng: 3 ảnh bạn gửi là 3 client/server khác nhau** (màu HUD và bố cục panel
không giống nhau giữa ảnh 1/2/3). Vì vậy KHÔNG thể chốt 1 bộ tọa độ pixel chính xác
tuyệt đối cho mọi trường hợp như dòng bot VLTK1 trước đó. Tuy nhiên có 1 điểm chắc
chắn và đúng ở cả 3 ảnh: **HUD nằm ở góc trên (trái hoặc giữa), KHÔNG phải đáy màn
hình** như bản code cũ giả định (bản cũ để Y=712-752, sai hoàn toàn).

Số liệu dưới đây đo trực tiếp từ ảnh giống giao diện VNG chính thức nhất trong 3 ảnh
(cửa sổ "Nhân vật/Trang bị/Tin tức" + "Hành trang" màu xanh ngọc, client 640x480, quy
đổi về chuẩn 1024x768):

| Vùng        | X   | Y  | W   | H  | Mô tả                                          |
|-------------|-----|----|-----|----|--------------------------------------------------|
| HP bar      | 38  | 53 | 96  | 13 | Thanh **đỏ**, góc trên trái (Sinh Lực)          |
| MP bar      | 144 | 53 | 96  | 13 | Thanh **xanh dương thuần**, ngay sau HP (Nội Lực) |
| Thanh thứ 3 | 248 | 53 | 162 | 13 | Thanh **xanh lá**, sau MP — **chưa chắc là EXP**, có thể là Thể Lực/Sát Khí tùy server |
| Tọa độ/Map  | 780 | 0  | 180 | 16 | OCR cạnh minimap góc trên phải — **lệch nhiều theo server**, gần như chắc chắn phải Pick lại |

**Bắt buộc dùng nút Pick** để khoanh + lấy đúng màu từ chính client bạn đang chơi,
đặc biệt là thanh thứ 3 và vùng tọa độ/map — 2 vùng này biến động nhiều nhất giữa các
server theo 3 ảnh mẫu.

## Màu pixel VLTK2 (đo lại từ ảnh client VNG chính thức)
| Mục         | Điều kiện                                  | Ghi chú                          |
|-------------|---------------------------------------------|-----------------------------------|
| HP bar      | R>140, G<80, B<80 (đỏ)                     | Giống VLTK1                       |
| MP bar      | B>140, R<100, G<160 (xanh dương thuần)     | KHÔNG phải cyan như bản cũ ghi   |
| Thanh thứ 3 | G>120, R<130, B<110 (xanh lá)              | Chưa xác nhận đây có phải EXP thật không |
| Tên mob     | R>160,G<90,B<90 hoặc R>200,G>160,B<80       | Giữ nguyên, chưa có ảnh đối chiếu |
| Item drop   | Vàng+Trắng+Xanh lam (3 loại glow)           | Giữ nguyên, chưa có ảnh đối chiếu |

Ảnh 1 (450x338) và ảnh 3 (529x378) có màu/bố cục khác hẳn ảnh dùng để đo ở trên — nếu
server bạn chơi giống 1 trong 2 ảnh đó hơn, hãy chụp thêm ảnh rõ nét trực tiếp từ
client của bạn (giống cách đã làm với VLTK1) để được đo chính xác theo đúng server.

## Templates
```
build\Release\templates\
  mobs\   <- ảnh PNG mob VLTK2
  items\  <- icon item drop
  npcs\   <- ảnh NPC
```

## Skill hotkeys
1-6 = Skill trên thanh skill bar
F   = Nhặt đồ
F12 = Dừng record
