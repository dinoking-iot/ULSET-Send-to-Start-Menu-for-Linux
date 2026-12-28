<div align="center">
  <h1>🚀 ULSET — Send to Start Menu</h1>
  <p>
    <img src="https://img.shields.io/badge/Platform-Linux_Desktop-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Platform" />
    <img src="https://img.shields.io/github/v/release/dinoking-iot/ulset-send-to-start-menu-for-linux?style=for-the-badge&label=Version&color=blue&display_name=release" alt="Version" />
    <img src="https://img.shields.io/badge/Runtime-Proton_%2B_Wine-7A0C2E?style=for-the-badge&logo=wine&logoColor=white" alt="Runtime" />
    <img src="https://img.shields.io/badge/Core-Pure_Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Core" />
    <img src="https://img.shields.io/badge/Install-User_Space_Only-blue?style=for-the-badge" alt="Install" />
    <img src="https://img.shields.io/badge/Root-Not_Required-orange?style=for-the-badge" alt="Root" />
  </p>
</div>

> **EN:** A lightweight Linux utility that adds any file, folder, script, or Windows program to your application menu with a single right-click.

> **VI:** Tiện ích gọn nhẹ trên Linux giúp đưa mọi tệp, thư mục, mã lệnh hoặc phần mềm Windows vào Start Menu chỉ bằng một cú nhấp chuột phải.

---

## 📊 Technical Specs / Thông số kỹ thuật

- **Supported Distros / Hệ điều hành:** Built primarily for BigLinux; compatible with Arch, Ubuntu, Fedora, and 5. other distros *(Tối ưu cho BigLinux; tương thích tốt với Arch, Ubuntu, Fedora cùng hơn 5 bản phân phối khác)*
  
- **File Managers / Trình quản lý tệp:** Works across Dolphin, Nautilus, Nemo, and 3 other major Linux file managers *(Hoạt động mượt mà trên Dolphin, Nautilus, Nemo và 3 trình quản lý tệp phổ biến khác)*
  
- **Launch Priority / Thứ tự ưu tiên chạy:** Automatically selects Proton first, falls back to Wine, and uses native launch for standard files *(Tự động ưu tiên chạy qua Proton, kế đến là Wine, và mở trực tiếp với tệp thông thường)*

- **Install Footprint / Phạm vi cài đặt:** Confined strictly to user home folders with zero system-level modifications *(Chỉ lưu trữ trong thư mục cá nhân, tuyệt đối không can thiệp tệp hệ thống)*

---

## ✨ Key Highlights / Điểm nổi bật

- **One-Click Menu Creation / Tạo lối tắt một chạm:** Right-click documents, folders, shell scripts, or Windows binaries to register a native launcher immediately. *(Chuột phải vào tài liệu, thư mục, script hoặc tệp Windows để tạo lối tắt ngay lập tức.)*
  
- **Smart Runtime & Icons / Nhận diện môi trường & Biểu tượng:** Pulls crisp icons from Windows executables in the background and alerts gamers if anti-cheat files are detected. *(Tự động trích xuất biểu tượng sắc nét chạy ngầm từ tệp Windows và cảnh báo sớm khi gặp tệp chống gian lận.)*

- **Zero System Bloat / An toàn tuyệt đối:** Stays inside local user paths without touching `/etc`, background daemons, or existing package versions. *(Hoạt động hoàn toàn trong vùng người dùng, không sửa đổi hệ thống hay xung đột gói cài đặt sẵn có.)*

- **Windows Drive Ready / Tương thích phân vùng Windows:** Inspects file headers so documents on NTFS or exFAT drives open in your viewer instead of failing to execute. *(Kiểm tra định dạng thực tế giúp tài liệu nằm trên ổ NTFS hoặc exFAT mở đúng ứng dụng thay vì báo lỗi chạy nhầm.)*

---

## 🚀 Installation Guide / Hướng dẫn cài đặt

1. **Download Package / Tải gói cài đặt:** Grab the latest `send_to_startmenu.sh` script from the **Releases** section on the right sidebar. *(Tải tệp kịch bản `send_to_startmenu.sh` mới nhất ở mục Releases phía cột bên phải.)*
   
2. **Launch Setup / Khởi chạy cài đặt:** Double-click the script in your file manager, or make it executable and run it in your terminal: *(Nhấp đúp vào tệp trong trình quản lý tệp, hoặc cấp quyền thực thi và chạy qua Terminal:)*

   `chmod +x send_to_startmenu.sh && ./send_to_startmenu.sh`
   
3. Configure or Uninstall / Thiết lập hoặc Gỡ bỏ: Choose option 1 in the menu (or pass --install --yes) to set up automatically, or run --uninstall anytime to clean up completely. (Chọn phím 1 trong menu hoặc dùng tham số --install --yes để cài tự động, và dùng --uninstall bất cứ lúc nào để gỡ sạch.)     

---

<div align="center">
<a href="https://github.com/dinoking-iot/ULSET-Send-to-Start-Menu-for-Linux/releases/latest">
<img src="https://img.shields.io/badge/DOWNLOAD_LATEST_RELEASE-GitHub_Releases-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest Release" />
</a>
</div>

---

🤝 Community & Feedback / Cộng đồng & Phản hồi

• Developer / Tác giả: dinoking

• Issue Reports / Báo cáo sự cố: Share your distro name and file manager details on GitHub Issues or with the community at facebook.com. (Gửi thông tin bản phân phối Linux và trình quản lý tệp tại mục GitHub Issues hoặc nhóm hỗ trợ trên Facebook.)

If you find this project helpful, please click Star at the top to support future updates! / Nếu thấy dự án hữu ích, hãy nhấn Star ở góc trên để ủng hộ các bản cập nhật tiếp theo!
