# 🇻🇳 QUICORD - QUICK OCR DOCUMENTS

> **Vietnamese Document Intelligence với AI**  
> OCR + QR Code + Phân loại tài liệu + Sắp xếp văn bản thông minh

---

## 📄 **GIỚI THIỆU:**

**Quicord** (Quick + OCR + Documents) là công cụ OCR thông minh cho tài liệu tiếng Việt:

✅ **OCR chất lượng cao** - Docling IBM (16 loại hình ảnh)  
✅ **Nhận diện QR Code** - Tự động phát hiện và decode  
✅ **Phân loại tài liệu** - Hóa đơn, hợp đồng, bản vẽ kỹ thuật...  
✅ **Tên file thông minh** - Tự động đề xuất dựa trên nội dung  
✅ **Sắp xếp văn bản AI** - Fix thứ tự đoạn văn bị xáo trộn (optional)  

---

## 🚀 **CÀI ĐẶT NHANH:**

### **Bước 1: Clone repo**
```bash
git clone https://github.com/Khogao/Quicord.git
cd Quicord
```

### **Bước 2: Cài dependencies**
```bash
# Tạo virtual environment
python -m venv python/venv

# Activate (Windows)
.\python\venv\Scripts\Activate.ps1

# Install packages
pip install -r python/requirements.txt
```

### **Bước 3: Chạy Quicord**
```bash
# Windows
quicord.bat

# Mac/Linux
chmod +x quicord.sh
./quicord.sh
```

---

## 💡 **TÍNH NĂNG:**

### **1. OCR Tài Liệu (Core)**
- Hỗ trợ: PDF, ảnh (JPG/PNG), DOCX, Excel, ePub
- Engine: Docling IBM với 16 loại hình ảnh
- Xuất: TXT, DOCX, PDF (có OCR layer)

### **2. QR Code Detection**
- Tự động phát hiện QR code trong tài liệu
- Decode và hiển thị nội dung
- Lưu vào metadata

### **3. Phân Loại Tài Liệu**
- **Hóa đơn:** 50+ từ khóa (hóa đơn, VAT, MST...)
- **Hợp đồng:** 30+ thuật ngữ pháp lý (bên A, điều khoản...)
- **Bản vẽ kỹ thuật:** Nhận diện ký hiệu kỹ thuật
- **Báo cáo:** Phân tích cấu trúc văn bản

### **4. Tên File Thông Minh**
Tự động đề xuất tên file dựa trên:
- Loại tài liệu
- Ngày tháng
- Tên công ty/người
- Số hợp đồng/hóa đơn

### **5. AI Text Restructuring (Optional)**
- Sử dụng LLM local (Qwen 2.5) để sắp xếp lại đoạn văn
- 100% miễn phí, offline, bảo mật
- Context 32K - xử lý hợp đồng dài
- Xem: `QUICKSTART_LOCAL_LLM.md`

---

## 📖 **HƯỚNG DẪN CHI TIẾT:**

### **Tài liệu tiếng Việt:**
- `QUICKSTART_LOCAL_LLM.md` - Cài đặt LLM local (optional)
- `QUICORD_V3.1_COMPLETION_REPORT.md` - Báo cáo tính năng v3.1
- `docs/guides/` - Hướng dẫn sử dụng
- `docs/research/` - Nghiên cứu models

### **Core files:**
- `ocr_complete.py` - Script chính (1400+ dòng)
- `quicord.bat` - Launcher Windows
- `quicord.sh` - Launcher Mac/Linux
- `python/requirements.txt` - Dependencies

---

## 🤖 **AI TEXT RESTRUCTURING (OPTIONAL):**

Sử dụng LLM local để fix thứ tự đoạn văn trong OCR output.

### **Cài đặt:**
```bash
# Install dependencies
pip install transformers torch accelerate psutil bitsandbytes

# Optional: Download model
python python/install_llm_optional.py
```

### **Models hỗ trợ:**
- **Qwen2.5-3B** (3GB, 32K context, 87% quality) ⭐ KHUYÊN DÙNG
- **Qwen2.5-1.5B** (1.5GB, 32K context, 82% quality) ⚡ NHANH
- **Qwen2.5-7B** (8GB, 32K context, 88% quality) 💎 TỐT NHẤT

Xem: `docs/research/HUGGINGFACE_MODELS_RESEARCH_2025.md`

---

## 💻 **YÊU CẦU HỆ THỐNG:**

### **Tối thiểu (Core OCR):**
- RAM: 4GB
- Python: 3.8+
- Disk: 2GB

### **Khuyên dùng (với LLM):**
- RAM: 8-16GB
- Python: 3.11+
- Disk: 10GB (cho model cache)
- GPU: Optional (NVIDIA RTX 3060+)

---

## 📊 **PHIÊN BẢN:**

### **v3.1 (Current) - October 2025**
✅ UTF-8 encoding fix (Vietnamese chars)  
✅ Cross-platform: Windows 11 + Mac OS + Linux  
✅ Improved document detection (50+ keywords)  
✅ Rebrand: QSM → Quicord  

### **v3.0 - October 2025**
✅ 16 figure types (Docling IBM 3.10.1)  
✅ Document classification  
✅ Smart filename suggestions  

### **v2.0**
✅ QR code detection  
✅ Enhanced PDF table rendering  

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
