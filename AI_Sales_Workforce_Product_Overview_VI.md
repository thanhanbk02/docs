# AI Sales Workforce – Mô tả ý tưởng sản phẩm

## 1. Sản phẩm là gì?

Đây là nền tảng bán hàng đa kênh vận hành bằng AI Agent. Hệ thống kết nối các kênh khách hàng như Facebook, TikTok, Zalo và website; tự tiếp nhận hội thoại, tư vấn sản phẩm, chốt đơn, tạo vận đơn, theo dõi giao hàng và chăm sóc sau bán.

Mục tiêu là giảm tối đa công việc bán hàng lặp lại của con người. Nhân viên chỉ cần tham gia khi có tình huống ngoại lệ, vấn đề phức tạp hoặc khách yêu cầu gặp người thật.

> **Định hướng:** Không chỉ tạo chatbot để trả lời tin nhắn, mà xây dựng một đội ngũ nhân viên AI có thể thực hiện quy trình bán hàng thực tế.

## 2. Hệ thống hoạt động như một đội ngũ nhân viên AI

Mỗi Agent đảm nhiệm một vai trò chuyên biệt. Các Agent sử dụng chung dữ liệu khách hàng, sản phẩm, tồn kho, đơn hàng và chính sách cửa hàng.

```mermaid
flowchart TD
    CH["Facebook · TikTok · Zalo · Website · Các kênh khác"] --> CORE["Nền tảng AI Commerce"]
    CORE --> M["AI Sales Agent"]
    CORE --> O["AI Order Agent"]
    CORE --> C["AI Customer Care Agent"]
    CORE --> MK["AI Marketing Agent"]
    M --> DATA["Dữ liệu chung: Khách hàng · Sản phẩm · Giá · Kho · Đơn · Chính sách"]
    O --> DATA
    C --> DATA
    MK --> DATA
    CORE --> H["Nhân viên hỗ trợ: xử lý ngoại lệ / takeover"]
```

### Agent 1 — AI Sales Agent (Nhân viên bán hàng AI)

**Nhiệm vụ:** Tư vấn và biến nhu cầu của khách thành đơn hàng.

- Tự động chào khách khi có hội thoại mới.
- Hiểu nhu cầu, ngân sách, sở thích và các tiêu chí khách đưa ra.
- Tìm sản phẩm phù hợp từ catalog và kiểm tra giá, tồn kho.
- So sánh sản phẩm, giải thích ưu điểm và tư vấn lựa chọn.
- Gợi ý sản phẩm bổ sung, combo hoặc nâng cấp phù hợp.
- Giải đáp thắc mắc và xử lý các lý do khách chưa mua.
- Thu thập thông tin mua hàng và dẫn dắt khách xác nhận đơn.

**Ví dụ:** Khách hỏi “Có giày chạy bộ khoảng 1 triệu không?”. AI tìm sản phẩm thực tế trong kho dữ liệu, chọn các mẫu phù hợp, hỏi thêm nếu cần và tư vấn như nhân viên bán hàng.

### Agent 2 — AI Order Agent (Nhân viên xử lý đơn hàng AI)

**Nhiệm vụ:** Chuyển giao dịch đã chốt thành đơn hàng và quy trình giao hàng.

- Xác nhận sản phẩm, biến thể (size/màu), số lượng và giá.
- Thu thập tên, số điện thoại và địa chỉ giao hàng.
- Kiểm tra lại giá và tồn kho trước khi tạo đơn.
- Tóm tắt đơn hàng để khách xác nhận.
- Tạo đơn hàng trong hệ thống sau khi khách đồng ý.
- Tạo vận đơn qua đối tác vận chuyển được tích hợp.
- Gửi thông tin đơn hàng và mã tracking cho khách.
- Theo dõi các trạng thái đơn và xử lý những yêu cầu nằm trong quyền hạn.

### Agent 3 — AI Customer Care Agent (Nhân viên chăm sóc khách hàng AI)

**Nhiệm vụ:** Hỗ trợ khách trước, trong và sau khi mua hàng.

- Tra cứu trạng thái đơn và vận chuyển.
- Trả lời các câu hỏi về giao hàng, đổi trả, bảo hành theo chính sách.
- Hỗ trợ các yêu cầu đơn giản như đổi địa chỉ khi đơn còn đủ điều kiện.
- Tiếp nhận phản hồi, khiếu nại và xác định mức độ nghiêm trọng.
- Hướng dẫn khách xử lý các vấn đề phổ biến.
- Chuyển nhân viên khi cần quyết định hoặc xử lý vượt quyền.

### Agent 4 — AI Marketing Agent (Nhân viên marketing AI)

**Nhiệm vụ:** Hỗ trợ tăng doanh thu từ khách hàng hiện tại và khách tiềm năng.

- Phát hiện khách đã tư vấn nhưng chưa mua.
- Phân nhóm khách dựa trên hành vi và lịch sử mua.
- Đề xuất sản phẩm, chương trình khuyến mãi và nội dung phù hợp.
- Lên kế hoạch chăm sóc/remarketing theo điều kiện được cho phép.
- Gợi ý thời điểm tiếp cận lại khách.
- Đo hiệu quả chiến dịch, tỷ lệ quay lại và doanh thu.

Các hoạt động chủ động gửi tin phải tuân thủ consent, giới hạn và chính sách của từng nền tảng.

## 3. Điểm khác biệt: AI phải hành động, không chỉ trả lời

Chatbot thông thường thường trả lời câu hỏi hoặc chạy theo kịch bản có sẵn. Sản phẩm này hướng đến AI hiểu mục tiêu của khách và có thể thực hiện các thao tác nghiệp vụ thông qua công cụ được cấp quyền.

| Chatbot truyền thống | AI Sales Workforce |
|---|---|
| Trả lời câu hỏi | Giải quyết nhu cầu và hướng đến kết quả |
| Kịch bản cố định | Linh hoạt theo ngữ cảnh, nhưng trong chính sách |
| Khách hỏi gì, bot trả lời đó | Chủ động hỏi, tư vấn và dẫn dắt quy trình mua |
| Không biết tồn kho thực tế | Tra cứu dữ liệu tồn kho |
| Chỉ gửi link sản phẩm | Tìm, so sánh và đề xuất sản phẩm phù hợp |
| Không tạo đơn | Tạo đơn sau khi khách xác nhận |
| Không xử lý vận chuyển | Tạo vận đơn, tra cứu tracking nếu tích hợp |
| Khi gặp lỗi thường dừng | Thử xử lý an toàn hoặc chuyển người phụ trách |

AI không được tự bịa giá, tồn kho, khuyến mãi hay cam kết giao hàng. Các thông tin này phải lấy từ dữ liệu hệ thống hoặc nguồn được cửa hàng phê duyệt.

## 4. Human Handoff — Con người chỉ xử lý các trường hợp đặc biệt

AI tự xử lý các tình huống phổ biến. Khi phát hiện rủi ro, thiếu dữ liệu, yêu cầu vượt quyền hoặc khách muốn gặp nhân viên, hệ thống chuyển hội thoại sang người thật.

```mermaid
flowchart TD
    A["Khách gửi tin nhắn"] --> B["AI phân tích yêu cầu và ngữ cảnh"]
    B --> C{"Có thể xử lý an toàn\nvà đủ thông tin?"}
    C -->|Có| D["AI tư vấn / thực hiện nghiệp vụ"]
    D --> E{"Đã giải quyết?"}
    E -->|Có| F["Hoàn tất · tiếp tục chăm sóc"]
    E -->|Chưa| G["Chuyển nhân viên"]
    C -->|Không| G
    G --> H["Nhân viên nhận toàn bộ lịch sử,\nsummary, dữ liệu đơn và lý do chuyển"]
    H --> I["Nhân viên xử lý"]
    I --> J{"Có thể giao lại cho AI?"}
    J -->|Có| K["Resume AI"]
    J -->|Không| L["Nhân viên tiếp tục xử lý"]
```

### AI tự xử lý

- Hỏi giá, sản phẩm, size, màu, tồn kho.
- Tư vấn và gợi ý sản phẩm.
- Thu thập thông tin đặt hàng.
- Tạo đơn khi khách xác nhận.
- Tra cứu trạng thái đơn và vận chuyển.
- Các yêu cầu phổ biến nằm trong chính sách.

### Chuyển nhân viên

- Khách yêu cầu nói chuyện với người thật.
- Khiếu nại nghiêm trọng, khách tức giận hoặc tranh chấp.
- Yêu cầu hoàn tiền/đổi trả ngoại lệ.
- Đơn hàng hoặc giao dịch có rủi ro cao.
- Dữ liệu không rõ, mâu thuẫn hoặc AI không thể xác minh.
- API lỗi hoặc AI lặp lại mà không giải quyết được.
- Yêu cầu vượt quyền được cấu hình.

### Khi chuyển giao, nhân viên nhận được

- Lịch sử hội thoại.
- Thông tin khách và lịch sử mua.
- Sản phẩm đã tư vấn, giá đã báo.
- Nhu cầu và lý do khách chưa mua (nếu có).
- Trạng thái đơn hàng và vận chuyển.
- Các hành động AI đã thực hiện.
- Lý do và mức độ ưu tiên của việc chuyển giao.

Nhân viên không phải hỏi khách lại từ đầu. Khi nhân viên takeover, AI phải dừng gửi tin để tránh hai bên trả lời đồng thời.

## 5. Kiến trúc tổng quan

Hệ thống được tổ chức theo các lớp. Các kênh giao tiếp kết nối vào một lõi xử lý chung; AI sử dụng dữ liệu và công cụ nghiệp vụ thông qua API có kiểm soát.

```mermaid
flowchart TD
    subgraph Channels["1. Kênh giao tiếp"]
        FB["Facebook"]
        TT["TikTok"]
        ZL["Zalo"]
        WEB["Website Chat"]
        OTHER["Kênh khác"]
    end

    subgraph Platform["2. Nền tảng AI Commerce"]
        GW["Channel Connectors / Webhook Gateway"]
        CONV["Conversation & Customer Context"]
        AG["AI Agent Runtime / Orchestrator"]
        POLICY["Policy · Permission · Risk Control"]
        HUMAN["Human Inbox / Handoff"]
    end

    subgraph Business["3. Công cụ nghiệp vụ"]
        CAT["Catalog & Inventory"]
        CRM["Customer / CRM"]
        ORDER["Order Management"]
        PAY["Payment"]
        SHIP["Shipping & Tracking"]
        KNOW["Knowledge / Shop Policies"]
    end

    subgraph Ops["4. Quản trị & vận hành"]
        ADMIN["Admin Dashboard"]
        ANALYTICS["Analytics & KPI"]
        AUDIT["Audit Log / Monitoring"]
    end

    FB --> GW
    TT --> GW
    ZL --> GW
    WEB --> GW
    OTHER --> GW
    GW --> CONV
    CONV --> AG
    AG <--> POLICY
    AG <--> CAT
    AG <--> CRM
    AG <--> ORDER
    AG <--> PAY
    AG <--> SHIP
    AG <--> KNOW
    AG --> HUMAN
    HUMAN --> CONV
    ADMIN --> Platform
    Platform --> ANALYTICS
    Platform --> AUDIT
```

### Các thành phần chính

| Thành phần | Vai trò |
|---|---|
| Channel Connectors | Kết nối API, nhận/gửi tin nhắn từ các kênh |
| Conversation Engine | Quản lý hội thoại, trạng thái, ngữ cảnh và phân công AI/người |
| AI Agent Runtime | Hiểu yêu cầu, quyết định bước tiếp theo, gọi công cụ và tạo phản hồi |
| Policy & Risk Engine | Kiểm soát quyền, giới hạn hành động, xác định trường hợp cần chuyển người |
| Customer/CRM | Hồ sơ khách hàng, lịch sử, sở thích và tương tác |
| Catalog & Inventory | Sản phẩm, biến thể, giá và tồn kho |
| Order Engine | Giỏ hàng, xác nhận và vòng đời đơn hàng |
| Shipping Integration | Tạo vận đơn, tracking, trạng thái giao hàng |
| Human Inbox | Nhân viên tiếp quản và xử lý ngoại lệ |
| Admin & Analytics | Cấu hình, theo dõi hiệu quả, chi phí, lỗi và KPI |

Các kênh và đối tác chỉ được tích hợp trong phạm vi API, quyền truy cập và chính sách chính thức cho phép.

## 6. Thị trường hiện tại và khoảng trống sản phẩm

Các nền tảng hiện tại có thể chia tương đối thành ba nhóm:

| Nhóm | Thế mạnh |
|---|---|
| Omnichannel commerce (ví dụ Pancake) | Quản lý hội thoại, đơn hàng và bán hàng đa kênh |
| Chatbot/Marketing automation (ví dụ ManyChat) | Kịch bản, trigger, campaign, thu thập lead |
| AI Customer Service/Agent (ví dụ Gorgias, Intercom) | Tự động hỗ trợ khách, xử lý ticket và workflow |

Các nhóm này đang hội tụ, nhiều sản phẩm đã có AI Agent, tự động hóa nghiệp vụ và handoff. Vì vậy, cơ hội không phải là “thêm AI vào inbox”, mà là làm cho AI chịu trách nhiệm thực hiện phần lớn quy trình bán hàng.

### Định vị đề xuất

> **AI-native Commerce Platform — nền tảng bán hàng đa kênh, nơi AI là lực lượng vận hành chính; con người giám sát và xử lý ngoại lệ.**

Các lợi thế cần hướng tới:

- **Sales-first:** tối ưu tư vấn và chuyển đổi thành đơn hàng, không chỉ trả lời tin nhắn.
- **Autonomous execution:** thực hiện các nghiệp vụ thật, trong phạm vi quyền hạn.
- **Cross-channel context:** giữ ngữ cảnh và hồ sơ khách hàng xuyên các kênh được kết nối.
- **Business-aware:** hiểu dữ liệu sản phẩm, giá, kho, đơn hàng và chính sách.
- **Human exception management:** con người tập trung vào những tình huống AI không nên hoặc không thể xử lý.

## 7. Hướng triển khai sản phẩm

Không nên xây toàn bộ hệ thống quản lý bán hàng như Pancake ngay từ đầu. Hãy tập trung vào một MVP chứng minh rằng AI có thể tự bán và xử lý đơn một cách đáng tin cậy.

### MVP đề xuất

1. Tạo shop và cấu hình thông tin, chính sách.
2. Kết nối một kênh đầu tiên (ưu tiên kênh có API chính thức, khả thi).
3. Quản lý/import catalog sản phẩm và tồn kho.
4. AI Sales Agent tư vấn dựa trên dữ liệu thật.
5. Thu thập thông tin và xác nhận đơn.
6. Tạo đơn tự động, không trùng lặp.
7. Tích hợp một đơn vị vận chuyển để tạo vận đơn và tra cứu tracking.
8. Human handoff, takeover và resume AI.
9. Dashboard theo dõi hội thoại, đơn hàng, tỷ lệ AI xử lý, chuyển người và lỗi.

### Các chỉ số cần đo

| KPI | Ý nghĩa |
|---|---|
| Tỷ lệ hội thoại AI tự xử lý | Mức độ giảm tải cho nhân viên |
| AI conversation-to-order conversion | Khả năng biến hội thoại thành đơn |
| Tỷ lệ tạo đơn sai/trùng | Độ tin cậy nghiệp vụ |
| Tỷ lệ handoff và lý do | Các điểm AI chưa xử lý tốt |
| Thời gian phản hồi | Trải nghiệm khách hàng |
| Doanh thu/đơn hàng từ hội thoại AI | Hiệu quả kinh doanh |
| Chi phí AI trên mỗi đơn | Khả năng mở rộng và lợi nhuận |

## 8. Tầm nhìn và giá trị sản phẩm

Sản phẩm hướng đến một tương lai nơi chủ shop chỉ cần kết nối các kênh bán hàng, dữ liệu sản phẩm, kho, đơn hàng và vận chuyển. Đội ngũ AI sẽ tiếp nhận khách, tư vấn, chốt đơn, xử lý nghiệp vụ và chăm sóc sau bán xuyên suốt 24/7.

Con người không còn phải trực hàng nghìn tin nhắn hoặc nhập đơn thủ công. Họ tập trung vào các quyết định quan trọng, khách hàng đặc biệt, ngoại lệ và phát triển kinh doanh.

> **Giá trị cốt lõi:** Giúp shop tăng khả năng bán hàng và phục vụ khách hàng mà không phải tăng nhân sự tương ứng với số lượng hội thoại—đồng thời vẫn đảm bảo chính xác, kiểm soát và trải nghiệm tốt.
