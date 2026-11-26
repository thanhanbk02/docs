# AI Sales Workforce – MVP rút gọn

> **Mục tiêu:** Xây dựng phiên bản MVP trong thời gian ngắn để chứng minh AI có thể tự tư vấn, chốt đơn và chuẩn bị đơn hàng cho một cửa hàng bán lẻ. Hệ thống chỉ hỗ trợ **một chủ shop**, hai kênh bán hàng (**Facebook và Website**) và một đơn vị giao vận (**Giao Hàng Nhanh – GHN**).

---

## 1. Phạm vi sản phẩm

AI Sales Workforce là hệ thống hỗ trợ bán hàng tự động, trong đó hai AI Agent phối hợp xử lý quy trình từ lúc khách hàng hỏi mua đến khi đơn hàng được tạo và hiển thị trên trang quản lý đơn hàng.

### Phạm vi triển khai MVP

| Hạng mục | Phạm vi |
|---|---|
| Chủ shop | Một shop duy nhất |
| Kênh bán hàng | Facebook, Website |
| AI Agent | AI Sales Agent, AI Order Agent |
| Giao vận | Giao Hàng Nhanh (GHN) |
| Quản lý đơn | Một trang quản lý đơn hàng tập trung |
| Người vận hành | Chủ shop kiểm tra đơn, đóng gói và bàn giao cho GHN |

### Ngoài phạm vi MVP

Để đảm bảo tiến độ cuộc thi, phiên bản này **không triển khai**:

- TikTok, Zalo hoặc các kênh bán hàng khác.
- Nhiều shop, nhiều tenant hoặc phân quyền theo từng shop.
- AI Customer Care Agent và AI Marketing Agent độc lập.
- Tự động xử lý đổi trả, hoàn tiền, khiếu nại hoặc các nghiệp vụ hậu mãi phức tạp.
- Tích hợp nhiều đơn vị vận chuyển.
- Tự động đóng gói hoặc tự động bàn giao hàng cho đơn vị vận chuyển.
- Các chức năng phân tích kinh doanh nâng cao.

---

## 2. Quy trình hoạt động tổng thể

```mermaid
flowchart TD
    FB[Facebook] --> IN[Tiếp nhận hội thoại]
    WEB[Website] --> IN
    IN --> SALES[AI Sales Agent]
    SALES -->|Khách quan tâm / cần tư vấn| SALES
    SALES -->|Khách đồng ý mua| ORDER[AI Order Agent]
    ORDER --> CONFIRM[Thu thập và xác nhận thông tin đơn]
    CONFIRM --> CREATE[Tạo đơn hàng]
    CREATE --> GHN[Tạo vận đơn GHN]
    GHN --> DASHBOARD[Trang quản lý đơn hàng]
    DASHBOARD --> OWNER[Chủ shop kiểm tra đơn]
    OWNER --> PACK[Đóng gói hàng]
    PACK --> HANDOVER[Bàn giao cho GHN]
```

**Nguyên tắc vận hành:** AI đảm nhiệm việc tiếp nhận khách, tư vấn, chốt đơn, thu thập thông tin và tạo đơn/vận đơn. Chủ shop không cần trực tiếp trả lời các câu hỏi mua hàng thông thường hoặc nhập lại thông tin đơn; hằng ngày chỉ cần kiểm tra danh sách đơn, xác nhận các thông tin cần thiết, đóng gói và bàn giao hàng cho GHN.

---

## 3. Hai AI Agent

### 3.1. AI Sales Agent – Nhân viên bán hàng AI

**Mục tiêu:** Tư vấn sản phẩm và chuyển đổi hội thoại thành nhu cầu mua hàng rõ ràng.

Chức năng:

- Tiếp nhận và phản hồi tin nhắn từ Facebook và Website.
- Hiểu nhu cầu, ngân sách và tiêu chí lựa chọn của khách hàng.
- Tra cứu sản phẩm, giá bán, biến thể và thông tin tồn kho từ dữ liệu shop.
- Tư vấn, so sánh và đề xuất sản phẩm phù hợp.
- Giải đáp câu hỏi thường gặp dựa trên thông tin và chính sách do shop cung cấp.
- Gợi ý sản phẩm bổ sung phù hợp khi cần thiết.
- Khi khách đồng ý mua, chuyển thông tin và ngữ cảnh hội thoại cho AI Order Agent.

**Giới hạn:** AI Sales Agent không được tự tạo hoặc suy đoán giá, tồn kho, khuyến mãi hay chính sách. Thông tin tư vấn phải dựa trên dữ liệu đã được cấu hình.

### 3.2. AI Order Agent – Nhân viên xử lý đơn hàng AI

**Mục tiêu:** Chuyển nhu cầu mua hàng đã được khách xác nhận thành đơn hàng có đủ thông tin để shop xử lý.

Chức năng:

- Tiếp nhận sản phẩm và yêu cầu mua hàng từ AI Sales Agent.
- Xác nhận sản phẩm, phân loại/biến thể, số lượng và giá.
- Thu thập thông tin người nhận: họ tên, số điện thoại và địa chỉ giao hàng.
- Tóm tắt sản phẩm, số lượng, tiền hàng, phí vận chuyển (nếu xác định được) và thông tin nhận hàng để khách xác nhận.
- Chỉ tạo đơn sau khi khách đồng ý với thông tin đơn hàng.
- Lưu đơn vào hệ thống và tạo vận đơn qua GHN theo thông tin, dịch vụ và cấu hình hợp lệ.
- Ghi nhận mã vận đơn và trạng thái tạo vận đơn.
- Đưa đơn hàng lên trang quản lý đơn hàng để chủ shop kiểm tra và xử lý.

**Giới hạn:** Nếu thiếu hoặc có thông tin không hợp lệ, Agent phải hỏi lại khách hoặc đánh dấu đơn cần chủ shop kiểm tra; không tự điền thông tin không có căn cứ.

---

## 4. Tích hợp kênh bán hàng

### Facebook

- Kết nối một tài khoản/trang Facebook của shop thông qua cơ chế tích hợp được nền tảng cho phép.
- Nhận tin nhắn khách hàng gửi đến shop.
- Gửi phản hồi tư vấn từ AI Sales Agent.
- Lưu nội dung hội thoại và liên kết hội thoại với đơn hàng tương ứng khi có thể xác định.

### Website

- Tích hợp khung chat trên website của shop.
- Khách có thể hỏi thông tin và được AI Sales Agent tư vấn.
- Lưu hội thoại và thông tin khách cung cấp.
- Chuyển thông tin mua hàng sang AI Order Agent khi khách xác nhận đặt hàng.

**Lưu ý:** MVP chỉ cần hỗ trợ một trang Facebook và một website thuộc cùng một shop; không xây dựng bộ quản lý nhiều tài khoản/kênh.

---

## 5. Tích hợp giao vận GHN

Hệ thống chỉ tích hợp **Giao Hàng Nhanh (GHN)** trong MVP.

Các chức năng dự kiến:

- Sử dụng thông tin shop và cấu hình kết nối GHN đã được thiết lập.
- Lấy hoặc kiểm tra thông tin cần thiết để tạo đơn giao hàng theo API GHN hỗ trợ.
- Gửi thông tin người gửi, người nhận, hàng hóa và dịch vụ vận chuyển để tạo vận đơn.
- Lưu mã vận đơn GHN vào đơn hàng nội bộ.
- Hiển thị trạng thái tạo vận đơn và thông tin vận chuyển cơ bản trên trang quản lý đơn hàng.
- Cho phép tra cứu/cập nhật trạng thái vận chuyển nếu API và webhook GHN hỗ trợ trong phạm vi triển khai.

**Ranh giới trách nhiệm:**

- AI/hệ thống: chuẩn bị dữ liệu đơn, tạo vận đơn và lưu mã vận đơn.
- Chủ shop: kiểm tra đơn, chuẩn bị và đóng gói hàng, sau đó bàn giao hàng cho GHN.
- GHN: tiếp nhận và thực hiện giao hàng theo dịch vụ đã chọn.

Việc tạo vận đơn thành công không đồng nghĩa với việc GHN đã nhận kiện hàng. Giao diện cần thể hiện rõ trạng thái này để chủ shop không nhầm lẫn.

---

## 6. Trang quản lý đơn hàng – Shop Order Dashboard

Đây là màn hình vận hành chính dành cho chủ shop. Mục tiêu là giúp chủ shop kiểm tra nhanh các đơn do AI tạo và xử lý công việc giao hàng hằng ngày.

### Thông tin cần hiển thị

| Nhóm thông tin | Nội dung |
|---|---|
| Mã đơn | Mã đơn hàng nội bộ |
| Thời gian | Thời điểm khách đặt hàng |
| Kênh | Facebook hoặc Website |
| Khách hàng | Họ tên, số điện thoại |
| Địa chỉ | Địa chỉ nhận hàng |
| Sản phẩm | Tên sản phẩm, phân loại, số lượng |
| Thanh toán | Tiền hàng, phí vận chuyển và tổng tiền nếu có dữ liệu |
| Giao vận | GHN, mã vận đơn và trạng thái tạo vận đơn |
| Trạng thái xử lý | Trạng thái hiện tại của đơn |

### Các trạng thái đơn hàng tối thiểu

1. **Chờ kiểm tra:** AI đã tạo đơn; chủ shop cần kiểm tra thông tin.
2. **Đã xác nhận:** Chủ shop đã kiểm tra và xác nhận đơn hợp lệ.
3. **Chờ đóng gói:** Đơn đã sẵn sàng để chuẩn bị hàng.
4. **Đã đóng gói / Chờ bàn giao:** Chủ shop đã đóng gói, đang chờ GHN nhận hàng.
5. **Đã bàn giao:** Chủ shop xác nhận đã bàn giao kiện hàng cho GHN.
6. **Đang vận chuyển / Đã giao / Giao thất bại:** Trạng thái vận chuyển được cập nhật từ GHN nếu tích hợp hỗ trợ.
7. **Cần xử lý:** Đơn thiếu thông tin, tạo vận đơn lỗi hoặc có vấn đề cần chủ shop can thiệp.

Có thể gộp hoặc điều chỉnh trạng thái trong quá trình triển khai, nhưng cần phân biệt tối thiểu giữa **đơn AI đã tạo**, **đơn chủ shop đã kiểm tra**, và **kiện hàng GHN đã thực sự tiếp nhận**.

### Quy trình làm việc hằng ngày của chủ shop

1. Mở trang quản lý đơn hàng.
2. Xem danh sách đơn mới do AI tạo.
3. Kiểm tra thông tin khách hàng, địa chỉ, sản phẩm và số lượng.
4. Xử lý các đơn có cảnh báo hoặc thông tin chưa đầy đủ.
5. Xác nhận đơn hợp lệ và đóng gói hàng.
6. Bàn giao kiện hàng cho GHN.
7. Cập nhật trạng thái đã bàn giao nếu trạng thái này chưa được GHN tự động đồng bộ.

---

## 7. Dữ liệu quản lý tối thiểu

MVP chỉ cần các nhóm dữ liệu đủ để vận hành quy trình trên:

| Nhóm dữ liệu | Thông tin chính |
|---|---|
| Shop | Tên shop, thông tin liên hệ, địa chỉ gửi hàng, cấu hình GHN |
| Sản phẩm | Tên, mô tả, hình ảnh, giá, biến thể, tồn kho (nếu quản lý) |
| Chính sách | Vận chuyển, thanh toán và các câu hỏi thường gặp |
| Khách hàng | Tên, số điện thoại, địa chỉ và thông tin liên quan đến hội thoại/đơn |
| Hội thoại | Kênh, nội dung trao đổi, thời gian và trạng thái xử lý |
| Đơn hàng | Sản phẩm, số lượng, giá, người nhận, tổng tiền và trạng thái |
| Vận đơn | Đơn vị GHN, mã vận đơn, trạng thái và dữ liệu phản hồi liên quan |

Không cần xây dựng mô hình dữ liệu đa shop hoặc hệ thống phân quyền phức tạp trong phiên bản này.

---

## 8. Kiến trúc MVP

```mermaid
flowchart TB
    subgraph CHANNELS["Kênh bán hàng"]
        FB["Facebook"]
        WEB["Website Chat"]
    end

    subgraph APP["Ứng dụng AI Sales Workforce"]
        GATEWAY["Channel Integration"]
        CONV["Conversation Manager"]
        SALES["AI Sales Agent"]
        ORDER_AGENT["AI Order Agent"]
        ORDER_MGMT["Order Management"]
        DASH["Shop Order Dashboard"]
    end

    subgraph DATA["Dữ liệu shop"]
        PRODUCT["Products / Inventory"]
        CUSTOMER["Customers / Conversations"]
        POLICY["Shop Policies"]
        ORDERS["Orders"]
    end

    GHN["GHN API"]

    FB <--> GATEWAY
    WEB <--> GATEWAY
    GATEWAY <--> CONV
    CONV <--> SALES
    SALES --> ORDER_AGENT
    ORDER_AGENT <--> PRODUCT
    ORDER_AGENT <--> CUSTOMER
    ORDER_AGENT <--> POLICY
    ORDER_AGENT --> ORDER_MGMT
    ORDER_MGMT <--> ORDERS
    ORDER_MGMT <--> GHN
    DASH <--> ORDER_MGMT
```

### Thành phần cần phát triển

| Thành phần | Trách nhiệm |
|---|---|
| Facebook Integration | Nhận và gửi tin nhắn Facebook |
| Website Chat | Giao diện chat và kết nối hội thoại với backend |
| Conversation Manager | Quản lý hội thoại, ngữ cảnh và luồng chuyển giữa hai Agent |
| AI Sales Agent | Tư vấn sản phẩm và xác định nhu cầu mua |
| AI Order Agent | Thu thập, xác nhận thông tin và tạo đơn |
| Product & Shop Data | Quản lý dữ liệu sản phẩm, giá và chính sách |
| Order Management | Lưu đơn, quản lý trạng thái và tích hợp GHN |
| GHN Integration | Tạo vận đơn và nhận/tra cứu trạng thái khi được hỗ trợ |
| Shop Order Dashboard | Hiển thị đơn và hỗ trợ chủ shop xử lý hằng ngày |

---

## 9. Nguyên tắc an toàn và kiểm soát

- Chỉ tạo đơn sau khi khách xác nhận rõ ràng.
- Kiểm tra dữ liệu sản phẩm và giá từ nguồn dữ liệu của shop.
- Không tự suy đoán thông tin người nhận, phí giao hàng hoặc trạng thái vận chuyển.
- Tránh tạo đơn trùng khi webhook hoặc yêu cầu được gửi lặp lại.
- Lưu lại kết quả tạo đơn và tạo vận đơn để có thể kiểm tra khi xảy ra lỗi.
- Đơn thiếu dữ liệu, dữ liệu mâu thuẫn hoặc tích hợp GHN lỗi phải được đánh dấu **Cần xử lý**.
- Khi Agent không đủ thông tin hoặc gặp tình huống vượt phạm vi, dừng thao tác có rủi ro và yêu cầu chủ shop kiểm tra.
- Bảo vệ thông tin khách hàng và thông tin xác thực API; chỉ sử dụng quyền truy cập cần thiết.

---

## 10. Tiêu chí hoàn thành MVP

MVP được xem là đáp ứng mục tiêu cuộc thi khi hoàn thành được luồng đầu-cuối sau:

1. Khách hàng nhắn tin qua Facebook hoặc Website.
2. AI Sales Agent tiếp nhận, tra cứu dữ liệu và tư vấn sản phẩm.
3. Khi khách đồng ý mua, AI Order Agent thu thập thông tin nhận hàng.
4. AI Order Agent tóm tắt đơn và chỉ tạo đơn sau khi khách xác nhận.
5. Hệ thống lưu đơn và tạo vận đơn GHN thành công với dữ liệu hợp lệ.
6. Đơn hàng xuất hiện trên trang quản lý đơn hàng, có đầy đủ thông tin cần thiết và mã vận đơn nếu tạo thành công.
7. Chủ shop có thể kiểm tra đơn, xử lý trường hợp lỗi, đóng gói và đánh dấu đã bàn giao cho GHN.
8. Hệ thống phân biệt được trạng thái tạo vận đơn với trạng thái GHN đã nhận hàng.

### KPI demo đề xuất

- Tỷ lệ hội thoại thử nghiệm được AI Sales Agent tư vấn đúng theo dữ liệu shop.
- Tỷ lệ đơn được AI Order Agent tạo thành công sau khi khách xác nhận.
- Tỷ lệ đơn có đủ thông tin giao hàng.
- Tỷ lệ tạo vận đơn GHN thành công.
- Số đơn trùng hoặc sai thông tin trong bộ kịch bản kiểm thử.
- Thời gian từ lúc khách xác nhận mua đến khi đơn xuất hiện trên dashboard.

---

## 11. Định hướng phát triển sau cuộc thi

Chỉ xem xét mở rộng sau khi MVP hoạt động ổn định:

- Bổ sung TikTok, Zalo và các kênh bán hàng khác.
- Hỗ trợ nhiều shop và phân quyền người dùng.
- Bổ sung AI Customer Care Agent và AI Marketing Agent.
- Tích hợp thêm đơn vị vận chuyển.
- Mở rộng đổi trả, hoàn tiền, chăm sóc sau bán và phân tích kinh doanh.
- Tự động hóa sâu hơn các bước xử lý đơn và vận hành kho.

> **Thông điệp sản phẩm MVP:** Hai AI Agent thay shop tiếp nhận khách, tư vấn và chốt đơn trên Facebook và Website; hệ thống tự tạo đơn và vận đơn GHN. Chủ shop chỉ cần kiểm tra danh sách đơn mỗi ngày, đóng gói và bàn giao hàng cho đơn vị vận chuyển.
