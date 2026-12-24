\# bề rộng, chiều cao của ba thẻ ở 390 px và 1280 px



|viewport|thẻ|bề rộng|chiều cao|
|-|-|-|-|
|390px|thẻ 1 `126 loài cá nước ngọt`|171 px|109.2 px|
|390px|thẻ 2 `2 lần cho cá ăn mỗi ngày`|171 px|109.2 px|
|390px|thẻ 3 `1 bể chạm tay`|358 px|86.8 px|
|1280px|thẻ 1 `126 loài cá nước ngọt`|405.3 px|86.8 px|
|1280px|thẻ 2 `2 lần cho cá ăn mỗi ngày`|405.3 px|86.8 px|
|1280px|thẻ 3 `1 bể chạm tay`|405.3 px|86.8 px|



\## hai thẻ cùng hàng cao bằng nhau mà không phải đặt `height` vì:



\-`.stats` là flex container có `flex-wrap: wrap` và giữ giá trị mặc định `align-items: stretch`. Trong flexbox, khi các flex item nằm trên cùng một dòng, `align-items: stretch` buộc mọi thẻ trên dòng đó giãn chiều cao bằng chiều cao của dòng, nên không cần đặt `height` thủ công.

