# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository: https://github.com/latp1102/HN-KS24-CNTT1_DevOps_DGNL

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Container `db` không khởi động được, báo `Error: Database is uninitialized and superuser password is not specified` (xem qua `docker compose -f junior/docker-compose.yml logs db` hoặc cảnh báo `POSTGRES_PASSWORD variable is not set` khi chạy `docker compose ... config`). | `junior/docker-compose.yml` dùng `${POSTGRES_PASSWORD}` cho `db` nhưng dùng `${DB_PASSWORD}` cho `app`, trong khi `junior/.env.example` chỉ khai báo `DB_PASSWORD` và chưa có `junior/.env`. | Đồng bộ biến môi trường mật khẩu của `db` thành `POSTGRES_PASSWORD: ${DB_PASSWORD}` trong `junior/docker-compose.yml` và copy `cp junior/.env.example junior/.env`. | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml config` (thấy `POSTGRES_PASSWORD` và `DB_PASSWORD` nhận đúng giá trị). |
| 2 | `app` không kết nối được CSDL, báo `UnknownHostException: postgres` / `Connection to postgres:5432 refused` rồi thoát (xem qua `docker compose -f junior/docker-compose.yml logs app`). | `junior/docker-compose.yml` cấu hình `DB_HOST: postgres` trong khi tên service database trong compose là `db`. | Đổi `DB_HOST: postgres` thành `DB_HOST: db` và bổ sung `DB_PORT: "5432"` trong `junior/docker-compose.yml`. | `docker compose -f junior/docker-compose.yml logs app` không còn lỗi kết nối DB; `/actuator/health` trả `"db":{"status":"UP"}`. |
| 3 | Lần chạy đầu tiên với volume trống (`km-db`), `app` khởi động trước khi PostgreSQL init xong nên lỗi `Connection refused` và phải restart. | `db` chưa có `healthcheck`; `app` dùng `depends_on: - db` nên chỉ đợi container `db` start chứ chưa đợi PostgreSQL sẵn sàng nhận kết nối. | Thêm `healthcheck` (`pg_isready`) cho `db`, thêm `healthcheck` (`wget` kiểm tra `/actuator/health`) cho `app`, và cấu hình `depends_on` dùng `condition: service_healthy`. | `docker compose -f junior/docker-compose.yml down -v && docker compose -f junior/docker-compose.yml up -d --build` và `docker compose -f junior/docker-compose.yml ps` (cả `db` và `app` đều `healthy`, `RestartCount=0`). |
| 4 | Container `proxy` thoát ngay (`Exit 1`), báo `nginx: [emerg] "server" directive is not allowed here in /etc/nginx/nginx.conf:1` (xem qua `docker compose -f junior/docker-compose.yml logs proxy`). | `junior/docker-compose.yml` mount `./nginx/default.conf` đè lên `/etc/nginx/nginx.conf` thay vì `/etc/nginx/conf.d/default.conf`, trong khi file chỉ chứa block `server {}`. | Sửa đường dẫn mount thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro`. | `docker compose -f junior/docker-compose.yml exec proxy nginx -t` báo `syntax is ok` và `test is successful`. |
| 5 | `proxy` báo `host not found in upstream "shop-app"` hoặc trả `502 Bad Gateway` khi gọi API qua cổng `8080` (xem qua `logs proxy` / `curl`). | `junior/nginx/default.conf` trỏ `proxy_pass http://shop-app:8080;` sai tên service (`app`), và `proxy` thiếu `depends_on` chờ `app` healthy. | Sửa `proxy_pass http://app:8080;` trong `junior/nginx/default.conf`, thêm `depends_on: app: condition: service_healthy` cho `proxy`, đưa cả 3 service vào mạng `shoplite-km-net`, chỉ mở cổng `8080:80` ở `proxy`, thêm `restart: unless-stopped` và giới hạn `mem_limit: 512m` cho `app`. | `curl -i http://localhost:8080/api/products` trả `200`; `curl -s http://localhost:8080/actuator/health` có `"status":"UP"` và `"db":{"status":"UP"}`. |

### Pipeline phát hành (release.yml): lỗi đã sửa

| # | Hiện tượng | Nguyên nhân | Cách sửa | Kiểm chứng |
|---|---|---|---|---|
| 1 | Push tag `release-*` (ví dụ `release-1`) nhưng workflow `Release image` không chạy. | `on.push` đang lọc `branches: ['release-*']` thay vì `tags: ['release-*']`. | Đổi trigger sang `on.push.tags: ['release-*']`. | `git tag release-1 && git push origin release-1` kích hoạt workflow trên GitHub Actions. |
| 2 | Bước `Test` lỗi phiên bản Java hoặc không tìm thấy `./gradlew`. | Workflow cài `java-version: '11'` trong khi `app/build.gradle` yêu cầu Java 17; đồng thời chạy `./gradlew test` ở thư mục gốc thay vì thư mục `app`. | Tách job `test` với `java-version: '17'` và `defaults.run.working-directory: app`, chạy `./gradlew test --no-daemon`. | Kiểm tra cục bộ `cd app && ./gradlew test --no-daemon` pass (`BUILD SUCCESSFUL`). |
| 3 | Bước `Build and push` thất bại không tìm thấy `Dockerfile` hoặc lỗi context. | `docker/build-push-action@v6` đặt `context: .` trong khi `Dockerfile` và mã nguồn Gradle nằm trong `app/`. | Sửa `context: ./app` và `file: ./app/Dockerfile`. | Build thử cục bộ từ `./app` thành công (`Image shoplite-km-app Built`). |
| 4 | Không đẩy được image lên GHCR (`permission_denied`) hoặc sai chữ hoa tên owner; thiếu ràng buộc chỉ push khi test xanh, thiếu tag `latest` và version theo tag. | Thiếu `permissions: packages: write`; `github.repository_owner` có thể không viết thường; thiếu `needs: test`; chỉ gắn 1 tag và chưa truyền `APP_VERSION` theo tên tag. | Thêm `permissions` (`contents: read`, `packages: write`), tách job `image` dùng `needs: test`, chuyển `github.repository_owner` sang chữ thường, gắn cả 2 tag `:${TAG}` và `:latest`, và tiêm `ARG APP_VERSION`/`ENV APP_VERSION` với `build-args: APP_VERSION=${TAG}` trong CI để không sửa `app/Dockerfile` của phần 4.2. | Kiểm chứng cục bộ build với `APP_VERSION=release-1` và chạy `docker run -e SPRING_PROFILES_ACTIVE=local`: `GET /api/version` trả `{"version":"release-1"}`. Kiểm tra tab Actions & Packages trên GitHub sau khi push tag. |

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Phân tích nguyên nhân `junior/docker-compose.yml` và `junior/nginx/default.conf` không khởi động được và bổ sung healthcheck, giới hạn RAM, restart policy. | AI chỉ ra 5 lỗi (lệch biến `POSTGRES_PASSWORD`/`DB_PASSWORD`, sai `DB_HOST`, thiếu `healthcheck` + `condition: service_healthy`, mount sai `/etc/nginx/nginx.conf`, sai upstream `shop-app`) và gợi ý dùng `wget` cho healthcheck `app` cùng `mem_limit: 512m` + `JAVA_TOOL_OPTIONS`. | **Giữ** toàn bộ phần sửa lỗi và `wget` healthcheck vì `eclipse-temurin:17-jre-alpine` không cài sẵn `curl` nhưng có sẵn BusyBox `wget`; **sửa** healthcheck `app` sang kiểm tra JSON `"status":"UP"` trên `127.0.0.1` để tránh vấn đề phân giải IPv6 `localhost`. |
| 2 | Sửa `.github/workflows/release.yml` để push tag `release-*` lên GHCR, chỉ đẩy khi test xanh, gắn `latest` và trả `/api/version` đúng tên tag mà không sửa `app/Dockerfile` (4.2). | AI đề xuất sửa `on.push.tags`, tách job `test` (`needs: test`), lowercase `github.repository_owner`, thêm `permissions: packages: write`. Ban đầu AI cân nhắc thêm `ARG APP_VERSION` vào `app/Dockerfile`, sau đó gợi ý nối `ARG/ENV` trong một step của `release.yml` trên runner CI. | **Bỏ** phương án sửa trực tiếp `app/Dockerfile` để giữ nguyên vẹn bài làm 4.1 và 4.2; **giữ** phương án nối `ARG APP_VERSION` / `ENV APP_VERSION` tạm trong bước CI của `release.yml` và đã kiểm chứng cục bộ `GET /api/version` trả đúng `{"version":"release-1"}`. |
