# Hướng dẫn Triển khai Bản Demo Có Database Thật (Neon + Render + Vercel)

Kiến trúc bản Demo Live Database (0đ, không cần thẻ Visa, nhiều người dùng điện thoại/máy tính truy cập cùng 1 dữ liệu thật):
- **Database thật:** PostgreSQL 16 trên **Neon.tech** (region Singapore) — tự động khởi tạo schema V1–V5 (11 bảng + Ghép kèo `match_posts` + 10 cụm sân Hà Nội).
- **Backend API:** `demo_backend/` (Node.js + Express + `pg` + JWT + Zod) trên **Render.com** (Free Web Service).
- **Frontend:** `frontend/` (React 19 + Vite 8) trên **Vercel** với `VITE_USE_MOCK_DB=false`.
- *(Bản Static SPA trên GitHub Pages vẫn hoạt động độc lập 24/7 không bị ảnh hưởng.)*

---

## Bước 1: Tạo PostgreSQL Database miễn phí trên Neon.tech (2 phút)
1. Truy cập **[neon.tech](https://neon.tech)** $\rightarrow$ đăng nhập bằng GitHub / Google.
2. Bấm **Create Project**:
   - **Project name:** `soccer-booker-demo`
   - **Region:** `Asia Pacific (Singapore) — aws-ap-southeast-1`
3. Sau khi tạo xong, bấm **Connect** $\rightarrow$ copy chuỗi **Connection string** có dạng:
   ```text
   postgresql://neondb_owner:xxxx@ep-xxxx.ap-southeast-1.aws.neon.tech/neondb?sslmode=require
   ```
   *(Lưu lại chuỗi này cho Bước 2.)*

---

## Bước 2: Deploy Backend (`demo_backend`) lên Render.com (3 phút)
1. Đẩy code mới nhất lên GitHub repo của bạn (`git push`).
2. Truy cập **[dashboard.render.com](https://dashboard.render.com)** $\rightarrow$ đăng nhập bằng GitHub.
3. Chọn **New +** $\rightarrow$ **Blueprint** (hoặc **Web Service**):
   - Nếu chọn **Blueprint**: chọn repo GitHub của bạn, Render tự đọc file `render.yaml` ở thư mục gốc và chỉ hỏi duy nhất biến **`DATABASE_URL`** $\rightarrow$ dán chuỗi Neon từ Bước 1 vào rồi bấm **Apply**.
   - Nếu chọn **Web Service** thủ công:
     - **Root Directory:** `demo_backend`
     - **Region:** `Singapore`
     - **Build Command:** `npm install`
     - **Start Command:** `npm run start:prod` *(lệnh này tự chạy `setupDb.js` để tạo bảng V1–V5 và seed dữ liệu ở lần đầu tiên, sau đó khởi động server)*
     - **Environment Variables:**
       - `DATABASE_URL` = *(chuỗi Neon ở Bước 1)*
       - `JWT_SECRET` = `soccer-booker-live-secret-2026`
       - `CORS_ORIGIN` = `*` *(hoặc điền đúng domain Vercel sau khi xong Bước 3)*
4. Đợi deploy xong (~2 phút), mở thử:
   `https://<ten-app-cua-ban>.onrender.com/api/v1/health`
   Thấy trả về `{"status":"UP","database":"PostgreSQL",...}` là thành công!

---

## Bước 3: Deploy Frontend (`frontend`) lên Vercel (2 phút)
1. Truy cập **[vercel.com](https://vercel.com)** $\rightarrow$ đăng nhập bằng GitHub $\rightarrow$ **Add New... $\rightarrow$ Project**.
2. Import repo GitHub của bạn và cấu hình:
   - **Root Directory:** bấm **Edit** $\rightarrow$ chọn `frontend`
   - **Framework Preset:** `Vite` (Vercel tự nhận)
   - **Environment Variables:** thêm đúng 2 biến sau:
     - `VITE_USE_MOCK_DB` = `false`
     - `VITE_API_BASE_URL` = `https://<ten-app-render-o-buoc-2>.onrender.com/api/v1`
3. Bấm **Deploy** (~1 phút). Vercel sẽ trả về link công khai dạng `https://soccer-booker-xxx.vercel.app`.

---

## Bước 4: Mời bạn bè vào test chung dữ liệu thật!
- Gửi link Vercel cho bạn bè mở trên điện thoại/máy tính.
- Mọi người có thể **tự Đăng ký tài khoản mới**, đặt sân, đăng bài **Ghép kèo**, bình luận nhận kèo — toàn bộ lưu thật vào Neon PostgreSQL và đồng bộ giữa tất cả các máy!
- **Lưu ý nhỏ khi thuyết trình:** Gói Free của Render sẽ tự ngủ sau 15 phút không có truy cập; trước khi demo bạn chỉ cần mở link `/api/v1/health` trước 1 phút để server thức dậy.
