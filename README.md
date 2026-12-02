# Tower Defense Game

Trò chơi chiến thuật tower defense 2D viết bằng **Java và JavaFX**.

## Tính năng
- Nhiều màn chơi (level), mỗi màn có bản đồ và các đợt quái (wave) riêng.
- Nhiều loại trụ phòng thủ: Cannon, Air Defense, Mortar, Ice, Light.
- Nhiều loại quái: Monster, Assassin, Dragon.
- Menu chọn màn, hướng dẫn chơi, tạm dừng, màn thắng/thua.

## Công nghệ
- Java, JavaFX (giao diện FXML)
- Quái tìm đường động bằng thuật toán BFS trên bản đồ lưới, tự tính lại đường khi đặt hoặc xóa trụ.
- Vòng lặp game dùng JavaFX Timeline (logic và vẽ tách riêng).

## Chạy
Mở thư mục bằng IntelliJ IDEA, cấu hình JavaFX SDK, chạy lớp `Main`.
