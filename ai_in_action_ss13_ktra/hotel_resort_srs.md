# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## HỆ THỐNG QUẢN LÝ KHÁCH SẠN & RESORT (HOTEL & RESORT MANAGEMENT SYSTEM)

---

## MỤC LỤC
1. [Giới thiệu chung](#1-giới-thiệu-chung)
2. [Đối tượng sử dụng (Actors)](#2-đối-tượng-sử-dụng-actors)
3. [Phân hệ chức năng (Modules)](#3-phân-hệ-chức-năng-modules)
4. [Ma trận tương tác (Use Case Matrix Summary)](#4-ma-trận-tương-tác-use-case-matrix-summary)
5. [Danh sách User Stories](#5-danh-sách-user-stories-định-dạng-tiêu-chuẩn)
6. [Bảng Yêu cầu Chức năng (Functional Requirements - FR)](#6-bảng-yêu-cầu-chức-năng-functional-requirements---fr)
7. [Sơ đồ Use Case hệ thống](#7-sơ-đồ-use-case-hệ-thống)
8. [Thiết kế Sơ đồ Cơ sở Dữ liệu (Entity Relationship Diagram - ERD)](#8-thiết-kế-sơ-đồ-cơ-sở-dữ-liệu-entity-relationship-diagram---erd)
9. [Yêu cầu Phi chức năng (Non-Functional Requirements - NFR)](#9-yêu-cầu-phi-chức-năng-non-functional-requirements---nfr)

---

## 1. Giới thiệu chung

Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này nhằm xác định chi tiết phạm vi nghiệp vụ, luồng chức năng, sơ đồ phân tích kỹ thuật và các ràng buộc phi chức năng cho dự án **Hệ thống Quản lý Khách sạn & Resort**. 

Hệ thống được thiết kế để giải quyết bài toán tối ưu hóa vận hành cho các khách sạn độc lập cũng như khả năng quản trị tập trung cho các chuỗi resort đa chi nhánh. Hệ thống giúp kết nối các bộ phận vận hành (Lễ tân, Buồng phòng), khách lưu trú và ban giám đốc trên một nền tảng dữ liệu đồng nhất theo thời gian thực.

---

## 2. Đối tượng sử dụng (Actors)

Hệ thống tương tác trực tiếp với 5 nhóm người dùng (Actors) chính sau:

1. **Khách hàng (Guest / Customer):**
   - Người sử dụng dịch vụ lưu trú. 
   - Tương tác với hệ thống để tìm kiếm phòng trống, đặt phòng, đặt dịch vụ đi kèm, theo dõi hóa đơn và thực hiện thanh toán trực tuyến.
2. **Nhân viên Lễ tân (Receptionist):**
   - Người vận hành trực tiếp tại quầy của từng cơ sở.
   - Tương tác với hệ thống để tiếp nhận thông tin đặt phòng trực tiếp/qua điện thoại, thực hiện thủ tục Check-in/Check-out cho khách, cập nhật trạng thái phòng thực tế và ghi nhận các dịch vụ phát sinh.
3. **Quản lý Khách sạn (Hotel Manager):**
   - Người giám sát hoạt động kinh doanh và vận hành tại một cơ sở cụ thể.
   - Tương tác với hệ thống để thiết lập cấu hình phòng, giá phòng, giá dịch vụ tại cơ sở của mình, quản lý phân quyền nhân sự cấp dưới, và theo dõi các báo cáo doanh thu, hiệu suất phòng (occupancy rate).
4. **Bộ phận Buồng phòng (Housekeeping):**
   - Đội ngũ dọn dẹp vệ sinh và kiểm tra trang thiết bị vật tư của phòng.
   - Tương tác với hệ thống để cập nhật trạng thái phòng thời gian thực (Sạch/Bẩn/Đang dọn/Bảo trì), khai báo tiêu thụ minibar/vật phẩm tiêu hao, và báo cáo sự cố hư hỏng tài sản trong phòng thông qua ứng dụng di động/thiết bị cầm tay.
5. **Quản lý Chuỗi Resort (Resort Chain Manager):**
   - Ban điều hành cấp cao quản lý toàn bộ hệ thống gồm nhiều cơ sở/resort khác nhau trong chuỗi.
   - Tương tác với hệ thống để cấu hình các chính sách giá/khuyến mãi áp dụng toàn chuỗi, điều phối chéo nhân lực/tài nguyên giữa các chi nhánh, và xem các báo cáo tổng hợp, báo cáo phân tích hiệu suất kinh doanh (Consolidated Reports) của toàn chuỗi để đưa ra quyết định chiến lược.

---

## 3. Phân hệ chức năng (Modules)

Hệ thống được tổ chức thành 3 Modules cốt lõi để đảm bảo khả năng tách biệt trách nhiệm (Separation of Concerns) và tích hợp liền mạch:

### Phân hệ 1: Đặt phòng & Quản lý Buồng phòng (Booking & Room Management Module)
* **Mô tả ngắn:** Quản lý toàn bộ vòng đời của việc lưu trú từ khâu tìm kiếm thông tin, đặt phòng, phân bổ buồng phòng cho đến khi khách Check-in và Check-out. Module này đảm bảo thông tin về tình trạng phòng (Sẵn sàng, Đang dọn dẹp, Đang có khách, Bảo trì) luôn được cập nhật theo thời gian thực.
* **Các tính năng chính:**
  - Tra cứu phòng trống và đặt phòng trực tuyến (Booking portal).
  - Quản lý hồ sơ đặt phòng (Booking history, thông tin lưu trú).
  - Sơ đồ phòng trực quan (Room Grid/Calendar) phục vụ check-in/check-out nhanh chóng.
  - Cập nhật trạng thái buồng phòng tự động và thủ công.

### Phân hệ 2: Quản lý Dịch vụ & Tiện ích (Service & Amenities Management Module)
* **Mô tả ngắn:** Quản lý và cung cấp các dịch vụ gia tăng trong khuôn viên resort/khách sạn như Nhà hàng (F&B), Spa, Gym, Giặt là, dịch vụ đưa đón sân bay, hoặc thuê xe. Giúp tối ưu doanh thu phụ thu (ancillary revenue).
* **Các tính năng chính:**
  - Danh mục dịch vụ và bảng giá chi tiết.
  - Giao diện đặt dịch vụ/đồ ăn tại phòng (Room Service) dành cho khách hàng.
  - Ghi nhận sử dụng dịch vụ và tự động chuyển phí vào tài khoản phòng của khách (Charge to Room).

### Phân hệ 3: Thanh toán & Báo cáo (Billing & Analytical Reporting Module)
* **Mô tả ngắn:** Tổng hợp toàn bộ các chi phí của khách hàng (tiền phòng, tiền dịch vụ phụ thu, thuế, phí dịch vụ) thành hóa đơn tổng hợp khi thanh toán. Đồng thời cung cấp số liệu thống kê trực quan phục vụ cho công tác quản trị cấp cơ sở và cấp chuỗi hệ thống.
* **Các tính năng chính:**
  - Tổng hợp hóa đơn tự động (Folio/Invoice Management).
  - Tích hợp các cổng thanh toán trực tuyến (Thẻ tín dụng, QR Code, Ví điện tử) và thanh toán tiền mặt.
  - Hệ thống báo cáo tài chính (Doanh thu theo ngày/tháng/năm, doanh thu theo dịch vụ).
  - Báo cáo phân tích vận hành và so sánh hiệu suất chéo giữa các resort trong chuỗi.

---

## 4. Ma trận tương tác (Use Case Matrix Summary)

| Modules \ Actors | Khách hàng (Guest) | Nhân viên Lễ tân (Receptionist) | Quản lý Khách sạn (Hotel Manager) | Bộ phận Buồng phòng (Housekeeping) | Quản lý Chuỗi Resort (Resort Chain Manager) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Module 1: Đặt phòng & Quản lý Buồng phòng** | ✔️ (Tìm phòng, đặt phòng) | ✔️ (Check-in/out, xếp phòng) | ✔️ (Cấu hình phòng tại cơ sở) | ✔️ (Cập nhật trạng thái dọn dẹp) | ✔️ (Cấu hình chính sách chung) |
| **Module 2: Quản lý Dịch vụ & Tiện ích** | ✔️ (Yêu cầu/Đặt dịch vụ) | ✔️ (Cập nhật dịch vụ phát sinh) | ✔️ (Cấu hình dịch vụ cơ sở) | ✔️ (Ghi nhận Minibar/Giặt là) | ✔️ (Quản lý danh mục dùng chung) |
| **Module 3: Thanh toán & Báo cáo** | ✔️ (Thanh toán hóa đơn) | ✔️ (Lập và in hóa đơn) | ✔️ (Xem báo cáo tại cơ sở) | ❌ | ✔️ (Xem báo cáo toàn chuỗi resort) |

---

## 5. Danh sách User Stories (Định dạng tiêu chuẩn)

Dưới đây là các User Stories đại diện cho các nghiệp vụ chính trong từng Module, được viết theo định dạng standard: **"Là [actor], tôi muốn [hành động], để [mục đích]"**.

### Module 1: Phân hệ Đặt phòng & Quản lý Buồng phòng

1. **Khách hàng đặt phòng trực tuyến:**
   - *User Story:* **Là** Khách hàng, **tôi muốn** tìm kiếm phòng trống theo ngày nhận/trả phòng và thực hiện đặt phòng trực tuyến, **để** tôi có thể chủ động lên kế hoạch chuyến đi và đảm bảo có phòng lưu trú khi đến resort.
2. **Lễ tân thực hiện Check-in:**
   - *User Story:* **Là** Nhân viên Lễ tân, **tôi muốn** tìm nhanh thông tin khách hàng bằng mã đặt phòng (Booking ID) và thực hiện check-in xếp phòng cho khách, **để** giảm thiểu thời gian chờ đợi làm thủ tục tại quầy.
3. **Lễ tân xử lý đổi phòng:**
   - *User Story:* **Là** Nhân viên Lễ tân, **tôi muốn** dễ dàng thực hiện thay đổi số phòng (đổi phòng) cho khách hàng trên sơ đồ phòng trực quan, **để** xử lý nhanh chóng các yêu cầu phát sinh của khách.
4. **Housekeeping cập nhật dọn phòng:**
   - *User Story:* **Là** Nhân viên Buồng phòng, **tôi muốn** cập nhật trạng thái phòng từ "Bẩn" (Dirty) sang "Sạch" (Clean/Ready) trên ứng dụng di động ngay khi dọn xong, **để** Lễ tân biết phòng đã sẵn sàng bàn giao cho khách tiếp theo.
5. **Quản lý cấu hình phòng:**
   - *User Story:* **Là** Quản lý Khách sạn, **tôi muốn** cấu hình sơ đồ phòng, phân loại phòng (Deluxe, Suite,...) và cài đặt giá phòng cơ sở, **để** hệ thống phản ánh đúng hiện trạng và áp dụng giá chuẩn cho các kênh đặt phòng.

### Module 2: Phân hệ Quản lý Dịch vụ & Tiện ích

6. **Khách hàng đặt dịch vụ tiện ích:**
   - *User Story:* **Là** Khách hàng, **tôi muốn** duyệt menu đồ ăn phòng (Room Service) hoặc dịch vụ Spa trên điện thoại và gửi yêu cầu đặt dịch vụ, **để** tôi có thể trải nghiệm các dịch vụ một cách tiện lợi và riêng tư nhất.
7. **Housekeeping ghi nhận dịch vụ phát sinh:**
   - *User Story:* **Là** Nhân viên Buồng phòng, **tôi muốn** quét mã QR phòng và khai báo số lượng nước uống khách đã tiêu thụ từ Minibar, **để** hệ thống tự động ghi nhận phí dịch vụ và cộng dồn vào hóa đơn thanh toán của phòng.
8. **Lễ tân cập nhật dịch vụ ngoài:**
   - *User Story:* **Là** Nhân viên Lễ tân, **tôi muốn** ghi nhận chi phí sử dụng dịch vụ ngoài (như thuê xe máy, giặt là nhanh) của khách vào tài khoản phòng tương ứng, **để** tránh thất thoát doanh thu dịch vụ khi khách check-out.
9. **Quản lý thiết lập danh mục dịch vụ:**
   - *User Story:* **Là** Quản lý Khách sạn, **tôi muốn** thêm mới dịch vụ, thiết lập bảng giá dịch vụ và khung giờ hoạt động trên hệ thống, **để** nhân viên vận hành và khách hàng luôn có thông tin dịch vụ mới nhất.

### Module 3: Phân hệ Thanh toán & Báo cáo

10. **Khách hàng tự thanh toán hóa đơn:**
    - *User Story:* **Là** Khách hàng, **tôi muốn** xem trước bảng kê hóa đơn chi tiết qua ứng dụng và thanh toán bằng hình thức chuyển khoản/quét QR Code, **để** tôi có thể chủ động check-out nhanh chóng mà không cần xếp hàng.
11. **Lễ tân lập hóa đơn tổng hợp:**
    - *User Story:* **Là** Nhân viên Lễ tân, **tôi muốn** xuất hóa đơn nháp tổng hợp toàn bộ tiền phòng và các phí dịch vụ đi kèm trong suốt kỳ lưu trú, **để** khách đối chiếu thông tin trước khi thực hiện giao dịch thanh toán cuối cùng.
12. **Quản lý xem báo cáo doanh thu cơ sở:**
    - *User Story:* **Là** Quản lý Khách sạn, **tôi muốn** truy xuất báo cáo doanh thu và công suất phòng của resort mình phụ trách theo tuần/tháng/năm, **để** tôi đánh giá được hiệu quả kinh doanh và đề xuất điều chỉnh giá phòng phù hợp.
13. **Quản lý chuỗi xem báo cáo hợp nhất:**
    - *User Story:* **Là** Quản lý Chuỗi Resort, **tôi muốn** xem báo cáo doanh thu hợp nhất và so sánh hiệu suất (RevPAR, Occupancy Rate) giữa các resort trong chuỗi, **để** có cái nhìn toàn diện phục vụ việc lập chiến lược kinh doanh toàn chuỗi.

---

## 6. Bảng Yêu cầu Chức năng (Functional Requirements - FR)

Dưới đây là bảng chuyển đổi từ User Stories sang các Yêu cầu Chức năng chi tiết của hệ thống kèm theo mức độ ưu tiên triển khai:

| Mã số (ID) | Tên chức năng / Yêu cầu | Mô tả chi tiết chức năng | Độ ưu tiên | Liên kết User Story |
| :--- | :--- | :--- | :---: | :---: |
| **FR-01** | Tìm kiếm phòng trống | Hệ thống cho phép tìm kiếm phòng trống theo thời gian nhận/trả phòng, sức chứa (số khách) và các chi nhánh resort cụ thể. | **High** | US-01 |
| **FR-02** | Đặt phòng trực tuyến | Hệ thống cho phép khách hàng nhập thông tin, chọn phòng, áp dụng mã giảm giá và tạo yêu cầu đặt phòng (Booking). | **High** | US-01 |
| **FR-03** | Quy trình Check-in nhanh | Hệ thống cho phép Lễ tân tìm kiếm đặt phòng qua mã đặt phòng/QR code và thực hiện Check-in nhanh, tự động đổi trạng thái phòng sang "Occupied". | **High** | US-02 |
| **FR-04** | Xếp phòng & Đổi phòng trực quan | Hệ thống cung cấp giao diện sơ đồ phòng (Room Grid) dạng kéo thả để Lễ tân xếp phòng hoặc đổi phòng khi khách yêu cầu. | **Medium** | US-03 |
| **FR-05** | Cập nhật tình trạng buồng phòng | Ứng dụng di động cho phép nhân viên buồng phòng cập nhật trạng thái phòng theo thời gian thực (Sạch, Bẩn, Đang dọn, Bảo trì). | **High** | US-04 |
| **FR-06** | Cấu hình sơ đồ và loại phòng | Hệ thống cho phép Quản lý cơ sở thêm mới/sửa thông tin phòng, phân nhóm loại phòng và gán giá phòng mặc định. | **High** | US-05 |
| **FR-07** | Đặt dịch vụ trực tuyến (Room Service) | Hệ thống cung cấp giao diện xem menu và đặt dịch vụ (ăn uống tại phòng, spa, tour...) cho Khách hàng qua ứng dụng. | **Medium** | US-06 |
| **FR-08** | Ghi nhận chi tiêu Minibar tại phòng | Nhân viên dọn phòng có thể nhập trực tiếp số lượng nước uống/đồ dùng minibar tiêu thụ của khách qua ứng dụng để ghi nhận chi phí vào phòng. | **High** | US-07 |
| **FR-09** | Ghi nhận phí dịch vụ phát sinh tại quầy | Hệ thống cho phép Lễ tân nhập các chi phí dịch vụ bên ngoài phát sinh vào tài khoản phòng khách lưu trú. | **High** | US-08 |
| **FR-10** | Quản lý danh mục & giá dịch vụ | Quản lý Khách sạn / Quản lý Chuỗi có thể thêm, sửa đổi giá và trạng thái phục vụ của danh mục dịch vụ tiện ích. | **Medium** | US-09 |
| **FR-11** | Lập hóa đơn tự động (Invoice Folio) | Hệ thống tự động tính toán tổng hợp tiền phòng và các phí dịch vụ phụ thu phát sinh theo thời gian lưu trú để xuất hóa đơn. | **High** | US-11 |
| **FR-12** | Thanh toán trực tuyến tích hợp | Tích hợp cổng thanh toán để khách hàng thanh toán qua ngân hàng (VietQR, thẻ nội địa/quốc tế, ví điện tử) trực tiếp trên thiết bị của họ. | **High** | US-10 |
| **FR-13** | Báo cáo doanh thu & vận hành cơ sở | Hệ thống cung cấp báo cáo trực quan cho Quản lý cơ sở về doanh thu, công suất phòng (Occupancy Rate) và chỉ số hiệu suất phòng (RevPAR). | **High** | US-12 |
| **FR-14** | Báo cáo doanh thu chuỗi hợp nhất | Cung cấp dashboard tổng quan cho Quản lý Chuỗi Resort để xem doanh thu hợp nhất toàn hệ thống, so sánh hiệu suất kinh doanh giữa các cơ sở. | **Medium** | US-13 |

---

## 7. Sơ đồ Use Case hệ thống

### 7.1 Cấu trúc phân cấp vai trò (Actor Generalization)

Trong hệ thống quản lý chuỗi khách sạn và resort, các quyền hạn vận hành và quản lý được thiết kế theo mô hình kế thừa (Generalization) để tối giản luồng phân quyền:
- **Nhân viên Lễ tân (Receptionist)** là nhóm vận hành nghiệp vụ cơ sở.
- **Quản lý Khách sạn (Hotel Manager)** kế thừa toàn bộ quyền hạn của **Nhân viên Lễ tân** và bổ sung thêm các quyền quản lý/thiết lập tại cơ sở cụ thể.
- **Quản lý Chuỗi Resort (Resort Chain Manager)** kế thừa toàn bộ quyền hạn của **Quản lý Khách sạn** và bổ sung quyền cấu hình chính sách toàn chuỗi, tổng hợp báo cáo hợp nhất đa cơ sở.
- **Khách hàng (Guest / Customer)** và **Bộ phận Buồng phòng (Housekeeping)** là các nhóm Actor độc lập với các chức năng chuyên biệt.

### 7.2 Sơ đồ Use Case trực quan

Dưới đây là sơ đồ Use Case sử dụng cú pháp vẽ flowchart chuẩn của Mermaid. Mối quan hệ kế thừa (Generalization) giữa các Actor được biểu diễn bằng nét đứt kèm nhãn chỉ hướng `-.->|Kế thừa|` để tương thích tốt với mọi bộ parser render sơ đồ:

```mermaid
graph LR
    %% Định nghĩa Actor với tên gọi chuẩn xác
    Guest["Khách hàng (Guest / Customer)"]
    Housekeeping["Bộ phận Buồng phòng (Housekeeping)"]
    Receptionist["Nhân viên Lễ tân (Receptionist)"]
    Manager["Quản lý Khách sạn (Hotel Manager)"]
    ChainManager["Quản lý Chuỗi Resort (Resort Chain Manager)"]

    %% Mối quan hệ kế thừa (Generalization) giữa các Actor sử dụng cú pháp nét đứt chuẩn
    Manager -.->|Kế thừa| Receptionist
    ChainManager -.->|Kế thừa| Manager

    %% Phân hệ Đặt phòng & Buồng phòng
    subgraph Boundary_Booking ["Phân hệ Đặt phòng & Buồng phòng"]
        UC01(["FR-01: Tìm phòng trống"])
        UC02(["FR-02: Đặt phòng trực tuyến"])
        UC03(["FR-03: Check-in nhanh"])
        UC04(["FR-04: Xếp & Đổi phòng"])
        UC05(["FR-05: Cập nhật trạng thái buồng phòng"])
        UC06(["FR-06: Cấu hình phòng & giá"])
    end

    %% Phân hệ Dịch vụ & Tiện ích
    subgraph Boundary_Service ["Phân hệ Dịch vụ & Tiện ích"]
        UC07(["FR-07: Đặt Room Service"])
        UC08(["FR-08: Ghi nhận Minibar"])
        UC09(["FR-09: Ghi nhận dịch vụ tại quầy"])
        UC10(["FR-10: Quản lý giá dịch vụ"])
    end

    %% Phân hệ Thanh toán & Báo cáo
    subgraph Boundary_Billing ["Phân hệ Thanh toán & Báo cáo"]
        UC11(["FR-11: Lập hóa đơn tự động"])
        UC12(["FR-12: Thanh toán trực tuyến"])
        UC13(["FR-13: Báo cáo vận hành cơ sở"])
        UC14(["FR-14: Báo cáo hợp nhất toàn chuỗi"])
    end

    %% Tương tác trực tiếp của Khách hàng
    Guest --- UC01
    Guest --- UC02
    Guest --- UC07
    Guest --- UC12

    %% Tương tác trực tiếp của Nhân viên Lễ tân (được Manager & ChainManager kế thừa)
    Receptionist --- UC01
    Receptionist --- UC03
    Receptionist --- UC04
    Receptionist --- UC09
    Receptionist --- UC11

    %% Tương tác trực tiếp của Bộ phận Buồng phòng
    Housekeeping --- UC05
    Housekeeping --- UC08

    %% Tương tác trực tiếp bổ sung của Quản lý Khách sạn (được ChainManager kế thừa)
    Manager --- UC06
    Manager --- UC10
    Manager --- UC13

    %% Tương tác trực tiếp bổ sung của Quản lý Chuỗi Resort
    ChainManager --- UC14

    %% Định dạng CSS trực quan cho sơ đồ
    style Guest fill:#f9f,stroke:#333,stroke-width:2px
    style Housekeeping fill:#ffb,stroke:#333,stroke-width:2px
    style Receptionist fill:#bbf,stroke:#333,stroke-width:2px
    style Manager fill:#bfb,stroke:#333,stroke-width:2px
    style ChainManager fill:#fbb,stroke:#333,stroke-width:2px
```

---

## 8. Thiết kế Sơ đồ Cơ sở Dữ liệu (Entity Relationship Diagram - ERD)

### 8.1 Danh sách Thực thể (Entities) & Thuộc tính (Attributes)

1. **RESORT (Chi nhánh Resort)**: Lưu trữ thông tin các chi nhánh trong chuỗi.
2. **ROOM_TYPE (Loại phòng)**: Định nghĩa loại phòng (Suite, Deluxe...) và giá phòng cơ sở.
3. **ROOM (Phòng)**: Chi tiết từng phòng thuộc chi nhánh nào, trạng thái vệ sinh hiện tại.
4. **GUEST (Khách hàng)**: Hồ sơ khách lưu trú.
5. **BOOKING (Đơn đặt phòng)**: Ghi nhận thông tin đặt phòng tổng quát, ngày check-in/out dự kiến.
6. **BOOKING_DETAIL (Chi tiết đặt phòng)**: Bảng trung gian giải quyết quan hệ Nhiều-Nhiều (N-N) giữa Booking và Room (Một booking có thể đặt nhiều phòng và một phòng có thể có nhiều booking theo thời gian). Lưu giá thực tế tại thời điểm đặt.
7. **SERVICE (Danh mục dịch vụ)**: Các dịch vụ tiện ích như Spa, Nhà hàng, Minibar...
8. **SERVICE_USAGE (Chi tiết sử dụng dịch vụ)**: Ghi nhận lịch sử sử dụng dịch vụ hoặc minibar thực tế của khách tại phòng để tính phí.
9. **INVOICE (Hóa đơn)**: Thanh toán cuối cùng khi khách check-out, liên kết 1-1 với Booking.

### 8.2 Sơ đồ ERD trực quan

```mermaid
erDiagram
    RESORT {
        int ResortID PK
        string Name
        string Address
        string Phone
    }
    ROOM_TYPE {
        int RoomTypeID PK
        string Name
        string Description
        float BasePrice
    }
    ROOM {
        int RoomID PK
        string RoomNumber
        int ResortID FK
        int RoomTypeID FK
        string Status "Sạch/Bẩn/Đang dọn/Bảo trì"
    }
    GUEST {
        int GuestID PK
        string FullName
        string Email
        string Phone
        string IdentityNumber "CMND/CCCD/Passport"
    }
    BOOKING {
        int BookingID PK
        int GuestID FK
        int ResortID FK
        datetime BookingDate
        datetime CheckInDate
        datetime CheckOutDate
        string Status "Pending/Confirmed/CheckedIn/CheckedOut"
    }
    BOOKING_DETAIL {
        int BookingDetailID PK
        int BookingID FK
        int RoomID FK
        float ActualPrice
    }
    SERVICE {
        int ServiceID PK
        string Name
        float Price
        string Description
    }
    SERVICE_USAGE {
        int ServiceUsageID PK
        int BookingID FK
        int RoomID FK
        int ServiceID FK
        int Quantity
        datetime UsageDate
        string RecordedBy "Nhân viên thực hiện"
    }
    INVOICE {
        int InvoiceID PK
        int BookingID FK "Quan hệ 1-1"
        string InvoiceNumber
        datetime IssueDate
        float TotalRoomCharge
        float TotalServiceCharge
        float Tax
        float Discount
        float TotalAmount
        string PaymentStatus "Paid/Unpaid"
        string PaymentMethod "Cash/Card/Transfer"
    }

    %% Thiết lập mối quan hệ giữa các bảng
    RESORT ||--o{ ROOM : "chứa"
    ROOM_TYPE ||--o{ ROOM : "định hình loại phòng"
    GUEST ||--o{ BOOKING : "thực hiện đặt"
    RESORT ||--o{ BOOKING : "tiếp nhận đặt phòng tại cơ sở"
    BOOKING ||--o{ BOOKING_DETAIL : "gồm"
    ROOM ||--o{ BOOKING_DETAIL : "được đăng ký trong"
    BOOKING ||--o{ SERVICE_USAGE : "sử dụng"
    ROOM ||--o{ SERVICE_USAGE : "được cung cấp tại"
    SERVICE ||--o{ SERVICE_USAGE : "bao gồm"
    BOOKING ||--|| INVOICE : "tạo ra hóa đơn (1-1)"
```

---

## 9. Yêu cầu Phi chức năng (Non-Functional Requirements - NFR)

### 9.1 Tính Bảo mật (Security)
* **Mã hóa dữ liệu**:
  - Mã hóa dữ liệu truyền tải (Data-in-Transit) sử dụng giao thức HTTPS với chứng chỉ SSL/TLS 1.3.
  - Mã hóa dữ liệu lưu trữ (Data-at-Rest) đối với các thông tin nhạy cảm của khách hàng (CMND/CCCD, Passport, thông tin thẻ thanh toán) bằng thuật toán mã hóa mạnh AES-256.
* **Phân quyền truy cập (Role-Based Access Control - RBAC)**:
  - Phân quyền nghiêm ngặt theo vai trò: Nhân viên Lễ tân và Buồng phòng chỉ được quyền thao tác dữ liệu thuộc phạm vi cơ sở mình làm việc.
  - Quản lý Khách sạn chỉ xem báo cáo và cấu hình dữ liệu tại cơ sở quản lý. Quản lý Chuỗi có toàn quyền đọc báo cáo đa cơ sở nhưng giới hạn quyền can thiệp sâu vào các giao dịch thanh toán cụ thể của từng phòng.
  - Xác thực đa yếu tố (MFA) bắt buộc đối với tài khoản Quản lý Khách sạn và Quản lý Chuỗi.
* **Nhật ký hệ thống (Audit Trail)**:
  - Ghi log tự động tất cả các hành động nhạy cảm: Tạo/Hủy đặt phòng, Check-in/Check-out, chỉnh sửa hóa đơn thanh toán, thay đổi biểu giá dịch vụ. Log bao gồm ID người thực hiện, địa chỉ IP, mốc thời gian và nội dung thay đổi, không cho phép xóa/sửa dữ liệu log này.

### 9.2 Hiệu năng hệ thống (Performance)
* **Thời gian phản hồi (Response Time)**:
  - Các thao tác thông thường tại quầy (Tìm kiếm phòng trống, xem sơ đồ phòng trực quan, cập nhật trạng thái dọn dẹp) phải có thời gian phản hồi dưới **1.5 giây**.
  - Giao dịch thanh toán trực tuyến xử lý và phản hồi trạng thái trong vòng dưới **3 giây**.
* **Khả năng chịu tải (Concurrency)**:
  - Hệ thống phải đáp ứng đồng thời tối thiểu **500 nhân viên nội bộ** thao tác quản lý (Lễ tân, Buồng phòng, Quản lý) tại các chi nhánh mà không bị trễ/nghẽn.
  - Portal đặt phòng trực tuyến của khách hàng có khả năng phục vụ tối thiểu **5,000 lượt truy cập đồng thời** tại cùng một thời điểm (đặc biệt trong các mùa du lịch cao điểm).
* **Tối ưu hóa cơ sở dữ liệu**:
  - Thiết lập Index đầy đủ cho các cột thường xuyên tìm kiếm như `BookingDate`, `CheckInDate`, `CheckOutDate`, `Phone`, `IdentityNumber`. Các câu lệnh truy vấn tìm phòng trống phải hoàn tất dưới **500ms**.

### 9.3 Khả năng mở rộng cho chuỗi resort (Scalability & Multi-Branch)
* **Kiến trúc Multi-Tenant / Multi-Branch Isolation**:
  - Cơ sở dữ liệu được thiết kế hỗ trợ cô lập logic dữ liệu theo từng chi nhánh (`ResortID`), cho phép dễ dàng cấu hình và kích hoạt một chi nhánh resort mới trong vòng vài phút mà không cần thay đổi kiến trúc code hoặc cấu trúc database.
  - Sử dụng chiến lược Database Sharding hoặc Read Replicas: Dữ liệu của từng resort lớn có thể được phân vùng lưu trữ riêng để tránh nghẽn cổ chai dữ liệu khi tổng số lượng chi nhánh tăng lên.
* **Triển khai Cloud & Auto-Scaling**:
  - Hệ thống được triển khai trên nền tảng Cloud (như AWS, Azure hoặc GCP) sử dụng các Container (Docker/Kubernetes).
  - Cấu hình Auto-Scaling tự động tăng/giảm số lượng Web/API Nodes dựa trên mức độ sử dụng CPU/Memory thực tế để xử lý biến động tải trọng lớn vào mùa cao điểm du lịch.
* **Khả năng hoạt động Ngoại tuyến cục bộ (Offline resiliency)**:
  - Thiết kế ứng dụng Lễ tân tại quầy (Frontdesk app) có khả năng lưu trữ cache cục bộ (local storage/Edge database) để thực hiện các thao tác đọc sơ đồ phòng và check-in/out cơ bản khi mất kết nối mạng Internet tạm thời.
  - Dữ liệu ngoại tuyến sẽ tự động đồng bộ hóa ngược về Cloud Database trung tâm theo cơ chế xung đột (Conflict Resolution) ngay khi kết nối Internet được phục hồi.

### 9.4 Tính khả dụng và Tin cậy (Availability & Reliability)
* **Cam kết thời gian hoạt động (Uptime SLA)**:
  - Hệ thống cam kết đạt mức độ sẵn sàng tối thiểu **99.9%** hoạt động liên tục (24/7/365).
* **Sao lưu dữ liệu (Backup & Recovery)**:
  - Tự động sao lưu dữ liệu hoàn toàn (Full Backup) hàng ngày vào khung giờ thấp điểm (02:00 AM) và sao lưu gia tăng (Incremental Backup) mỗi 1 giờ.
  - Bản sao lưu được lưu trữ phân tán ở ít nhất 2 vùng địa lý (Multi-Region Cloud Storage) khác nhau.
  - Đảm bảo khả năng phục hồi dữ liệu về bất kỳ thời điểm nào trong vòng 30 ngày gần nhất (Point-in-Time Recovery - PITR).
