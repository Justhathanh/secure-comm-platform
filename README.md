# Secure Communication Platform (TLS/mTLS)

## Giới thiệu
Secure Communication Platform là một giải pháp **truyền thông nội bộ bảo mật cao**, được phát triển bằng **Java 21** và xây dựng trên kiến trúc **microservice**.  
Hệ thống cho phép doanh nghiệp triển khai **chat** và **truyền file nội bộ** với mức độ bảo mật đạt chuẩn doanh nghiệp: **TLS 1.3**, **mutual TLS (mTLS)**, **certificate pinning**, và **OAuth2/JWT**.

## Điểm nổi bật
- **Bảo mật đầu cuối**: kết nối TLS 1.3, xác thực hai chiều bằng mTLS, certificate pinning chống MITM.
- **Xác thực & phân quyền**: OAuth2, JWT (RS256/ES256), RBAC theo role/scope.
- **Chat thời gian thực**: WebSocket (STOMP) hoặc gRPC streaming, lưu trữ và đồng bộ theo phòng.
- **Truyền file an toàn**: upload theo chunk, kiểm tra SHA-256, resume khi gián đoạn, lưu trữ MinIO/S3.
- **Hạ tầng mở rộng**: microservice tách biệt, dễ scale ngang với Redis pub/sub và PostgreSQL.
- **Vận hành chuyên nghiệp**: log, trace, metrics, dễ dàng tích hợp Prometheus, Grafana, ELK/Opensearch.

## Công nghệ sử dụng
- **Ngôn ngữ & build**: Java 21, Maven Daemon (mvnd).  
- **Framework**: Spring Boot 3.x, Spring Security, Spring Authorization Server, Spring Cloud Gateway.  
- **Giao thức**: TLS 1.3/mTLS, WebSocket STOMP, gRPC, REST/HTTP-2.  
- **Lưu trữ**: PostgreSQL, Redis, MinIO (S3).  
- **Bảo mật**: JCA/JCE, BouncyCastle (tùy chọn), JWK/JWKS.  
- **DevOps**: Docker Compose, Kubernetes, Prometheus, Grafana, Loki/ELK.

## Luồng hoạt động
1. **Cấp phát chứng chỉ**: CA nội bộ ký cho server và client.  
2. **Đăng nhập**: người dùng đăng nhập qua Auth Server, nhận JWT.  
3. **Kết nối an toàn**: client mở kênh mTLS tới Gateway, xác thực JWT + pinning SPKI.  
4. **Ủy quyền**: Gateway phân quyền theo scope/role, chuyển tiếp đến Chat Service hoặc File Service.  
5. **Chat & File**: dữ liệu truyền thời gian thực qua WebSocket/gRPC; file upload/download có checksum và resume.  
6. **Giám sát**: toàn bộ request đều được log/audit, phục vụ theo dõi và kiểm thử bảo mật.

## Cấu trúc dự án ( xem ttrong file structure.txt)

## Đối tượng sử dụng
- **Doanh nghiệp** cần một kênh giao tiếp và chia sẻ file nội bộ bảo mật.  
- **Tổ chức** yêu cầu quản lý chặt chẽ dữ liệu, ngăn chặn rủi ro rò rỉ thông tin.  
- **Đội kỹ thuật** cần một nền tảng sẵn sàng mở rộng, dễ tích hợp, dễ giám sát.

## Vì sao đáng tin cậy
- Sử dụng chuẩn **TLS 1.3** mới nhất, loại bỏ cipher yếu.  
- **mTLS + certificate pinning** đảm bảo chỉ client hợp lệ mới kết nối được.  
- **JWT/OAuth2** cung cấp cơ chế đăng nhập hiện đại, hỗ trợ SSO, dễ tích hợp với hệ thống sẵn có.  
- Thiết kế **microservice** giúp tách biệt, dễ dàng nâng cấp từng phần mà không ảnh hưởng toàn hệ thống.  

## Bắt đầu nhanh
```bash
# Build tất cả module
mvnd -T 1C -DskipTests package

# Chạy từng dịch vụ
mvnd -pl auth-server spring-boot:run
mvnd -pl gateway spring-boot:run
mvnd -pl chat-service spring-boot:run
mvnd -pl file-service spring-boot:run
mvnd -pl client-desktop -DskipTests javafx:run

