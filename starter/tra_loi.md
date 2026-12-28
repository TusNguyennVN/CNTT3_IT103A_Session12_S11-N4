## 1. Bề rộng thẻ `.tour-card`

- 390 px (1 cột): 390 - 32 = 358px
- 768 px (2 cột): (768 - 32 - 16) / 2 = 360px
- 1024 px (4 cột): (1024 - 32 - 48) / 4 = 236px
- 1280 px (4 cột): (1280 - 32 - 48) / 4 = 300px

## 2. Đặt thử `flex-basis: 50%` ở 768 px

- Số thẻ mỗi dòng: 1 thẻ.
- Lý do: Hai thẻ đã chiếm 50% + 50% = 100% bề ngang, cộng thêm `column-gap: 16px` sẽ vượt quá khung chứa. Do có `flex-wrap: wrap`, thẻ thứ hai bị rớt xuống dòng