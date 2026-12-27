# bizcity-fb-bridge

Binary Facebook cá nhân cho Cell zalo-hub (PHASE-017 của Open CRM). Cell gọi các binary này làm tiến trình con, qua JSON-RPC theo dòng trên stdin/stdout. Mã Cell không nằm ở đây.

| Binary | Nguồn | Việc |
|---|---|---|
| `fbchat-bridge-e2ee` | [fbchat-v2](https://github.com/m008v/fbchat-v2) `bridge-e2ee/`, ghim SHA, **không sửa** | Kết nối Messenger, nhận / gửi tin thường và E2EE |
| `fbchat-login` | `login/main.go` của repo này | Đăng nhập bằng email + mật khẩu (luồng Messenger Lite của mautrix-meta), trả cookie cho Cell |

## Dựng

```sh
docker build --output type=local,dest=dist .                              # Linux, cho image Cell
docker build --build-arg GOOS=windows --output type=local,dest=dist-win . # Windows, cho máy thử
```

## Giấy phép

- `fbchat-v2`: Apache-2.0. Phần `bridge/` của nó chép từ meta-messenger.js: AGPL-3.0.
- `mautrix-meta`: AGPL-3.0.
- Binary dựng ra liên kết với mã AGPL-3.0, nên repo này (kể cả `login/`) phát hành theo **AGPL-3.0** và để công khai (quyết định Q017-3, 2026-11-24). Cell zalo-hub chỉ chạy binary này như tiến trình con riêng, qua stdio.

## Luật dữ liệu

- Mật khẩu và mã 2FA chỉ nằm trong bộ nhớ của `fbchat-login`. Không ghi đĩa, không ghi log.
- Cookie và trạng thái thiết bị E2EE chỉ đi về tiến trình cha. Cell mã hoá chúng (`*.enc`).
- Chỉ dùng tài khoản phụ, chủ tài khoản tự đồng ý. API không chính thức: có thể bị checkpoint hoặc vỡ khi Facebook đổi.

<!-- opensilk:footer:start -->
---

## [KILL SAAS NOW](https://github.com/hoanganh8389/awesome-kill-saas)

**10 minutes. 90% done. If you want.**

Kill one SaaS. Own your business.

- **Own your customers** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Own your sales** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Own your numbers** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Own your technology** — [Open Backend](https://github.com/hoanganh8389/open-backend).

Start with 90% done. Aim for up to 90% fewer AI tokens.

Tools of the campaign: [Clone Everything](https://github.com/hoanganh8389/clone-everything) · [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) · [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) · [HTML to Anything](https://github.com/hoanganh8389/html-to-anything) · [AgentLess](https://github.com/hoanganh8389/agentless-skill).

**[Powered by Open Backend](https://github.com/hoanganh8389/open-backend).**

⭐ [Star Open Backend on GitHub](https://github.com/hoanganh8389/open-backend) · [Report an issue](https://github.com/hoanganh8389/bizcity-fb-bridge/issues) — Built in the open by the Open Backend maintainers.

## [Bỏ SaaS chỉ trong 10 phút](https://github.com/hoanganh8389/awesome-kill-saas)

**90% đã xong, nếu bạn muốn.**

Bỏ một SaaS. Làm chủ doanh nghiệp của bạn.

- **Sở hữu khách hàng** — [Open Cake](https://github.com/hoanganh8389/open-cake).
- **Sở hữu bán hàng** — [Open-Kiot](https://github.com/hoanganh8389/open-kiot) & [Open POS](https://github.com/hoanganh8389/open-pos).
- **Sở hữu số liệu** — [Open-Kế toán](https://github.com/hoanganh8389/open-ketoan).
- **Sở hữu công nghệ** — [Open Backend](https://github.com/hoanganh8389/open-backend).

Bắt đầu với 90% đã làm sẵn. Hướng tới giảm đến 90% token AI.

Công cụ của chiến dịch: [Clone Everything](https://github.com/hoanganh8389/clone-everything) · [Excel to Anything](https://github.com/hoanganh8389/excel-to-anything) · [Screenshot to Anything](https://github.com/hoanganh8389/screenshot-to-anything) · [HTML to Anything](https://github.com/hoanganh8389/html-to-anything) · [AgentLess](https://github.com/hoanganh8389/agentless-skill).

**[Powered by Open Backend](https://github.com/hoanganh8389/open-backend).**

⭐ [Star Open Backend trên GitHub](https://github.com/hoanganh8389/open-backend) · [Báo lỗi](https://github.com/hoanganh8389/bizcity-fb-bridge/issues) — Được xây dựng công khai bởi nhóm Open Backend.
<!-- opensilk:footer:end -->

<!-- opensilk:contact:start -->
**Contact · Liên hệ:** Johnny Chu (Chu Hoàng Anh)

📞 0931576886 · ✉️ [hoanganh.itm@gmail.com](mailto:hoanganh.itm@gmail.com) · [x.com/hlvchu](https://x.com/hlvchu) · [x.com/johnnychubiz](https://x.com/johnnychubiz) · [bizcity.vn](https://bizcity.vn)
<!-- opensilk:contact:end -->
