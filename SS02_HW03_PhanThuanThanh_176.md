# Bài 3: Phân tích Tài chính — Tính toán chi phí AI

---

## I. Thông số hệ thống cơ bản
* **Số lượng hóa đơn xử lý:** $10,000$ hóa đơn/ngày.
* **Token đầu vào (Input) mỗi hóa đơn:** $1,500$ tokens.
* **Token đầu ra (Output) mỗi hóa đơn:** $500$ tokens.
* **Tổng token đầu vào hàng ngày:** 
  $$\text{Input/ngày} = 10,000 \times 1,500 = 15,000,000\text{ tokens} = 15\text{M tokens}$$
* **Tổng token đầu ra hàng ngày:** 
  $$\text{Output/ngày} = 10,000 \times 500 = 5,000,000\text{ tokens} = 5\text{M tokens}$$

---

## II. Tính toán chi phí API hàng ngày và hàng tháng (30 ngày)

### 1. Mô hình A (Direct API - DeepSeek Chat)
* **Đơn giá:**
  * Input: $\$0.14\text{ / 1M tokens}$
  * Output: $\$0.28\text{ / 1M tokens}$

* **Chi phí hàng ngày:**
  * $\text{Chi phí Input/ngày} = 15\text{M} \times \$0.14 = \$2.10$
  * $\text{Chi phí Output/ngày} = 5\text{M} \times \$0.28 = \$1.40$
  * **Tổng chi phí/ngày (Mô hình A):** $\$2.10 + \$1.40 = \mathbf{\$3.50}$

* **Chi phí hàng tháng (30 ngày):**
  * **Tổng chi phí/tháng (Mô hình A):** $\$3.50 \times 30 = \mathbf{\$105.00}$

---

### 2. Mô hình B (API Aggregator - OpenRouter gọi Gemini 2.5 Flash)
* **Đơn giá:**
  * Input: $\$0.075\text{ / 1M tokens}$
  * Output: $\$0.30\text{ / 1M tokens}$

* **Chi phí hàng ngày:**
  * $\text{Chi phí Input/ngày} = 15\text{M} \times \$0.075 = \$1.125$
  * $\text{Chi phí Output/ngày} = 5\text{M} \times \$0.30 = \$1.500$
  * **Tổng chi phí/ngày (Mô hình B):** $\$1.125 + \$1.500 = \mathbf{\$2.625}$

* **Chi phí hàng tháng (30 ngày):**
  * **Tổng chi phí/tháng (Mô hình B):** $\$2.625 \times 30 = \mathbf{\$78.75}$

---

## III. Chi phí thực tế điều chỉnh của Mô hình B (Tỉ lệ lỗi & Retry)

* **Số token Input phát sinh do retry (tăng thêm 5% tổng Input ban đầu):**
  $$\Delta \text{Input} = 15,000,000 \times 5\% = 750,000\text{ tokens} = 0.75\text{M tokens}$$
* **Tổng token Input thực tế hàng ngày:**
  $$\text{Input thực tế/ngày} = 15\text{M} + 0.75\text{M} = 15.75\text{M tokens}$$
* **Tổng token Output thực tế hàng ngày:** $5\text{M tokens}$ *(không thay đổi vì chỉ tính trên các kết quả thành công cuối cùng)*

* **Chi phí thực tế hàng ngày (Mô hình B điều chỉnh):**
  * $\text{Chi phí Input thực tế/ngày} = 15.75\text{M} \times \$0.075 = \$1.18125$
  * $\text{Chi phí Output thực tế/ngày} = 5\text{M} \times \$0.30 = \$1.50000$
  * **Tổng chi phí/ngày:** $\$1.18125 + \$1.50000 = \mathbf{\$2.68125}$

* **Chi phí thực tế hàng tháng (30 ngày - Mô hình B điều chỉnh):**
  * **Tổng chi phí/tháng:** $\$2.68125 \times 30 = \mathbf{\$80.4375}\text{ (khoảng }\mathbf{\$80.44}\text{)}$

---

## IV. Phân tích các yếu tố phi tài chính và Quyết định kiến trúc

### 1. Bảng so sánh Trade-off

| Yếu tố | Mô hình A (Direct API - DeepSeek Chat) | Mô hình B (Aggregator - OpenRouter / Gemini 2.5 Flash) |
| :--- | :--- | :--- |
| **Vendor Lock-in** | **Cao:** Phụ thuộc vào endpoint, SDK và định dạng đặc thù của nhà cung cấp. Khó chuyển đổi model mà không can thiệp mã nguồn. | **Rất thấp:** Tích hợp giao diện chuẩn hóa (OpenAI-compatible). Cho phép chuyển đổi linh hoạt giữa nhiều model/nhà cung cấp qua cấu hình routing. |
| **Latency (Độ trễ)** | **Thấp và ổn định:** Kết nối trực tiếp 1 hop từ Client tới nhà cung cấp, giảm thiểu thời gian mạng trung gian. | **Cao hơn:** Thêm một bước proxy chuyển tiếp trung gian qua OpenRouter (thường tăng thêm 50ms - 200ms). |
| **SLA & Độ ổn định** | **Rủi ro Single Point of Failure (SPOF):** Toàn bộ pipeline bị gián đoạn nếu hạ tầng DeepSeek quá tải hoặc bảo trì. | **Hỗ trợ Auto-Fallback:** Có khả năng tự động định tuyến dự phòng sang các model hoặc provider khác khi model chính gặp lỗi. |

---

### 2. Quyết định lựa chọn giải pháp dài hạn

**Đề xuất lựa chọn: Mô hình B (API Aggregator - OpenRouter / Gemini 2.5 Flash)**

**Lý do:**
1. **Tối ưu chi phí:** Kể cả khi đã tính bù chi phí retry do lỗi ($80.44/tháng), Mô hình B vẫn tiết kiệm hơn **$24.56/tháng (khoảng 23.4%)** so với Mô hình A ($105.00/tháng).
2. **Đặc thù nghiệp vụ phù hợp:** Hệ thống phân tích hóa đơn (10,000 hóa đơn/ngày) hoạt động theo dạng xử lý theo đợt hoặc xử lý nền (async/batch processing), không đòi hỏi độ trễ tức thời cực thấp; mức tăng nhẹ về latency không gây ảnh hưởng đến trải nghiệm.
3. **Tính linh hoạt kiến trúc:** Tránh được rủi ro Vendor lock-in, dễ dàng tận dụng tính năng Auto-Fallback đảm bảo tính liên tục của hệ thống.
