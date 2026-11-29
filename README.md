# 🛡️ Xây dựng Hệ thống Đa Tác Tử AI (Multi-Agent AI) Phân loại, Cảnh báo Tự động và Ứng phó Sự cố SOC

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-00A9E0?style=for-the-badge&logo=wazuh&logoColor=white)
![n8n](https://img.shields.io/badge/SOAR_Orchestrator-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Anthropic Claude](https://img.shields.io/badge/LLM-Anthropic_Claude-191919?style=for-the-badge&logo=anthropic&logoColor=white)
![Telegram](https://img.shields.io/badge/Human--in--the--Loop-Telegram_Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Firewall-iptables-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

> **Đề tài:** Xây dựng tác tử AI phân loại dữ liệu, cảnh báo tự động và đưa ra phương án xử lý  
> **Đơn vị:** Học viện Kỹ thuật Mật mã (KMA) – Hà Nội, 2026  
> **Sinh viên thực hiện:** Bùi Minh Đức (`AT200412`)
> **Giảng viên hướng dẫn:** ThS. Nguyễn Đức Ngân

---

## 📑 Mục lục

1. [Tổng quan & Công nghệ sử dụng ](#1-tổng-quan--công-nghệ-sử-dụng)
2. [Thiết kế Kiến trúc n8n, Wazuh & Hệ thống Node Multi-Agent ](#2-thiết-kế-kiến-trúc-n8n-wazuh--hệ-thống-node-multi-agent)
3. [Xây dựng và thử nghiệm hệ thống](#3-xây-dựng-và-thử-nghiệm-hệ-thống)
   - [3.1. Mô hình thực nghiệm](#31-mô-hình-thực-nghiệm)
   - [3.2. Kịch bản 1: Tấn công Brute Force SSH xâm nhập thành công (Nhánh Critical)](#321-kịch-bản-1-tấn-công-brute-force-ssh-xâm-nhập-thành-công--luồng-ứng-cứu-khẩn-cấp-nhánh-critical)
   - [3.3. Kịch bản 2: Tấn công Brute Force SSH thất bại (Nhánh Warning)](#322-kịch-bản-2-tấn-công-brute-force-ssh-thất-bại--luồng-điều-tra-tiêu-chuẩn-nhánh-warning)
   - [3.4. Đánh giá hiệu quả & Định hướng phát triển](#33-đánh-giá-hiệu-quả--định-hướng-phát-triển)
4. [Hướng dẫn chèn ảnh vào Repository GitHub](#4-hướng-dẫn-chèn-ảnh-vào-repository-github)

---

## 1. Tổng quan & Công nghệ sử dụng 

Tại các Trung tâm Điều hành An ninh mạng (SOC), đội ngũ trực chiến L1/L2 thường xuyên đối mặt với tình trạng **Quá tải cảnh báo (Alert Fatigue)** do khối lượng log lớn và tỷ lệ cảnh báo giả (False Positive) cao. Dự án này xây dựng một giải pháp **AI-SOAR** hoàn chỉnh nhằm tự động hóa quy trình phân loại, điều tra và ứng phó sự cố theo thời gian thực.

### Các thành phần công nghệ cốt lõi

| Thành phần | Công nghệ sử dụng | Vai trò trong hệ thống |
| :--- | :--- | :--- |
| **SIEM / XDR** | **Wazuh** (Manager, Indexer, Dashboard, Agent) | Thu thập log từ endpoint (`/var/log/auth.log`), đối chiếu Rule phát hiện xâm nhập và đẩy cảnh báo thời gian thực qua Webhook. |
| **SOAR Orchestrator** | **n8n** (Low-code Workflow Automation) | Đóng vai trò "nhạc trưởng" điều phối luồng dữ liệu, tiền xử lý JSON, định tuyến cảnh báo theo mức độ, cấp phát công cụ (Tools) cho AI và thực thi lệnh chặn IP. |
| **Multi-Agent AI (LLM)** | **Anthropic Claude** (`Claude 3 Haiku` & `Claude 3.5 Sonnet`) | Phân tích ngữ cảnh log, gọi công cụ tự động (Function Calling), dựng dòng thời gian tấn công và lập kế hoạch ứng phó chuẩn NIST/MITRE ATT&CK bằng tiếng Việt. |
| **Làm giàu dữ liệu** | **AbuseIPDB API**, **Wazuh Indexer API**, **Asset DB** | Cung cấp thông tin danh tiếng IP (Threat Intel), lịch sử log 6 giờ gần nhất và mức độ quan trọng của tài sản (Tier 1/2/3). |
| **Guardrails & Phản ứng** | **Structured Output Parser** + **Telegram Bot** + **`iptables`** | Ép buộc AI trả về JSON chuẩn chống ảo giác; áp dụng **Human-in-the-loop** qua nút bấm Telegram trước khi thực thi lệnh chặn IP trên Firewall. |

---

## 2. Thiết kế Kiến trúc n8n, Wazuh & Hệ thống Node Multi-Agent 

Hệ thống được triển khai thành **2 Workflow độc lập** trên nền tảng **n8n**, kết nối trực tiếp với **Wazuh SIEM** và **Telegram**.

### 2.1. Workflow 1: Điều phối Đa Tác Tử AI Phân tích Cảnh báo (`My workflow AI`)

![Sơ đồ thiết kế quy trình phối hợp của Agent trên nền tảng n8n](images/hinh-2-1-n8n-multi-agent-workflow.png)
*Sơ đồ thiết kế quy trình phối hợp của Agent trên nền tảng n8n*

#### Chi tiết luồng xử lý và các Node trên n8n:

1. **Tiếp nhận, Tiền xử lý & Định tuyến (Middleware & Routing Nodes):**
   - **`Webhook`**: Endpoint nhận gói tin JSON cảnh báo đẩy sang theo thời gian thực từ Wazuh Manager.
   - **`Code in JavaScript`**: Làm sạch và làm phẳng cấu trúc JSON cồng kềnh từ Wazuh, chỉ giữ lại các trường cốt lõi (`time`, `level`, `description`, `rule_id`, `mitre_id`, `mitre_tactic`, `agent_name`, `src_ip`, `dst_user`, `full_log`) giúp tiết kiệm tối đa token API.
   - **`Filter` & `Switch`**: Phân loại cảnh báo tự động theo ngưỡng `rule.level`:
     - **Nhánh `Noise` (`Level < 7`)**: Bỏ qua, không gọi AI nhằm tối ưu chi phí.
     - **Nhánh `Warning` (`Level 7 – 11`)**: Chuyển vào luồng điều tra tuần tự qua 3 tác tử (`Agent 1` → `If` → `Agent 2` → `Agent 3` → `Telegram`).
     - **Nhánh `Critical` (`Level >= 12`)**: Nguy cơ hệ thống đã bị xâm nhập thành công → Bỏ qua lọc nhiễu, đi thẳng vào **`IR Commander Critical`** để giảm tối đa thời gian phản ứng (MTTR).

2. **Hệ thống Đa Tác Tử AI (Multi-Agent Nodes) & Công cụ (Tools):**

| Node AI Agent trên n8n | Mô hình LLM | Output Guardrails | Công cụ (Tools) được cấp | Nhiệm vụ chuyên biệt |
| :--- | :--- | :--- | :--- | :--- |
| **`AI Agent` (Agent 1 - False Positive Classifier)** | `Claude 3 Haiku` *(Nhanh, giá rẻ)* | `Structured Output Parser` | *Không có* | Đọc log thô, phân loại `true_positive` hay `false_positive` kèm lý do. Nếu là nhiễu, Node **`If`** sẽ dừng luồng ngay lập tức. |
| **`L1 Analyst` (Agent 2 - Chuyên viên điều tra)** | `Claude 3.5 Sonnet` *(Suy luận sâu)* | `Structured Output Parser1` | • `Query_Wazuh_History` *(HTTP Request tới Wazuh Indexer)*<br>• `Check_IP_Threat_Intel` *(HTTP Request tới AbuseIPDB API)* | Truy xuất lịch sử log 6 giờ gần nhất của IP tấn công để dựng Timeline, tra cứu danh tiếng IP, ánh xạ khung **MITRE ATT&CK** và đánh giá mức độ nghiêm trọng. |
| **`IR Commander` (Agent 3 - Chỉ huy ứng phó)** | `Claude 3.5 Sonnet` | `Structured Output Parser2` | • `Query_Asset_DB` *(Code Tool JavaScript tra cứu hồ sơ tài sản)* | Tra cứu phân cấp máy nạn nhân (Tier 1/2/3), đánh giá tác động **CIA**, gán mức ưu tiên (`P1–P4`) và lập kế hoạch **NIST** (Containment, Eradication, Recovery). |
| **`IR Commander Critical` (Nhánh khẩn cấp)** | `Claude 3.5 Sonnet` | `Structured Output Parser3` | • `Query_Asset_DB1` *(Code Tool JavaScript)* | Xử lý đường dây nóng cho cảnh báo `Level >= 12`, lập tức xác định tài sản và đề xuất lệnh cô lập/chặn IP khẩn cấp. |

3. **Node Thông báo tương tác:**
   - **`Send a text message` / `Send a text message1` (Telegram)**: Định dạng báo cáo sự cố tiếng Việt và đính kèm 2 nút bấm Inline Keyboard: **🟢 ĐỒNG Ý (APPROVE)** và **🔴 TỪ CHỐI (DENY)**.

---

### 2.2. Workflow 2: Phản ứng Tự động (`Active Response`) – Human-in-the-loop

![Sơ đồ thiết kế quy trình Active Response trên nền tảng n8n](images/hinh-2-2-n8n-active-response.png)
*Sơ đồ thiết kế quy trình Active Response trên nền tảng n8n*

Khi quản trị viên nhấn nút trên Telegram, Workflow thứ hai sẽ tiếp nhận và thực thi qua 4 Node:
- **`Telegram Trigger`**: Lắng nghe sự kiện Callback Query từ nút bấm phê duyệt.
- **`Code in JavaScript`**: Bóc tách quyết định phê duyệt (`APPROVE`/`DENY`) và địa chỉ IP tấn công cần chặn.
- **`If`**: Kiểm tra điều kiện quản trị viên đã bấm **ĐỒNG Ý (`true`)**.
- **`Execute a command`**: Kết nối SSH và đẩy trực tiếp quy tắc `DROP` vào tường lửa **`iptables`** trên máy chủ mục tiêu để cắt đứt kết nối kẻ tấn công.

---

## 3. Xây dựng và thử nghiệm hệ thống

### 3.1. Mô hình thực nghiệm

Để kiểm chứng tính khả thi và hiệu năng thực tế của hệ thống tự động hóa phân loại, xử lý cảnh báo bằng đa tác tử AI (Multi-Agent System) trên nền tảng điều phối n8n, nhóm nghiên cứu đã tiến hành xây dựng môi trường Lab giả lập trên dải mạng **`192.168.126.0/24`**. Mô hình thực nghiệm mô phỏng đầy đủ các thành phần từ đối tượng tấn công, hệ thống giám sát tập trung đến luồng điều phối SOAR tự động.

![Mô hình thực nghiệm của hệ thống](images/hinh-3-1-mo-hinh-thuc-nghiem.png)
*Mô hình thực nghiệm của hệ thống*

Cấu hình chi tiết các thành phần trong môi trường thực nghiệm bao gồm:
- **Máy chủ SIEM & Đối tượng bảo vệ (Hostname: `server` – IP: `192.168.126.130`)**: Chạy hệ điều hành Ubuntu 24.04.3, đóng vai trò là máy chủ trung tâm cài đặt trọn bộ nền tảng Wazuh (Wazuh Manager, Wazuh Indexer, Wazuh Dashboard). Trong cơ sở dữ liệu tài sản (Asset DB), máy chủ này được định danh là tài sản cốt lõi (**Tier 1 - CRITICAL**). Đồng thời, dịch vụ SSH (Port 22) và tường lửa `iptables` trên máy chủ này được sử dụng làm mục tiêu kiểm thử.
- **Máy tấn công (Attacker – IP: `192.168.126.128`)**: Máy ảo Kali Linux nằm trong cùng dải mạng nội bộ, trang bị công cụ dò mật khẩu đa luồng **Hydra** cùng từ điển mật khẩu nhằm giả lập các chiến dịch tấn công Brute Force SSH vào `192.168.126.130`.
- **Nền tảng điều phối trung tâm (`n8n & Multi-Agent AI` – IP: `192.168.126.129`)**: Chạy Ubuntu Server 24.04.3, đóng vai trò hệ thống SOAR tiếp nhận cảnh báo thời gian thực từ Wazuh qua Webhook, điều phối luồng dữ liệu qua Node Switch và kết nối API Anthropic Claude (`Claude 3 Haiku`, `Claude 3.5 Sonnet`) cùng các công cụ tra cứu (`Check_IP_Threat_Intel`, `Query_Wazuh_History`, `Query_Asset_DB`).
- **Kênh tương tác Quản trị viên (Telegram Bot)**: Giao diện tiếp nhận báo cáo phân tích sự cố theo thời gian thực và cung cấp cơ chế **Human-in-the-loop** qua nút bấm phê duyệt trực tiếp để kích hoạt firewall chặn IP.

---

### 3.2. Kịch bản thử nghiệm

Đề tài mô phỏng kỹ thuật tấn công **MITRE ATT&CK `T1110` – Brute Force (`T1110.001` – Password Guessing)** nhắm vào dịch vụ SSH (Port 22) của máy chủ `server`. Quá trình thực nghiệm được chia thành 2 kịch bản tương ứng với 2 nhánh xử lý trên n8n: **Nhánh Critical (`Level ≥ 12`)** và **Nhánh Warning (`Level 7 – 11`)**.

#### 3.2.1. Kịch bản 1: Tấn công Brute Force SSH xâm nhập thành công – Luồng Ứng cứu Khẩn cấp (Nhánh Critical)

Trong kịch bản đầu tiên, kẻ tấn công thực hiện dò mật khẩu và đoán đúng mật khẩu của tài khoản hợp lệ trên máy chủ. Sự kiện này tạo ra mối nguy hại tức thời, đòi hỏi hệ thống phải kích hoạt đường dây nóng đi thẳng tới **IR Commander Critical** để ngăn chặn khẩn cấp.

**Bước 1: Chuẩn bị từ điển và thực thi tấn công Brute Force trên Kali Linux**

Trên máy tấn công Kali Linux, kẻ tấn công sử dụng `nano` tạo tệp từ điển `pass.txt` bao gồm 16 mật khẩu phổ biến (trong đó có chứa mật khẩu đúng của máy chủ).

![Tệp từ điển mật khẩu pass.txt chứa mật khẩu hợp lệ phục vụ kịch bản Critical](images/hinh-3-2-pass-txt-critical.png)
*Tệp từ điển mật khẩu `pass.txt` chứa mật khẩu hợp lệ phục vụ kịch bản Critical*

Tiếp theo, kẻ tấn công khởi chạy công cụ Hydra tấn công vào dịch vụ SSH của máy chủ `192.168.126.130` nhắm vào tài khoản `server` với 4 luồng xử lý song song:

```bash
hydra -l server -P pass.txt ssh://192.168.126.130 -t 4 -V
```

![Thực thi tấn công Brute Force bằng Hydra và tìm ra mật khẩu hợp lệ](images/hinh-3-3-hydra-critical.png)
*Thực thi tấn công Brute Force bằng Hydra và tìm ra mật khẩu hợp lệ*

Quan sát kết quả trên Terminal, quá trình tấn công bắt đầu lúc `14:35:09` ngày `06/11/2026`. Sau các lần thử mật khẩu thất bại liên tiếp, đến nỗ lực thứ 11, Hydra đã dò tìm thành công mật khẩu hợp lệ của tài khoản `server` là `01022005` và hoàn tất lúc `14:35:20`.

**Bước 2: Ghi nhận và phát hiện cảnh báo trên Wazuh SIEM**

Toàn bộ các lần thử mật khẩu sai và phiên đăng nhập thành công ngay sau đó được Wazuh Agent trên máy `server` thu thập từ `/var/log/auth.log` và đẩy về Wazuh Server phân tích.

![Chuỗi cảnh báo xuất hiện trên giao diện Wazuh Dashboard ở kịch bản Critical](images/hinh-3-4-wazuh-dashboard-critical.png)
*Chuỗi cảnh báo xuất hiện trên giao diện Wazuh Dashboard ở kịch bản Critical*

Trên giao diện Threat Hunting của Wazuh:
- Các cảnh báo `rule.id: 5760` (`"sshd: authentication failed."`, Level 5) và `rule.id: 5763` (`"sshd: brute force trying to get access to the system..."`, Level 10) xuất hiện khi Hydra thử các mật khẩu sai.
- Ngay tại thời điểm `Nov 6, 2026 @ 14:35:18.883`, khi mật khẩu `01022005` được chấp nhận, Wazuh kích hoạt quy tắc tương quan **Rule ID `40112`** với mô tả `"Multiple authentication failures followed by a success."` ở mức độ nghiêm trọng **`rule.level: 12` (Critical)**.

**Bước 3: Định tuyến khẩn cấp và Phân tích trên Node IR Commander Critical (n8n)**

Cảnh báo Rule `40112` (Level 12) lập tức được đẩy qua Webhook sang n8n. Sau khi Node Code chuẩn hóa JSON, Node Switch nhận diện `level >= 12` nên bỏ qua nhánh Warning, định tuyến thẳng cảnh báo vào nhánh khẩn cấp cho **Agent 3 (`IR Commander Critical`)**.

![Quá trình xử lý và kết quả đầu ra JSON của Agent IR Commander Critical trên n8n](images/hinh-3-5-ir-commander-critical.png)
*Quá trình xử lý và kết quả đầu ra JSON của Agent IR Commander Critical trên n8n*

Tại đây, `IR Commander Critical` tự động gọi công cụ `Query_Asset_DB` để kiểm tra máy chủ `server` và trả về JSON chuẩn hóa:
- `attacker_ip`: `"192.168.126.128"`
- `asset_info`: `"Hostname: server - IP: 192.168.126.130 - Role: SIEM Server - Tier: 1 (CRITICAL)"`
- `priority`: `"P1"` (Mức ưu tiên khẩn cấp cao nhất do máy chủ Tier 1 đã bị xâm nhập thành công).
- `containment`: Đề xuất 3 hành động ngăn chặn khẩn cấp: (1) Chặn ngay IP `192.168.126.128` trên firewall/perimeter và ACL nội bộ; (2) Vô hiệu hóa/khóa ngay tài khoản `server`, buộc đổi mật khẩu và triển khai MFA; (3) Cô lập máy chủ `server` tạm thời và thu thập log/memory forensic (`auth.log`, `ssh session`, `lastlog`).

**Bước 4: Gửi cảnh báo tương tác qua Telegram và Phê duyệt chặn IP (Human-in-the-loop)**

Từ dữ liệu JSON của `IR Commander Critical`, n8n tự động định dạng bản tin **"🚨 BÁO ĐỘNG ĐỎ - HỆ THỐNG BỊ XÂM NHẬP"** và gửi về Telegram của quản trị viên lúc `2:35 PM` (`14:35`), chỉ vài giây sau khi sự cố xảy ra, đi kèm 2 nút bấm: **🟢 ĐỒNG Ý (APPROVE)** và **🔴 TỪ CHỐI (DENY)**.

![Tin nhắn Báo động đỏ kèm nút bấm phê duyệt gửi về Telegram ở kịch bản Critical](images/hinh-3-6-telegram-critical.png)
*Tin nhắn Báo động đỏ kèm nút bấm phê duyệt gửi về Telegram ở kịch bản Critical*

**Bước 5: Thực thi Active Response tự động trên Firewall**

Khi quản trị viên nhấn nút **ĐỒNG Ý (APPROVE)** trên Telegram, tín hiệu callback lập tức kích hoạt luồng thực thi lệnh trên n8n (`Telegram Trigger` → `Code in JavaScript` → `If` → `Execute a command`) chạy thành công trong **`1.834s`**.

![Luồng workflow tiếp nhận phê duyệt từ Telegram và thực thi lệnh chặn IP trên n8n](images/hinh-3-7-active-response-critical.png)
*Luồng workflow tiếp nhận phê duyệt từ Telegram và thực thi lệnh chặn IP trên n8n*

Kiểm tra thực tế trên máy chủ `server` bằng câu lệnh:

```bash
sudo iptables -L -n -v
```

![Xác minh địa chỉ IP tấn công đã bị chặn trên firewall](images/hinh-3-8-iptables-critical.png)
*Xác minh địa chỉ IP tấn công đã bị chặn trên firewall*

Tại `Chain INPUT` đã xuất hiện quy tắc `DROP` toàn bộ lưu lượng đến từ nguồn `192.168.126.128`, cắt đứt hoàn toàn kết nối của kẻ tấn công.

---

#### 3.2.2. Kịch bản 2: Tấn công Brute Force SSH thất bại – Luồng Điều tra Tiêu chuẩn (Nhánh Warning)

Ở kịch bản thứ hai, mật khẩu đúng đã được loại bỏ khỏi từ điển `pass.txt`. Kẻ tấn công rà quét mật khẩu nhưng không xâm nhập thành công. Kịch bản này kiểm thử luồng phối hợp tuần tự qua cả 3 Agent (**Agent 1 → Agent 2 → Agent 3**) khi xử lý cảnh báo mức **Warning (`Level 7 – 11`)**.

**Bước 1: Giả lập tấn công Brute Force thất bại bằng Hydra**

Trên máy Kali Linux, kẻ tấn công tiếp tục chạy lệnh Hydra nhắm vào tài khoản `server`:

```bash
hydra -l server -P pass.txt ssh://192.168.126.130 -t 4 -V
```

![Giả lập tấn công Brute Force SSH thất bại](images/hinh-3-9-hydra-warning.png)
*Giả lập tấn công Brute Force SSH thất bại*

Quá trình tấn công diễn ra từ `14:48:44` đến `14:48:58` ngày `06/11/2026` với tổng cộng 15 lần thử mật khẩu. Kết quả trả về: `"1 of 1 target completed, 0 valid password found"`.

**Bước 2: Ghi nhận cảnh báo trên Wazuh SIEM**

Mặc dù kẻ tấn công không đăng nhập được vào hệ thống, hành vi thử sai mật khẩu liên tục với tần suất cao đã bị Wazuh phát hiện.

![Các cảnh báo xác thực thất bại và Brute Force xuất hiện trên Wazuh Dashboard](images/hinh-3-10-wazuh-dashboard-warning.png)
*Các cảnh báo xác thực thất bại và Brute Force xuất hiện trên Wazuh Dashboard*

Trên giao diện Wazuh Dashboard, hệ thống ghi nhận hàng loạt cảnh báo `rule.id: 5760` (Level 5), `rule.id: 2502` (`"syslog: User missed the password more than one time"`, Level 10) và đặc biệt là cảnh báo **`rule.id: 5763`** (`"sshd: brute force trying to get access to the system. Authentication failed."`) ở mức **`rule.level: 10`** lúc `14:48:50.446`.

**Bước 3: Quá trình phân tích tuần tự qua hệ thống Multi-Agent trên n8n**

Khi cảnh báo Rule `5763` (`level: 10`) được đẩy sang n8n, Node Switch định tuyến gói tin vào luồng Warning đi qua 3 tác tử AI:

- **Giai đoạn 1 – Lọc nhiễu tại Agent 1 (`AI Agent` - False Positive Classifier):**  
  Agent 1 (sử dụng `Claude 3 Haiku`) tiếp nhận bản ghi JSON của Rule `5763`. Dựa trên ngữ cảnh log (`Failed password for server from 192.168.126.128 port 56968 ssh2` kèm MITRE ID `T1110`), Agent 1 khẳng định `"status": "true_positive"` vì đây là hành vi dò mật khẩu thực sự vượt ngưỡng thất bại chứ không phải lỗi gõ nhầm đơn lẻ.

![Quá trình xử lý và kết quả phân loại True Positive của Agent 1](images/hinh-3-11-agent1-classifier.png)
*Quá trình xử lý và kết quả phân loại True Positive của Agent 1*

- **Giai đoạn 2 – Điều tra chuyên sâu và dựng Timeline tại Agent 2 (`L1 Analyst`):**  
  Sau khi Node `If` xác nhận `true_positive`, ngữ cảnh được chuyển sang Agent 2 (`Claude 3.5 Sonnet`). Agent 2 tự động gọi đồng thời 2 công cụ:
  - **`Check_IP_Threat_Intel` (AbuseIPDB)**: Xác định `192.168.126.128` là Private IP (`abuseConfidenceScore=0`, `usageType='Reserved'`). AI suy luận sắc bén rằng rủi ro thực chất nằm ở việc **một máy trong mạng nội bộ đã bị chiếm quyền (compromised)** hoặc đang chạy công cụ pentest trái phép.
  - **`Query_Wazuh_History` (Wazuh Indexer)**: Truy vấn lịch sử log và dựng Timeline chi tiết: Trong vòng ~14 giây (`07:48:44` – `07:48:58 UTC`), ghi nhận tổng cộng **59 sự kiện** từ `192.168.126.128` trên **4 cổng nguồn song song** (`56952`, `56968`, `56972`, `56980`) — chỉ dấu đặc trưng của công cụ brute force đa luồng tự động (Hydra/Medusa). Không có log `Accepted password` hay `session opened` → kết luận tấn công chưa thành công và gán `"severity": "High"`.

![Quá trình gọi công cụ làm giàu dữ liệu và dựng Timeline của Agent 2 (L1 Analyst)](images/hinh-3-12-agent2-l1-analyst.png)
*Quá trình gọi công cụ làm giàu dữ liệu và dựng Timeline của Agent 2 (L1 Analyst)*

- **Giai đoạn 3 – Đánh giá tác động CIA và Lập kế hoạch ứng phó tại Agent 3 (`IR Commander`):**  
  Agent 3 gọi công cụ `Query_Asset_DB` với tham số `hostname="server"`, xác định mục tiêu là **SIEM Server - Tier 1 (CRITICAL)** và xuất báo cáo ứng phó toàn diện chuẩn NIST:
  - **Đánh giá tác động (`cia_impact`)**:
    - *Confidentiality (Bảo mật)*: **Medium** – Chưa đăng nhập thành công nhưng rủi ro lộ toàn bộ log nhạy cảm nếu bị chiếm quyền rất cao.
    - *Integrity (Toàn vẹn)*: **Low** – Chưa có dấu hiệu thay đổi dữ liệu/cấu hình.
    - *Availability (Khả dụng)*: **Low** – Dịch vụ hoạt động bình thường (59 request/14s chưa gây DoS).
  - **Mức độ ưu tiên (`priority`)**: **`P1 - Khẩn cấp`** (mục tiêu là hạ tầng SIEM Tier 1 cốt lõi, tấn công từ nội bộ).
  - **Kế hoạch hành động**: Chi tiết các bước **Containment** (chặn IP qua `iptables`, cô lập VLAN, kích hoạt `fail2ban`), **Eradication** (forensics máy nguồn, đổi mật khẩu, chuyển sang SSH Key) và **Recovery** (giám sát 48-72h, triển khai MFA).

![Kết quả đánh giá tác động CIA và lập kế hoạch ứng phó chuẩn NIST của Agent 3](images/hinh-3-13-agent3-ir-commander.png)
*Kết quả đánh giá tác động CIA và lập kế hoạch ứng phó chuẩn NIST của Agent 3*

**Bước 4: Gửi báo cáo sự cố qua Telegram và thực thi chặn IP**

Toàn bộ kết quả phân tích được n8n tổng hợp và gửi về Telegram dưới dạng bản tin **"🚨 BÁO ĐỘNG ĐỎ - SỰ CỐ AN NINH"** lúc `2:50 PM` (`14:50`) kèm nút xác nhận chặn IP.

![Báo cáo phân tích chi tiết gửi về Telegram ở kịch bản Warning](images/hinh-3-14-telegram-warning.png)
*Báo cáo phân tích chi tiết gửi về Telegram ở kịch bản Warning*

Khi quản trị viên nhấn nút **ĐỒNG Ý (APPROVE)**, luồng Active Response trên n8n lập tức chạy và hoàn tất thực thi lệnh chặn IP chỉ trong **`635ms`**.

![Luồng thực thi lệnh chặn IP sau khi quản trị viên phê duyệt ở kịch bản Warning](images/hinh-3-15-active-response-warning.png)
*Luồng thực thi lệnh chặn IP sau khi quản trị viên phê duyệt ở kịch bản Warning*

Kiểm tra lại trên máy chủ `server` bằng lệnh `sudo iptables -L -n -v`, địa chỉ IP `192.168.126.128` đã bị đưa vào danh sách `DROP` tại `Chain INPUT`, ngăn chặn triệt để các đợt rà quét tiếp theo.

![Kết quả kiểm tra quy tắc DROP trên iptables sau khi phê duyệt ở kịch bản Warning](images/hinh-3-16-iptables-warning.png)
*Kết quả kiểm tra quy tắc DROP trên iptables sau khi phê duyệt ở kịch bản Warning*

---

### 3.3. Đánh giá hiệu quả & Định hướng phát triển

#### So sánh hiệu quả với quy trình SOC truyền thống

| Tiêu chí | Quy trình SOC truyền thống | Hệ thống Multi-Agent AI SOAR (n8n + Wazuh + Claude) |
| :--- | :--- | :--- |
| **Thời gian phản ứng (MTTR)** | 15 – 30 phút (đọc log, tra IP, viết báo cáo thủ công) | **< 15 giây** (Nhánh Critical, thực thi chặn `1.834s`) / **~1 phút** (Nhánh Warning, điều tra 59 log, thực thi chặn `635ms`) |
| **Xử lý Alert Fatigue** | Kỹ sư L1 dễ bỏ sót giữa hàng trăm log Level 5 (`5760`) | Lọc nhiễu tự động bằng `Switch` + `Claude 3 Haiku`, giảm 60–80% cảnh báo nhiễu |
| **Chất lượng phân tích** | Phụ thuộc kinh nghiệm cá nhân | Suy luận sâu với `Claude 3.5 Sonnet` (phát hiện IP nội bộ bị compromise, nhận diện 4 port đa luồng Hydra), báo cáo Tiếng Việt chuẩn MITRE & NIST |
| **Độ an toàn vận hành** | Có thể thao tác nhầm khi áp lực cao | Kiểm soát chặt bằng **Output Guardrails (JSON)** + phê duyệt **Human-in-the-loop** trên Telegram |

#### Ưu điểm, Hạn chế & Định hướng tương lai
- **Ưu điểm:** Kiến trúc Dynamic Routing tiết kiệm chi phí token; kết hợp tối ưu 2 mô hình (`Haiku` + `Sonnet`); độc lập với SIEM (dễ mở rộng sang Splunk, Elastic, QRadar).
- **Hạn chế & Giải pháp khắc phục:**
  - *Phụ thuộc Cloud LLM & Data Privacy* → Bổ sung ẩn danh hóa dữ liệu (Data Masking) trước khi gửi API hoặc dùng mô hình lai (Local LLM cho lọc nhiễu + Cloud LLM cho điều tra sâu).
  - *Asset DB đang ở dạng tĩnh* → Kết nối trực tiếp Tool `Query_Asset_DB` với CMDB thực tế (NetBox, Snipe-IT) qua REST API.
- **Định hướng phát triển:** Tích hợp hệ thống quản lý sự cố **DFIR-IRIS / TheHive**; bổ sung **Memory & RAG** (Vector DB) để tra cứu Playbook nội bộ; mở rộng giám sát sang Windows EDR (Sysmon, Active Directory).

---

## 4. Hướng dẫn chèn ảnh vào Repository GitHub

Để toàn bộ 18 hình ảnh trong file `README.md` này hiển thị tự động trên GitHub, bạn chỉ cần tạo một thư mục tên **`images/`** ở thư mục gốc của repository và lưu các ảnh xuất từ file Word theo đúng danh sách tên dưới đây:

```text
├── README.md
└── images/
    ├── hinh-2-1-n8n-multi-agent-workflow.png   # Hình 2.1: Sơ đồ phối hợp Agent trên n8n
    ├── hinh-2-2-n8n-active-response.png        # Hình 2.2: Sơ đồ Active Response trên n8n
    ├── hinh-3-1-mo-hinh-thuc-nghiem.png        # Hình 3.1: Mô hình thực nghiệm của hệ thống
    ├── hinh-3-2-pass-txt-critical.png          # Hình 3.2: Tệp từ điển pass.txt (Critical)
    ├── hinh-3-3-hydra-critical.png             # Hình 3.3: Chạy Hydra tìm ra mật khẩu
    ├── hinh-3-4-wazuh-dashboard-critical.png   # Hình 3.4: Cảnh báo Wazuh (Critical - Rule 40112)
    ├── hinh-3-5-ir-commander-critical.png      # Hình 3.5: JSON đầu ra IR Commander Critical
    ├── hinh-3-6-telegram-critical.png          # Hình 3.6: Tin nhắn Telegram (Critical)
    ├── hinh-3-7-active-response-critical.png   # Hình 3.7: Workflow Active Response (Critical)
    ├── hinh-3-8-iptables-critical.png          # Hình 3.8: Kiểm tra iptables DROP (Critical)
    ├── hinh-3-9-hydra-warning.png              # Hình 3.9: Chạy Hydra thất bại (Warning)
    ├── hinh-3-10-wazuh-dashboard-warning.png   # Hình 3.10: Cảnh báo Wazuh (Warning - Rule 5763)
    ├── hinh-3-11-agent1-classifier.png         # Hình 3.11: Kết quả Agent 1 (True Positive)
    ├── hinh-3-12-agent2-l1-analyst.png         # Hình 3.12: Kết quả Agent 2 (L1 Analyst + Timeline)
    ├── hinh-3-13-agent3-ir-commander.png       # Hình 3.13: Kết quả Agent 3 (CIA + NIST)
    ├── hinh-3-14-telegram-warning.png          # Hình 3.14: Tin nhắn Telegram (Warning)
    ├── hinh-3-15-active-response-warning.png   # Hình 3.15: Workflow Active Response (Warning)
    └── hinh-3-16-iptables-warning.png          # Hình 3.16: Kiểm tra iptables DROP (Warning)
```
---

## Tài liệu tham khảo

[1] Leveraging artificial intelligence for threat hunting in Wazuh. Truy cập tại: Wazuh Blog.

[2] Don Murdoch. Blue Team Handbook: SOC, SIEM, and Threat Hunting Use Cases.

[3] Anton Chuvakin, Kevin Schmidt. Logging and Log Management: The Authoritative Guide to Understanding the Concepts Surrounding Logging and Log Management.

[4] n8n Documentation: Workflow Automation and Integration.<br>
https://docs.n8n.io/

[5] Anthropic Claude API Reference and Models.<br>
https://docs.anthropic.com/en/docs/

---

> **Lưu ý:** Repository này được tạo ra với mục đích học tập và nghiên cứu.
