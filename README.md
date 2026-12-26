<div align="center">
  
# 🚀 ULSET — Send to Start Menu

![Platform](https://img.shields.io/badge/Platform-Linux_Desktop-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Runtime](https://img.shields.io/badge/Runtime-Proton_%2B_Wine-7A0C2E?style=for-the-badge&logo=wine&logoColor=white)
![Language](https://img.shields.io/badge/Core-Pure_Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Scope](https://img.shields.io/badge/Install-User_Space_Only-blue?style=for-the-badge)
![Root](https://img.shields.io/badge/Root-Not_Required-orange?style=for-the-badge)

> **EN:** A lightweight Linux utility that adds any file, folder, script, or Windows program to your application menu with a single right-click.

> **VI:** Tiện ích gọn nhẹ trên Linux giúp đưa mọi tệp, thư mục, mã lệnh hoặc phần mềm Windows vào Start Menu chỉ bằng một cú nhấp chuột phải.

<br>

[![Download Latest Release](https://img.shields.io/badge/DOWNLOAD_LATEST_RELEASE-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/dinoking-iot/ULSET-Send-to-Start-Menu-for-Linux/releases/latest)

</div>

---

## 📊 Technical Specs / Thông số kỹ thuật

| Feature / Hạng mục | Details / Chi tiết |
| :--- | :--- |
| **Supported Distros / Hệ điều hành** | Built primarily for BigLinux; compatible with Arch, Ubuntu, Fedora, and 5. other distros *(Tối ưu cho BigLinux; tương thích tốt với Arch, Ubuntu, Fedora cùng hơn 5 bản phân phối khác)* |
| **File Managers / Trình quản lý tệp** | Works across Dolphin, Nautilus, Nemo, and 3 other major Linux file managers *(Hoạt động mượt mà trên Dolphin, Nautilus, Nemo và 3 trình quản lý tệp phổ biến khác)* |
| **Launch Priority / Thứ tự ưu tiên chạy** | Automatically selects Proton first, falls back to Wine, and uses native launch for standard files *(Tự động ưu tiên chạy qua Proton, kế đến là Wine, và mở trực tiếp với tệp thông thường)* |
| **Install Footprint / Phạm vi cài đặt** | Confined strictly to user home folders with zero system-level modifications *(Chỉ lưu trữ trong thư mục cá nhân, tuyệt đối không can thiệp tệp hệ thống)* |

---

## ✨ Key Highlights / Điểm nổi bật

* **🖱 One-Click Menu Creation / Tạo lối tắt một chạm:** Right-click documents, folders, shell scripts, or Windows binaries to register a native launcher immediately. *(Chuột phải vào tài liệu, thư mục, script hoặc tệp Windows để tạo lối tắt ngay lập tức.)*
* **🍷 Smart Runtime & Icons / Nhận diện môi trường & Biểu tượng:** Pulls crisp icons from Windows executables in the background and alerts gamers if anti-cheat files are detected. *(Tự động trích xuất biểu tượng sắc nét chạy ngầm từ tệp Windows và cảnh báo sớm khi gặp tệp chống gian lận.)*
* **🛡️ Zero System Bloat / An toàn tuyệt đối:** Stays inside local user paths without touching `/etc`, background daemons, or existing package versions. *(Hoạt động hoàn toàn trong vùng người dùng, không sửa đổi hệ thống hay xung đột gói cài đặt sẵn có.)*
* **📂 Windows Drive Ready / Tương thích phân vùng Windows:** Inspects file headers so documents on NTFS or exFAT drives open in your viewer instead of failing to execute. *(Kiểm tra định dạng thực tế giúp tài liệu nằm trên ổ NTFS hoặc exFAT mở đúng ứng dụng thay vì báo lỗi chạy nhầm.)*

---

## 🚀 Quick Start / Hướng dẫn sử dụng

> **1. Download & Launch / Tải về và khởi chạy:**
> Grab the script from the **Releases** page, double-click it in your file manager, or make it executable in your terminal.
> *(Tải tệp kịch bản từ mục **Releases**, nhấp đúp trực tiếp hoặc cấp quyền thực thi trong cửa sổ dòng lệnh.)*
> ```bash
> chmod +x send_to_startmenu.sh && ./send_to_startmenu.sh
> ```

> **2. Automated Setup / Cài đặt tự động:**
> Pick the install option in the interactive prompt or pass `--install --yes` to set up and run a full self-check.
> *(Chọn mục cài đặt trên màn hình hoặc thêm tham số `--install --yes` để tự động thiết lập và kiểm tra lỗi.)*

> **3. Clean Removal / Gỡ bỏ hoàn toàn:**
> Run the script with `--uninstall` anytime to erase all right-click entries while leaving your Wine/Proton prefixes untouched.
> *(Chạy kèm lệnh `--uninstall` bất cứ lúc nào để dọn sạch menu chuột phải mà không ảnh hưởng đến dữ liệu Wine/Proton.)*

---

## 🤝 Community & Feedback / Cộng đồng & Phản hồi

* **Developer / Tác giả:** dinoking-iot
* **Repository / Mã nguồn:** [GitHub Project Page](https+://github+com/dinoking-iot/ULSET-Send-to-Start-Menu-for-Linux)
* **Support & Issues / Báo cáo sự cố:** Open a ticket on the [GitHub Issues](https+://github+com/dinoking-iot/ULSET-Send-to-Start-Menu-for-Linux/issues) tab with your distro name and file manager details. *(Mở thẻ báo lỗi trên GitHub kèm thông tin bản phân phối Linux và trình quản lý tệp bạn đang dùng.)*

---

*If you find this utility helpful, please click **Star** at the top to support future updates! / Nếu thấy công cụ hữu ích, hãy nhấn **Star** ở góc trên để ủng hộ các bản cập nhật tiếp theo!*
