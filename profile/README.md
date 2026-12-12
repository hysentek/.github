<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hysentek/.github/main/assets/banner-dark.png">
  <img alt="HYSENTEK" src="https://raw.githubusercontent.com/hysentek/.github/main/assets/banner-light.png">
</picture>

<div align="center">

### The operating layer for the AI-native enterprise.

<sub>Est. 2026 · Vietnam · building in the open wherever we can</sub>

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bun](https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white)

</div>

---

## Mission

Make an organisation's intelligence **executable**.

We build the layer where people, software and AI agents operate as a single system —
fast enough to matter in a market that re-prices itself every quarter, disciplined
enough that the result can be defended line by line.

## Vision

A world where every company runs on agents it can actually trust.

Where a claim without a source does not ship, where no machine acts without a named
human behind it, and where results are *proven* rather than asserted. We are not
interested in demos that impress for a week. We are interested in systems that keep
working when nobody is watching.

## What we do

| Capability | In one line |
|:--|:--|
| **Frontier systems** | Agent infrastructure and orchestration for companies that intend to run on it, not experiment with it. |
| **Machine-readable brands** | We make a business legible to AI engines — measured, diagnosed, then fixed with auditable work. |
| **Real-world automation** | Automation that executes on the systems a business already runs on, with safety limits enforced in code. |
| **Product engineering** | End-to-end delivery: architecture, interface, infrastructure, and the boring parts that decide whether it survives. |
| **Design systems** | Identity and interface systems built to be used by a hundred people, not admired by ten. |

## How we operate

- **Evidence is the currency.** If it cannot be traced, cited and re-checked, it is not a result.
- **Human authority is architectural.** Approval gates are not process theatre — they are part of the system.
- **Small surfaces, serious depth.** Boring foundations, typed end to end, so ambition lives in the product and not in the plumbing.
- **Ship weekly, in public where we can.** Momentum compounds; so does trust.
- **Craft is strategy.** The last five percent is the part customers actually feel.

## Current work

**Cyber Security Center of Lạng Sơn Province** — a command platform for the provincial police (PA05): a shield of SOCs, online-fraud response (report intake → AI-assisted technique classification → campaigns → freeze requests), an entity graph, cyberspace monitoring and a 3×6 video wall. The current phase is a three-week MVP (walking skeleton first, full demo on 25/12/2026) built as a real core with simulated input data: sim → Kafka → normalize → PostgreSQL/PostGIS → api → wall, three-level authorisation (Keycloak + OpenFGA), an append-only audit trail for user actions, and an on-prem stack that runs air-gapped. Status: the platform runs end-to-end on a real Kafka/PostGIS stack, air-gapped — citizen report intake → AI-assisted classification → campaign → freeze request with the bank countdown on the wall, incident detection with MTTD/MTTC, a video wall with overview, incident, fraud-case, entity-graph and border-gate scenes, a commune-officer PWA that acknowledges alerts over WebSocket, on-prem OCR and OSINT, and a SOAR scaffold that fails closed when no live Wazuh endpoint is configured. 46 of 64 issues are merged; the contract preview is 18/12/2026 and the full demo 25/12/2026. External inputs still needed: a demo GPU, S3 keys for photo upload, the first PA05 working session, and a hypervisor for the SOC lab virtual machine.

**HousePlaner** — a "proposal package before the deposit" platform for Vietnamese
builders: a contractor captures the house on a tablet and, in minutes, hands the
homeowner a 3D block, floor plan with furnishing, a priced quotation, AI-labelled
facade renders, a Zalo microsite, a PDF offer and a VietQR deposit QR — all as an
idea proposal, not a permit or construction record. The pipeline (geometry compiler,
scene compilation to GLB, quotation ledger, cost governance, Zalo webview, VietQR
payments) runs end-to-end on a staging environment with evidence recorded per issue.
Current blockers are owner-supplied inputs (bank account for QR, image-model key,
LLM key), not engine work.

**Lang Son Travel Map** — a province-wide travel platform for Lạng Sơn (Vietnam): a
public destination catalogue (places, festivals, specialities, services, routes) served
as server-rendered pages (its Next.js front end now lives in a **separate repository**),
a booking layer for hotels/restaurants/coach operators with
server-authoritative pricing, and a Vietnamese-first admin console for the content,
data-quality and moderation work behind it. The production stack is a typed API
(Hono + Postgres/PostGIS) behind an edge worker, a React admin SPA, and a data pipeline
that keeps imported records verifiable against their sources. Recent work: an admin UX
audit and rebuild (navigation, list patterns, mobile, loading states, a ~60% cut in the
JavaScript of the heaviest screens, and one shared date/money/number formatter with the
locale fixed to Asia/Ho_Chi_Minh), an admin i18n pass over every screen and component,
operations tooling built into the console (data-quality board that deep-links into a
filtered list, import-run inspector, audit-log search, an operational-health panel and a
background job that releases expired inventory holds), booking correctness
(multi-night hotel pricing, timezone-aware coach cut-offs, cancellation audit trail),
AI trip planning that now honours the real departure province, and guard tests that keep
route permissions, error envelopes, OpenAPI docs and no-external-image policy explicit.
Catalogue payloads dropped ~90% via a card projection, and every image now lives in
self-hosted object storage. Latest: rejection reasons now travel end-to-end (record →
audit trail → customer email), the dashboard roll-up answers in ~0.15 s instead of ~1.4 s
while the two heaviest admin payloads shrank by ~90%, admin CORS no longer advertises
cross-origin reads on session endpoints, and a hand-off playbook with in-place editors
lets the content team close the remaining data gaps without a developer, plus a
command palette that searches bookings, places, services and customers in one request,
a data-health hub that scores every content type against a threshold, and server-side CSV
exports (BOM-safe, injection-guarded, ISO dates) for every admin dataset, including the
data-quality scoreboard itself. Latest: a full **admin UX audit closed** (10 findings — navigation,
mobile lists as cards, inline labels in Vietnamese, safer role/token screens with self-lockout
blocked), plus the operational layer to keep it honest: a **one-page on-call runbook**, a live
check for the public site (now deployed from its own repo), and a **34-check visual QA** across
17 admin pages in two viewports, with the map-tile origin added to a report-only CSP.

## Selected public work

| Repository | What it is |
|:--|:--|
| [`cf-agent-bus`](https://github.com/hysentek/cf-agent-bus) | Self-hosted message bus for AI agents on Cloudflare Workers, D1 and Durable Objects. |
| [`branding-kit`](https://github.com/hysentek/branding-kit) | Our identity as a versioned repository: logo lockups, palette, typography, guidelines, templates. |
| [`hysen-dsh-branding`](https://github.com/hysentek/hysen-dsh-branding) | White-label identity layer for the DeepSeek Harness web app. |

## Work with us

We take on a small number of engagements where the problem is genuinely hard and the
owner intends to ship. Open an issue or a discussion on any repository above — we answer
in the open.

---

## Tiếng Việt

### Sứ mệnh

Biến trí tuệ của một tổ chức thành thứ **có thể thực thi**.

Chúng tôi xây lớp hạ tầng nơi con người, phần mềm và AI agent vận hành như một hệ thống
duy nhất — đủ nhanh để theo kịp một thị trường định giá lại mỗi quý, và đủ kỷ luật để
từng kết quả có thể bảo vệ đến từng dòng.

### Tầm nhìn

Một thế giới nơi mọi doanh nghiệp chạy trên những agent đáng tin thật sự: không có phát
ngôn nào thiếu nguồn, không có hành động nào thiếu người chịu trách nhiệm, và kết quả được
**chứng minh** chứ không chỉ được tuyên bố.

### Công việc hiện tại

**Trung tâm An ninh mạng tỉnh Lạng Sơn** — nền tảng chỉ huy cho Công an tỉnh (PA05): lá chắn số (SOC of SOCs), chống lừa đảo trực tuyến (tiếp nhận tin báo → phân loại thủ đoạn bằng AI → chiến dịch → đề nghị tạm dừng), đồ thị đối tượng, không gian mạng và video wall 3×6. Giai đoạn hiện tại: MVP ba tuần (walking skeleton trước, demo đầy đủ 25/12/2026) theo nguyên tắc lõi thật, dữ liệu đầu vào mô phỏng: sim → Kafka → normalize → PostgreSQL/PostGIS → api → wall; phân quyền ba cấp (Keycloak + OpenFGA); audit không sửa được cho thao tác người dùng; hạ tầng tại chỗ chạy được air-gapped. Trạng thái: walking skeleton đã chạy trọn đường trên Kafka và PostGIS thật (10.000 tin báo mô phỏng, p95 ≈ 7 ms); đã merge 8 trên 23 issue của đợt 1; gate local thay GitHub Actions làm cổng chất lượng duy nhất.

**Lang Son Travel Map** — nền tảng du lịch cấp tỉnh cho Lạng Sơn: danh mục điểm đến,
lễ hội, đặc sản, dịch vụ và tuyến đường được render phía máy chủ (giao diện Next.js nay
nằm ở **repo riêng**); lớp đặt chỗ cho khách
sạn/nhà hàng/nhà xe với giá do máy chủ quyết định; và bảng quản trị tiếng Việt cho công
việc nội dung, chất lượng dữ liệu và kiểm duyệt. Gần đây: rà soát và làm lại UX quản trị
(điều hướng, mẫu danh sách, mobile, trạng thái tải, giảm ~60% JavaScript ở các màn nặng
nhất, và một bộ định dạng ngày/tiền/số dùng chung với múi giờ cố định Asia/Ho_Chi_Minh),
Việt hoá toàn bộ màn hình và component quản trị, bộ công cụ vận hành ngay trong console
(bảng chất lượng dữ liệu mở thẳng danh sách đã lọc, xem chi tiết lượt import, tra nhật ký
thao tác, khối sức khoẻ vận hành và job nền tự nhả tồn kho hết hạn), sửa đúng nghiệp vụ
đặt chỗ (giá phòng nhiều đêm, hạn chót chuyến xe theo múi giờ, có vết audit khi khách
huỷ), trợ lý lập lịch trình AI nay ghi đúng tỉnh xuất phát, cùng các test canh giữ ma trận
quyền, envelope lỗi, tài liệu OpenAPI và chính sách không dùng ảnh ngoài. Payload danh
mục giảm ~90% nhờ chế độ rút gọn, và toàn bộ ảnh đã được đưa về kho tự vận hành. Mới
nhất: lý do từ chối đơn nay đi trọn luồng (bản ghi → nhật ký thao tác → email khách), bảng
tổng quan trả lời trong ~0,15 giây thay vì ~1,4 giây trong khi hai payload quản trị nặng
nhất giảm ~90%, CORS của API không còn quảng cáo đọc chéo trên endpoint dùng phiên, và
một playbook bàn giao kèm công cụ sửa tại chỗ giúp đội nội dung tự đóng các lỗ hổng dữ
liệu còn lại mà không cần tới lập trình viên, cùng bảng lệnh tìm nhanh đơn/điểm/dịch vụ/khách
(chỉ một truy vấn), một trung tâm sức khoẻ dữ liệu chấm điểm từng loại nội dung theo ngưỡng, và xuất CSV phía
máy chủ (an toàn BOM, chặn CSV injection, ngày ISO) cho mọi bộ dữ liệu quản trị, kể cả chính bảng điểm
chất lượng dữ liệu. Mới nhất: **đợt rà soát UX quản trị đã đóng** (10 phát hiện — điều hướng, danh sách
trên điện thoại thành thẻ, nhãn tiếng Việt thay mã thô, màn vai trò/token an toàn hơn và chặn tự khoá
chính mình), cùng lớp vận hành giữ cho nó trung thực: **runbook trực ca một trang**, kiểm tự động trang
công khai (nay deploy từ repo riêng) và **QA trực quan 34 lượt kiểm** trên 17 trang quản trị với hai
kích thước màn hình, kèm CSP chỉ báo cho phép origin tile bản đồ.

### Cách chúng tôi làm

Bằng chứng là đồng tiền. Quyền quyết định của con người là một phần của kiến trúc, không
phải thủ tục. Nền móng đơn giản, chiều sâu nghiêm túc, và bàn giao mỗi tuần. Bộ nhận diện
thương hiệu nằm ở [`branding-kit`](https://github.com/hysentek/branding-kit).

<div align="center"><sub>HYSENTEK · Vietnam</sub></div>
