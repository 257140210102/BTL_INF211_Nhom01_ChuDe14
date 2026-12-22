<<<<<<< HEAD
# Cách tạo các nhánh: (nhóm trưởng làm)
    git checkout main
    git branch Bui-Huyen-My
    git branch Nguyen-Bao-Tram-Anh
    git branch Hua-Duc-Chinh
    git branch Dong-Thu-Giang
    + Đẩy lên: git push origin Bui-Huyen-My Nguyen-Bao-Tram-Anh Hua-Duc-Chinh Dong-Thu-Giang
    + Kiểm tra danh sách: git branch -a
# Cách đẩy lên github: (các thành viên)
    LƯU Ý: Lần sau sửa code thì xóa thư mục và tải lại theo 6 bước hoặc tải những thông tin được sửa trên main về máy trước khi sửa bằng lệnh git:
        cd BTL_INF211_Nhom1_ChuDe14
        git fetch origin
    - Bước 1: Tải repository về máy bằng Terminal / Git Bash: 
        git clone https://github.com/257140210102/BTL_INF211_Nhom1_ChuDe14.git
        cd BTL_INF211_Nhom1_ChuDe14
    - Bước 2: Chuyển sang nhánh riêng bằng Terminal / Git Bash:
        git switch <tên nhánh> //(ví dụ: git switch Bui-Huyen-My)
    - Bước 3: Kiểm tra đã chuyển sang nhánh của mình chưa bằng Terminal / Git Bash::
        git branch // xuất diện dấu * trước tên của mình
    - Bước 4: Mở project trong VS Code hoặc DEV C++ và sửa code
        // phần của ai thì điền vào phần của người đó
    - Bước 5: Đưa code đã thay đổi lên nhánh:
        Quay lại Terminal / Git Bash (vẫn ở đúng thư mục repo và đang trên nhánh của mình), chạy:
            git status
            git add .
            git commit -m "ghi commit vào đây"
            git push -u origin <tên nhánh>
    - Bước 6: Tạo Pull Request trên GitHub để gộp vào main:
        + Mở trang repository trên GitHub.
        + Nhấn nút Compare & pull request (hoặc vào tab Pull requests → New pull request, chọn nhánh nguồn <tên nhánh> và nhánh đích main).
        + Nhấn Create pull request, sau đó chờ Thăng kiểm tra và Merge pull request vào main
    Lưu ý: code ra file riêng trước, sau đấy copy vào lần lượt từng người để tránh xung đột. Ai muốn commit thì phải báo lại nhóm trưởng trước rồi mới thực hiện.
# Cách chạy code:
    - Khi chạy code với các thư viện tự tạo như congviec.h,.... thì mình cần thêm dòng lệnh:
        $files = Get-ChildItem -Recurse -Filter *.cpp |
        Where-Object { $_.Name -ne 'main.cpp' } |
        ForEach-Object { $_.FullName }
        g++ .\main.cpp $files -o main.exe
        if ($LASTEXITCODE -eq 0) {
            .\main.exe
        }
=======

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html, body {
    width: 100%;
    height: 100%;
    overflow: hidden;
    font-family: Arial, sans-serif;
    background: #17251e;
    color: white;
}

#game-container {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
}

#game-container canvas {
    display: block;
    width: 100%;
    height: 100%;
    touch-action: none;
}

/* MAN HINH CHON SERVER */

#server-screen {
    position: fixed;
    inset: 0;
    z-index: 1000;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
    overflow-y: auto;
    background:
        linear-gradient(rgba(8, 28, 20, 0.75), rgba(8, 28, 20, 0.9)),
        radial-gradient(circle at top, #598b61, #10251b 70%);
}

.server-panel {
    width: 100%;
    max-width: 460px;
    padding: 30px;
    border: 2px solid rgba(242, 208, 126, 0.65);
    border-radius: 24px;
    background: rgba(25, 57, 40, 0.96);
    box-shadow: 0 15px 60px rgba(0, 0, 0, 0.45);
    text-align: center;
}

.game-logo {
    font-size: 55px;
    margin-bottom: 8px;
}

.server-panel h1 {
    color: #ffdc91;
    font-size: 32px;
    letter-spacing: 3px;
    margin-bottom: 8px;
}

.server-subtitle {
    color: #c5dfc5;
    font-size: 14px;
    margin-bottom: 25px;
}

.player-name-box {
    text-align: left;
    margin-bottom: 25px;
}

.player-name-box label {
    display: block;
    color: #ffe1a3;
    margin-bottom: 9px;
    font-size: 14px;
}

.player-name-box input {
    width: 100%;
    padding: 14px;
    border: 1px solid #719b75;
    border-radius: 10px;
    outline: none;
    background: #102b1d;
    color: white;
    font-size: 16px;
}

.player-name-box input:focus {
    border-color: #ffdc91;
}

.server-panel h2 {
    color: #ffdc91;
    font-size: 17px;
    margin-bottom: 15px;
}

#server-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.server-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    width: 100%;
    padding: 15px;
    border: 1px solid #65866c;
    border-radius: 12px;
    background: #294d35;
    color: white;
    cursor: pointer;
    transition: 0.2s;
}

.server-item:hover {
    background: #3d6849;
    transform: translateY(-2px);
}

.server-item.selected {
    border: 2px solid #ffdc91;
    background: #476c42;
}

.server-name {
    font-size: 16px;
    font-weight: bold;
}

.server-online {
    color: #b9edb5;
    font-size: 13px;
    white-space: nowrap;
}

.server-loading {
    padding: 20px;
    color: #d5e6d5;
    font-size: 14px;
}

#enter-game {
    width: 100%;
    padding: 16px;
    margin-top: 22px;
    border: none;
    border-radius: 12px;
    background: linear-gradient(135deg, #e8bd65, #f8df9d);
    color: #382713;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
}

#enter-game:disabled {
    opacity: 0.45;
    cursor: not-allowed;
}

#server-message {
    min-height: 20px;
    margin-top: 12px;
    color: #ffdf9a;
    font-size: 13px;
}

/* LOADING */

#loading {
    position: fixed;
    inset: 0;
    z-index: 50;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: #163a29;
    color: white;
    font-size: 18px;
    pointer-events: none;
}

#loading div {
    font-size: 55px;
    margin-bottom: 15px;
}

/* GAME UI */

#game-ui {
    position: fixed;
    top: 15px;
    left: 15px;
    z-index: 10;
    pointer-events: none;
}

#online-info {
    display: flex;
    align-items: center;
    gap: 7px;
    padding: 10px 14px;
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 20px;
    background: rgba(0, 0, 0, 0.55);
    color: white;
    font-size: 13px;
}

/* DIEU KHIEN DIEN THOAI */

#mobile-controls {
    position: fixed;
    inset: 0;
    z-index: 20;
    pointer-events: none;
}

#joystick {
    position: absolute;
    left: 25px;
    bottom: 30px;
    width: 120px;
    height: 120px;
    border: 2px solid rgba(255, 255, 255, 0.55);
    border-radius: 50%;
    background: rgba(0, 0, 0, 0.25);
    pointer-events: auto;
    touch-action: none;
}

#joystick-knob {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.7);
    transform: translate(-50%, -50%);
}

#run-button {
    position: absolute;
    right: 30px;
    bottom: 45px;
    width: 75px;
    height: 75px;
    border: 2px solid rgba(255, 255, 255, 0.6);
    border-radius: 50%;
    background: rgba(38, 110, 68, 0.8);
    color: white;
    font-weight: bold;
    pointer-events: auto;
    touch-action: none;
}

/* THONG BAO */

#message {
    position: fixed;
    left: 50%;
    bottom: 25%;
    z-index: 30;
    transform: translateX(-50%);
    padding: 12px 20px;
    border-radius: 10px;
    background: rgba(0, 0, 0, 0.7);
    color: white;
    text-align: center;
    pointer-events: none;
}

/* DIEN THOAI */

@media (max-width: 600px) {
    .server-panel {
        padding: 22px 18px;
    }

    .server-panel h1 {
        font-size: 26px;
    }

    .server-item {
        padding: 13px;
    }

    #online-info {
        font-size: 11px;
        padding: 8px 10px;
    }

    #joystick {
        width: 105px;
        height: 105px;
        left: 18px;
        bottom: 22px;
    }

    #joystick-knob {
        width: 45px;
        height: 45px;
    }

    #run-button {
        right: 20px;
        bottom: 35px;
    }
}

/* MAY TINH: AN JOYSTICK VA NUT CHAY */

@media (hover: hover) and (pointer: fine) {
    #mobile-controls {
        display: none !important;
    }
}
>>>>>>> 259d0a6 (Cap nhatq code)
