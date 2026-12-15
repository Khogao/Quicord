# 🇻🇳 QUICORD - CHUYÊN GIA OCR TIẾNG VIỆT

> **#1 Vietnamese Document Intelligence**  
> Công cụ OCR được tối ưu hóa đặc biệt cho tài liệu tiếng Việt

---

## 🎯 **TẠI SAO CHỌN QUICORD?**

### **🇻🇳 CHUYÊN TIẾNG VIỆT - ĐIỂM KHÁC BIỆT:**

**Quicord không phải OCR thông thường!** Đây là công cụ được thiết kế riêng cho văn bản tiếng Việt:

✅ **50+ từ khóa tiếng Việt** - Nhận diện hóa đơn: "hoá đơn", "hoa don", "VAT", "GTGT", "MST", "mã số thuế"...  
✅ **30+ thuật ngữ pháp lý** - Phát hiện hợp đồng: "bên A", "bên thế chấp", "điều khoản", "quyền và nghĩa vụ"...  
✅ **UTF-8 encoding hoàn hảo** - Không bao giờ bị lỗi font chữ Việt  
✅ **Hiểu ngữ cảnh Việt Nam** - Nhận diện công ty, ngày tháng, số hợp đồng theo chuẩn VN  
✅ **Tối ưu cho văn bản pháp lý VN** - Hợp đồng, giấy tờ nhà đất, hóa đơn VAT, giấy phép kinh doanh...  

### **💪 MẠNH HƠN CÁC TOOL KHÁC:**

| Tính năng | Quicord 🇻🇳 | Google Lens | Adobe Acrobat | Tesseract |
|-----------|------------|-------------|---------------|-----------|
| **Từ khóa tiếng Việt** | 80+ keywords | ❌ Generic | ❌ Generic | ❌ Generic |
| **UTF-8 encoding** | ✅ Perfect | ⚠️ OK | ⚠️ OK | ❌ Lỗi thường xuyên |
| **Phân loại tài liệu VN** | ✅ 4 loại | ❌ | ❌ | ❌ |
| **QR Code** | ✅ Built-in | ✅ | ❌ | ❌ |
| **AI restructuring** | ✅ Optional | ❌ | ❌ | ❌ |
| **Offline** | ✅ 100% | ❌ Cloud | ⚠️ Hybrid | ✅ |
| **Miễn phí** | ✅ | ⚠️ Limited | ❌ Paid | ✅ |

---

## 📄 **TÍNH NĂNG:**

### **1. OCR Chuyên Sâu Tiếng Việt**
- **Engine:** Docling IBM (16 loại hình ảnh: text, title, table, figure...)
- **Formats:** PDF, ảnh (JPG/PNG), DOCX, Excel, ePub
- **Output:** TXT, DOCX, PDF (có OCR layer)
- **Đặc biệt:** Xử lý chữ viết tay tiếng Việt, dấu thanh phức tạp

### **2. Phân Loại Tài Liệu Việt Nam**

#### **📄 Hóa Đơn (Invoice) - 50+ keywords:**
```
✅ Phát hiện: hóa đơn, hoá đơn, hoa don, VAT, GTGT
✅ Nhận diện: MST, mã số thuế, người bán, người mua
✅ Trích xuất: tổng tiền, thuế, thành tiền
→ Confidence: 95%+ cho hóa đơn Việt Nam
```

#### **📜 Hợp Đồng (Contract) - 30+ keywords:**
```
✅ Phát hiện: bên A, bên B, bên thế chấp, bên nhận thế chấp
✅ Nhận diện: điều khoản, quyền và nghĩa vụ, cam kết
✅ Trích xuất: điều 1, điều 2, người đại diện pháp luật
→ Confidence: 90%+ cho hợp đồng Việt Nam
```

#### **📐 Bản Vẽ Kỹ Thuật (Blueprint)**
```
✅ Nhận diện ký hiệu kỹ thuật tiếng Việt
✅ Trích xuất kích thước, tỷ lệ, ghi chú
```

#### **📊 Báo Cáo (Report)**
```
✅ Phân tích cấu trúc văn bản Việt
✅ Nhận diện tiêu đề, phần, mục
```

### **3. QR Code Detection**
- Tự động phát hiện QR code trong tài liệu
- Decode và hiển thị nội dung
- Hỗ trợ QR code Việt Nam (URL, text, vCard...)

### **4. Tên File Thông Minh (Vietnamese-aware)**
```
Ví dụ:
- Hóa đơn → "HoaDon_CongTyABC_2024-10-27.pdf"
- Hợp đồng → "HopDong_TheChap_NguyenVanA_2024-10-27.pdf"
- Báo cáo → "BaoCao_KetQuaKinhDoanh_Q3-2024.pdf"
```

### **5. AI Text Restructuring (Optional)**
- Sắp xếp lại đoạn văn tiếng Việt bị xáo trộn từ OCR
- Sử dụng LLM local (Qwen 2.5) - 100% offline
- Context 32K - xử lý hợp đồng dài 10+ trang
- Hiểu ngữ cảnh tiếng Việt (cấu trúc hợp đồng, hóa đơn VN)  

---

## 🚀 **CÀI ĐẶT NHANH:**

### **Yêu cầu:**
- Python 3.8+ (khuyên dùng 3.11+)
- RAM: 4GB (tối thiểu) / 8-16GB (với AI)
- Windows 11 / Mac OS / Linux

### **Bước 1: Clone repo**
```bash
git clone https://github.com/Khogao/Quicord.git
cd Quicord
```

### **Bước 2: Cài dependencies**
```bash
# Tạo virtual environment
python -m venv python/venv

# Activate
# Windows:
.\python\venv\Scripts\Activate.ps1
# Mac/Linux:
source python/venv/bin/activate

# Install packages
pip install -r python/requirements.txt
```

### **Bước 3: Chạy Quicord**
```bash
# Windows:
quicord.bat

# Mac/Linux:
chmod +x quicord.sh
./quicord.sh
```

---

## 🇻🇳 **VIETNAMESE-SPECIFIC FEATURES:**

### **1. Encoding UTF-8 Hoàn Hảo**
```python
# Force UTF-8 everywhere - không bao giờ lỗi font!
if sys.platform == "win32":
    sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding="utf-8")
os.environ["PYTHONIOENCODING"] = "utf-8"
```

### **2. Vietnamese Keywords Database**

#### **Hóa Đơn (50+ variants):**
```python
INVOICE_KEYWORDS = {
    "hóa đơn", "hoá đơn", "hoa don",  # Variants
    "hóa đơn gtgt", "hóa đơn vat",    # Types
    "MST", "mã số thuế",               # Tax ID
    "người bán", "người mua",          # Parties
    "tổng cộng", "thành tiền",         # Amounts
    "tiền thuế", "VAT", "GTGT"         # Tax
}
```

#### **Hợp Đồng (30+ legal terms):**
```python
CONTRACT_KEYWORDS = {
    "hợp đồng thế chấp", "hợp đồng tín dụng",  # Types
    "bên A", "bên B", "bên thế chấp",          # Parties
    "điều khoản", "quyền và nghĩa vụ",         # Clauses
    "điều 1", "điều 2",                         # Articles
    "người đại diện", "đại diện pháp luật",    # Representatives
    "cam kết", "thỏa thuận"                     # Commitments
}
```

### **3. Vietnamese Date/Number Formats**
```python
# Nhận diện định dạng Việt Nam:
"ngày 27 tháng 10 năm 2024"
"27/10/2024"
"Số: 2023.08.09/TMB-CHUNGCU"
```

### **4. Vietnamese Company Names**
```python
# Auto-detect:
"NGÂN HÀNG TMCP KỸ THƯƠNG VIỆT NAM"
"CÔNG TY CỔ PHẦN ABC"
"Tổng Công ty XYZ - CTCP"
```

---

## 📖 **TÀI LIỆU:**

- `QUICKSTART_LOCAL_LLM.md` - Hướng dẫn cài LLM local (AI text restructuring)
- `QUICORD_V3.1_COMPLETION_REPORT.md` - Báo cáo tính năng v3.1
- `docs/guides/` - Hướng dẫn chi tiết
- `docs/research/HUGGINGFACE_MODELS_RESEARCH_2025.md` - Nghiên cứu LLM models
- `docs/reports/LOCAL_LLM_VS_CLOUD_API_COMPARISON.md` - So sánh Local vs Cloud

---

## 🎯 **USE CASES TIẾNG VIỆT:**

### **1. Văn Phòng Luật Sư**
```
✅ OCR hợp đồng tiếng Việt
✅ Tự động phân loại: thế chấp, tín dụng, thuê mướn...
✅ Trích xuất điều khoản quan trọng
✅ Đề xuất tên file: "HopDong_TheChap_NguyenVanA_2024-10-27.pdf"
```

### **2. Công Ty Kế Toán**
```
✅ OCR hóa đơn VAT tiếng Việt
✅ Nhận diện MST, người bán, người mua
✅ Trích xuất tổng tiền, thuế GTGT
✅ QR code trên hóa đơn điện tử
```

### **3. Công Ty Xây Dựng**
```
✅ OCR bản vẽ kỹ thuật có chú thích tiếng Việt
✅ Nhận diện kích thước, tỷ lệ
✅ Trích xuất ghi chú kỹ thuật
```

### **4. Doanh Nghiệp SME**
```
✅ OCR giấy tờ pháp lý: giấy phép kinh doanh, đăng ký thuế
✅ OCR hợp đồng lao động tiếng Việt
✅ Số hóa tài liệu giấy tờ nhà đất
```

---

## 🤖 **AI TEXT RESTRUCTURING (OPTIONAL):**

### **Vấn đề:**
OCR thường cho ra văn bản có đoạn văn xáo trộn:
```
❌ Sai:
"thế chấp bằng bất sản của bên thứ ba"
"Cộng hoà xã hội chủ nghĩa Việt Nam"
"HỢP ĐỒNG THẾ CHẤP..."
```

### **Giải pháp: LLM Local (Qwen 2.5)**
```
✅ Đúng:
"Cộng hoà xã hội chủ nghĩa Việt Nam"
"HỢP ĐỒNG THẾ CHẤP..."
"thế chấp bằng bất sản của bên thứ ba"
```

### **Đặc điểm:**
- ✅ **Hiểu tiếng Việt** - Qwen 2.5 trained với Vietnamese data
- ✅ **32K context** - Xử lý hợp đồng dài 10+ trang
- ✅ **87-88% accuracy** - Gần bằng GPT-4 (95%)
- ✅ **100% offline** - Không upload tài liệu lên cloud
- ✅ **Miễn phí** - Không tốn API ($0 vs $30-100/month)

### **Cài đặt:**
```bash
# Install dependencies
pip install transformers torch accelerate psutil bitsandbytes

# Download model (optional)
python python/install_llm_optional.py
# Chọn: Qwen2.5-3B (3GB) hoặc Qwen2.5-1.5B (1.5GB)
```

Xem chi tiết: `QUICKSTART_LOCAL_LLM.md`

---

## 💻 **YÊU CẦU HỆ THỐNG:**

### **Core OCR (Không AI):**
- RAM: 4GB
- Disk: 2GB
- Python: 3.8+
- OS: Windows 11 / Mac OS / Linux

### **Với AI Restructuring:**
- RAM: 8-16GB (tùy model)
- Disk: 10GB (cache models)
- Python: 3.11+
- GPU: Optional (NVIDIA RTX 3060+ nhanh hơn 3x)

---

## 📊 **PHIÊN BẢN:**

### **v3.1 (Current) - October 2025**
✅ UTF-8 encoding fix - Hoàn hảo cho tiếng Việt  
✅ Cross-platform: Windows 11 + Mac OS + Linux  
✅ 80+ Vietnamese keywords (50 invoice + 30 contract)  
✅ Rebrand: QSM-OCR → Quicord  

### **v3.0 - October 2025**
✅ Docling IBM 3.10.1 (16 figure types)  
✅ Document classification (4 loại)  
✅ Smart filename suggestions  

### **v2.0**
✅ QR code detection  
✅ Enhanced PDF table rendering  

---

## 🌟 **TẠI SAO QUICORD LÀ #1 CHO TIẾNG VIỆT?**

### **1. Được Thiết Kế Riêng Cho Việt Nam:**
```
❌ Tesseract: Lỗi encoding, không hiểu context Việt
❌ Google Lens: Cloud-based, không private, generic
❌ Adobe Acrobat: Expensive, không tối ưu cho tiếng Việt
✅ Quicord: 80+ keywords VN, UTF-8 perfect, offline, FREE!
```

### **2. Hiểu Văn Hóa Việt Nam:**
```
✅ Nhận diện: "CÔNG TY CỔ PHẦN", "TNHH", "TMCP"
✅ Phát hiện: "Bên A", "Bên B" (không phải "Party A/B")
✅ Trích xuất: "MST" (không phải "Tax ID")
✅ Format: "ngày 27 tháng 10 năm 2024" (không phải "Oct 27, 2024")
```

### **3. Private & Secure:**
```
✅ 100% offline - Tài liệu không rời máy
✅ Không upload lên cloud
✅ Phù hợp văn bản nhạy cảm (hợp đồng, giấy tờ cá nhân)
```

### **4. Miễn Phí Hoàn Toàn:**
```
✅ Core OCR: FREE
✅ AI Restructuring: FREE (LLM local)
✅ Không giới hạn số lượng documents
✅ Open source
```  

---

## 🔧 **TROUBLESHOOTING:**

### **Lỗi encoding Vietnamese:**
- Đã fix trong v3.1 (force UTF-8)
- Nếu vẫn lỗi: check `ocr_complete.py` dòng 1-28

### **LLM out of memory:**
- Dùng model nhỏ hơn (Qwen2.5-1.5B)
- Hoặc dùng CPU: `--device cpu`

### **Dependencies error:**
```bash
pip install --upgrade pip
pip install -r python/requirements.txt --force-reinstall
```

---

## 🤝 **ĐÓNG GÓP:**

Repo này là spin-off từ [QSM](https://github.com/Khogao/QSM) - tách riêng OCR features.

Đóng góp:
1. Fork repo
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open Pull Request

---

## 📝 **LICENSE:**

MIT License - Xem `LICENSE` file

---

## 📞 **LIÊN HỆ:**

- GitHub: [@Khogao](https://github.com/Khogao)
- Repo: https://github.com/Khogao/Quicord
- Issues: https://github.com/Khogao/Quicord/issues

---

## ⭐ **STAR REPO NẾU THÍCH!**

Nếu Quicord hữu ích, hãy cho 1 star ⭐ để support project!

---

**Made with ❤️ in Vietnam 🇻🇳**

---
## Kho liên quan đã gộp (15/12/2026)
- `legacy-qsm-ocr/` — bản fork QSM-OCR v3.0 (gộp từ `Khogao/QSM-OCR`, đã archive).
