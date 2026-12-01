# Flipbook – Báo cáo Lịch sử Đảng (Nhóm 14)

Trang đọc báo cáo dạng lật trang, chạy hoàn toàn bằng file tĩnh và được triển khai bằng **Cloudflare Workers** (Static Assets).

## Cấu trúc

```
├── public/
│   ├── index.html       # Giao diện + logic flipbook
│   ├── page-flip.js     # Thư viện St.PageFlip
│   ├── _headers         # Cấu hình cache
│   └── pages/           # 49 ảnh trang (page-01.webp ... page-49.webp)
├── wrangler.jsonc       # Cấu hình Cloudflare Workers
├── package.json
└── README.md
```

## Chạy thử trên máy

```bash
npm install
npm run dev        # mở http://localhost:8787
```

## Triển khai thủ công

```bash
npx wrangler login
npm run deploy
```

## Cập nhật nội dung

- Thay/thêm ảnh trong `public/pages/` (đặt tên `page-01.webp`, `page-02.webp`, …).
- Nếu đổi số trang, sửa danh sách `PAGES` trong `public/index.html`.
- Commit và push lên nhánh `main`; Cloudflare sẽ tự triển khai lại.
