# DAW Visualizer: nội dung cộng đồng

Preset (phong cách video, kiểu nốt) và tài nguyên (phông, ảnh nền) do cộng đồng đóng góp cho [DAW Visualizer](https://github.com/dawviz/dawviz). Ứng dụng đọc danh mục `index.json` ở đây (bản đã duyệt được chép về cùng địa chỉ với ứng dụng) và hiện trong thẻ **Thư viện**: duyệt, xem trước trên bài của bạn, cài. Mỗi tệp được kiểm mã SHA-256 trước khi dùng.

*English below.*

## Cấu trúc

```text
presets/scene/<slug>.json        phong cách video (cả khung)
presets/note-style/<slug>.json   kiểu nốt
assets/fonts/<slug>/             phông + meta.json (giấy phép SPDX)
assets/backgrounds/<slug>/       ảnh nền + meta.json
index.json                       danh mục sinh tự động (có băm), đừng sửa tay
revoked.json                     (tuỳ chọn) danh sách mục bị thu hồi
```

Lược đồ, quy tắc giấy phép và định dạng: [docs/COMMUNITY-CONTENT.md](https://github.com/dawviz/dawviz/blob/main/docs/COMMUNITY-CONTENT.md) trong repo chính.

## Có gì

Phông Noto (OFL-1.1) cho chữ Nhật, Trung giản thể, Trung phồn thể, Hàn, Ả Rập, Hebrew, Thái, Devanagari: danh sách và dung lượng ở [assets/README.md](assets/README.md).

## Đóng góp

1. Fork repo này, thêm tệp vào đúng thư mục. Tên tệp là slug `a-z0-9-`, preset có trường `license` (SPDX được phép: CC0-1.0, CC-BY-4.0, CC-BY-SA-4.0, MIT, Apache-2.0, OFL-1.1, BSD, ISC).
2. Kiểm trên máy (cần bản clone `dawviz/dawviz` đặt cạnh repo này và đã `npm ci`):
   ```sh
   node ../dawviz/scripts/community/build-index.mjs --root . --out index.json
   ```
   Lệnh này kiểm mọi preset bằng bộ kiểm của ứng dụng (lược đồ, biểu thức, ngân sách khung, giấy phép) rồi ghi lại `index.json`.
3. Commit có `Signed-off-by` (`git commit -s`, DCO) và mở pull request. CI chạy lại đúng bước trên.

Không dùng Git: gửi gói `.dawviz-preset.zip` (nút **Chia sẻ thành preset…** trong ứng dụng) qua [mẫu issue "Gửi preset"](https://github.com/dawviz/dawviz/issues/new?template=preset-submit.yml) ở repo chính.

## Giấy phép

Mỗi tệp mang giấy phép riêng của nó (trường `license` của preset, `meta.json` của tài nguyên). Không có giấy phép chung cho cả repo.

---

# DAW Visualizer: community content

Presets (video styles, note styles) and assets (fonts, backgrounds) contributed for [DAW Visualizer](https://github.com/dawviz/dawviz). The app reads `index.json` from here (the reviewed copy is served from the app's own address) and shows it in the **Library** tab. Every file's SHA-256 is checked before use.

To contribute: fork, add files in the right folder (slug names, an allowed SPDX `license`), run `node ../dawviz/scripts/community/build-index.mjs --root . --out index.json` with a clone of `dawviz/dawviz` next to this one, commit with `git commit -s` (DCO) and open a pull request. Without Git, send a `.dawviz-preset.zip` pack through the "Submit a preset" issue form in the main repo. Each file carries its own licence.
