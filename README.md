<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LINK VIPZEXNET - پنل مدیریت</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css">
    <style>
        :root {
            --primary-color: #3498db;
            --secondary-color: #2980b9;
            --accent-color: #e74c3c;
            --success-color: #2ecc71;
            --warning-color: #f39c12;
            --light-bg: #f8f9fa;
            --dark-bg: #1a1a2e;
            --light-text: #f8f9fa;
            --dark-text: #2c3e50;
            --card-light: #ffffff;
            --card-dark: #2d2d44;
            --sidebar-width: 250px;
            --gradient: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
        }

        * {
            font-family: Vazirmatn, sans-serif;
        }

        body {
            background-color: var(--light-bg);
            color: var(--dark-text);
            transition: all 0.3s ease;
            min-height: 100vh;
            margin: 0;
            padding: 0;
        }

        body.dark-mode {
            background-color: var(--dark-bg);
            color: var(--light-text);
        }

        /* صفحه ورود */
        .login-container {
            background-color: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
            padding: 30px;
            width: 90%;
            max-width: 450px;
            margin: 50px auto;
        }

        .dark-mode .login-container {
            background-color: var(--card-dark);
            color: var(--light-text);
        }

        .typing-animation {
            overflow: hidden;
            white-space: nowrap;
            margin: 0 auto;
            letter-spacing: 1px;
            animation: typing 3.5s steps(40, end), blink-caret 0.75s step-end infinite;
            color: var(--primary-color);
            font-weight: bold;
            border-right: 3px solid var(--primary-color);
            padding-right: 5px;
        }

        @keyframes typing {
            from { width: 0 }
            to { width: 100% }
        }

        @keyframes blink-caret {
            from, to { border-color: transparent }
            50% { border-color: var(--primary-color) }
        }

        .btn-primary {
            background: var(--gradient);
            border: none;
            padding: 12px;
            font-weight: bold;
            transition: all 0.3s ease;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .form-control {
            border-radius: 8px;
            padding: 12px 15px;
            border: 1px solid #ddd;
            transition: all 0.3s ease;
        }

        .dark-mode .form-control {
            background-color: #3a3a5d;
            border-color: #444;
            color: var(--light-text);
        }

        .form-control:focus {
            box-shadow: 0 0 0 3px rgba(52, 152, 219, 0.2);
            border-color: var(--primary-color);
        }

        .nav-tabs .nav-link {
            color: var(--dark-text);
            font-weight: 500;
            border: none;
            border-bottom: 3px solid transparent;
            padding: 10px 20px;
        }

        .dark-mode .nav-tabs .nav-link {
            color: #ccc;
        }

        .nav-tabs .nav-link.active {
            color: var(--primary-color);
            background: transparent;
            border-bottom: 3px solid var(--primary-color);
        }

        /* پنل مدیریت */
        .admin-panel {
            display: none;
        }

        .sidebar {
            position: fixed;
            top: 0;
            right: 0;
            width: var(--sidebar-width);
            height: 100vh;
            background: var(--gradient);
            color: white;
            padding-top: 60px;
            transition: all 0.3s ease;
            z-index: 1000;
            box-shadow: 5px 0 15px rgba(0, 0, 0, 0.1);
        }

        .dark-mode .sidebar {
            box-shadow: 5px 0 15px rgba(0, 0, 0, 0.3);
        }

        .sidebar .nav-link {
            color: rgba(255, 255, 255, 0.9);
            padding: 12px 20px;
            border-radius: 5px;
            margin: 5px 15px;
            transition: all 0.3s ease;
        }

        .sidebar .nav-link:hover, .sidebar .nav-link.active {
            background-color: rgba(255, 255, 255, 0.15);
            color: white;
        }

        .sidebar .nav-link i {
            margin-left: 10px;
        }

        .main-content {
            margin-right: var(--sidebar-width);
            padding: 20px;
            transition: all 0.3s ease;
        }

        .section {
            display: none;
            animation: fadeIn 0.5s ease;
        }

        .section.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .header {
            background: white;
            padding: 15px 20px;
            border-radius: 10px;
            margin-bottom: 20px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .dark-mode .header {
            background-color: var(--card-dark);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }

        .card {
            border: none;
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
            margin-bottom: 20px;
            transition: all 0.3s ease;
        }

        .dark-mode .card {
            background-color: var(--card-dark);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
        }

        .dark-mode .card:hover {
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
        }

        .stat-card {
            text-align: center;
            padding: 20px;
        }

        .stat-card i {
            font-size: 2.5rem;
            margin-bottom: 15px;
            color: var(--primary-color);
        }

        .stat-card .number {
            font-size: 2rem;
            font-weight: bold;
            margin: 10px 0;
        }

        .stat-card .label {
            color: #6c757d;
            font-size: 0.9rem;
        }

        .dark-mode .stat-card .label {
            color: #aaa;
        }

        /* چت روم */
        .chat-container {
            height: 70vh;
            display: flex;
            flex-direction: column;
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        }

        .dark-mode .chat-container {
            background-color: var(--card-dark);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
        }

        .chat-header {
            background: var(--gradient);
            color: white;
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .chat-messages {
            padding: 20px;
            flex-grow: 1;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
        }

        .message {
            max-width: 70%;
            padding: 12px 16px;
            border-radius: 18px;
            margin-bottom: 15px;
            position: relative;
        }

        .received {
            background-color: #e9ecef;
            border-bottom-right-radius: 5px;
            align-self: flex-start;
        }

        .dark-mode .received {
            background-color: #3a3a5d;
            color: var(--light-text);
        }

        .sent {
            background: var(--gradient);
            color: white;
            border-bottom-left-radius: 5px;
            align-self: flex-end;
        }

        .message .time {
            font-size: 0.7rem;
            opacity: 0.7;
            margin-top: 5px;
            display: block;
        }

        .chat-input {
            padding: 15px;
            background: #f8f9fa;
            display: flex;
            gap: 10px;
        }

        .dark-mode .chat-input {
            background: #2a2a3e;
        }

        /* صندوق پیام */
        .message-item {
            border-bottom: 1px solid #eee;
            padding: 15px;
            transition: all 0.3s ease;
            cursor: pointer;
        }

        .dark-mode .message-item {
            border-bottom: 1px solid #444;
        }

        .message-item:hover {
            background-color: rgba(52, 152, 219, 0.05);
        }

        .dark-mode .message-item:hover {
            background-color: rgba(52, 152, 219, 0.1);
        }

        .message-item.unread {
            background-color: rgba(52, 152, 219, 0.1);
            font-weight: bold;
        }

        .dark-mode .message-item.unread {
            background-color: rgba(52, 152, 219, 0.15);
        }

        .message-item .sender {
            font-weight: bold;
            margin-bottom: 5px;
        }

        .message-item .preview {
            color: #6c757d;
            font-size: 0.9rem;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .dark-mode .message-item .preview {
            color: #aaa;
        }

        .message-item .time {
            color: #6c757d;
            font-size: 0.8rem;
        }

        .dark-mode .message-item .time {
            color: #888;
        }

        /* دکمه پشتیبانی */
        .support-btn {
            position: fixed;
            bottom: 20px;
            left: 20px;
            z-index: 1000;
            background: var(--gradient);
            color: white;
            border-radius: 50px;
            padding: 12px 20px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s ease;
        }

        .support-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
        }

        /* تغییر تم */
        .theme-switch {
            position: fixed;
            top: 20px;
            right: calc(var(--sidebar-width) + 20px);
            background: rgba(255, 255, 255, 0.2);
            border-radius: 50%;
            width: 50px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            z-index: 1000;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(255, 255, 255, 0.3);
        }

        .dark-mode .theme-switch {
            background: rgba(0, 0, 0, 0.2);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }

        /* کاربران و جدول */
        .table-responsive {
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
        }

        .dark-mode .table {
            color: var(--light-text);
            background-color: var(--card-dark);
        }

        .dark-mode .table th,
        .dark-mode .table td {
            border-color: #444;
        }

        .dark-mode .table-hover tbody tr:hover {
            background-color: rgba(255, 255, 255, 0.05);
        }

        .badge-online {
            background-color: var(--success-color);
        }

        .badge-offline {
            background-color: #6c757d;
        }

        .badge-busy {
            background-color: var(--accent-color);
        }

        /* حالت موبایل */
        @media (max-width: 768px) {
            .sidebar {
                width: 70px;
                padding-top: 70px;
            }
            
            .sidebar .nav-link span {
                display: none;
            }
            
            .sidebar .nav-link i {
                margin-left: 0;
                font-size: 1.2rem;
            }
            
            .main-content {
                margin-right: 70px;
            }
            
            .theme-switch {
                right: 90px;
            }
        }
    </style>
</head>
<body>
    <!-- دکمه پشتیبانی -->
    <a href="#" class="support-btn" id="supportButton">
        <i class="bi bi-headset"></i> پشتیبانی
    </a>

    <!-- دکمه تغییر تم -->
    <div class="theme-switch" id="themeSwitch">
        <i class="bi bi-moon"></i>
    </div>

    <!-- صفحه ورود -->
    <div id="login-page">
        <div class="login-container">
            <div class="text-center mb-4">
                <h3 class="typing-animation">یک دنیای متفاوت از لینک‌ها<br>LINK VIPZEXNET</h3>
            </div>
            <ul class="nav nav-tabs mb-3" id="loginTabs" role="tablist">
                <li class="nav-item" role="presentation">
                    <button class="nav-link active" id="login-tab" data-bs-toggle="tab" data-bs-target="#login" type="button" role="tab">ورود</button>
                </li>
                <li class="nav-item" role="presentation">
                    <button class="nav-link" id="register-tab" data-bs-toggle="tab" data-bs-target="#register" type="button" role="tab">ثبت نام</button>
                </li>
            </ul>
            <div class="tab-content" id="loginTabContent">
                <div class="tab-pane fade show active" id="login" role="tabpanel">
                    <form id="login-form">
                        <div class="mb-3">
                            <label for="login-username" class="form-label">نام کاربری</label>
                            <input type="text" class="form-control" id="login-username" required>
                        </div>
                        <div class="mb-3">
                            <label for="login-password" class="form-label">رمز عبور</label>
                            <input type="password" class="form-control" id="login-password" required>
                        </div>
                        <div class="mb-3 form-check">
                            <input type="checkbox" class="form-check-input" id="remember-login">
                            <label class="form-check-label" for="remember-login">مرا به خاطر بسپار</label>
                        </div>
                        <button type="submit" class="btn btn-primary w-100">ورود</button>
                    </form>
                </div>
                <div class="tab-pane fade" id="register" role="tabpanel">
                    <form id="register-form">
                        <div class="mb-3">
                            <label for="register-username" class="form-label">نام کاربری</label>
                            <input type="text" class="form-control" id="register-username" required>
                        </div>
                        <div class="mb-3">
                            <label for="register-email" class="form-label">ایمیل</label>
                            <input type="email" class="form-control" id="register-email" required>
                        </div>
                        <div class="mb-3">
                            <label for="register-password" class="form-label">رمز عبور</label>
                            <input type="password" class="form-control" id="register-password" required>
                        </div>
                        <div class="mb-3">
                            <label for="register-confirm-password" class="form-label">تکرار رمز عبور</label>
                            <input type="password" class="form-control" id="register-confirm-password" required>
                        </div>
                        <button type="submit" class="btn btn-primary w-100">ثبت نام</button>
                    </form>
                </div>
            </div>
        </div>
    </div>

    <!-- پنل مدیریت -->
    <div class="admin-panel" id="adminPanel">
        <!-- نوار کناری -->
        <div class="sidebar">
            <div class="text-center mb-4">
                <img src="https://via.placeholder.com/80" class="rounded-circle mb-2" alt="User">
                <h5 class="text-white">مدیر سیستم</h5>
                <p class="text-white-50">سطح دسترسی: ادمین</p>
            </div>
            
            <ul class="nav flex-column">
                <li class="nav-item">
                    <a class="nav-link active" href="#" data-section="dashboard">
                        <i class="bi bi-speedometer2"></i>
                        <span>داشبورد</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#" data-section="chat">
                        <i class="bi bi-chat-dots"></i>
                        <span>چت روم</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#" data-section="messages">
                        <i class="bi bi-envelope"></i>
                        <span>صندوق پیام</span>
                        <span class="badge bg-danger float-start">3</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#" data-section="users">
                        <i class="bi bi-people"></i>
                        <span>مدیریت کاربران</span>
                    </a>
                </li>
                <li class="nav-item">
                    <a class="nav-link" href="#" data-section="settings">
                        <i class="bi bi-gear"></i>
                        <span>تنظیمات</span>
                    </a>
                </li>
                <li class="nav-item mt-4">
                    <a class="nav-link text-warning" href="#" id="logoutBtn">
                        <i class="bi bi-box-arrow-left"></i>
                        <span>خروج</span>
                    </a>
                </li>
            </ul>
        </div>

        <!-- محتوای اصلی -->
        <div class="main-content">
            <!-- بخش داشبورد -->
            <div class="section active" id="dashboard">
                <div class="header">
                    <h4>داشبورد مدیریت</h4>
                    <p>امروز: <span id="current-date">۱۴۰۲/۰۵/۲۵</span></p>
                </div>

                <div class="row">
                    <div class="col-md-3">
                        <div class="card stat-card">
                            <i class="bi bi-people"></i>
                            <div class="number">۱۲۵</div>
                            <div class="label">کاربران فعال</div>
                        </div>
                    </div>
                    <div class="col-md-3">
                        <div class="card stat-card">
                            <i class="bi bi-chat-dots"></i>
                            <div class="number">۴۲</div>
                            <div class="label">پیام‌های امروز</div>
                        </div>
                    </div>
                    <div class="col-md-3">
                        <div class="card stat-card">
                            <i class="bi bi-link-45deg"></i>
                            <div class="number">۳۶۷</div>
                            <div class="label">لینک‌های اشتراکی</div>
                        </div>
                    </div>
                    <div class="col-md-3">
                        <div class="card stat-card">
                            <i class="bi bi-eye"></i>
                            <div class="number">۱,۲۴۵</div>
                            <div class="label">بازدید امروز</div>
                        </div>
                    </div>
                </div>

                <div class="row mt-4">
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header">
                                <h5>آخرین فعالیت‌ها</h5>
                            </div>
                            <div class="card-body">
                                <ul class="list-group list-group-flush">
                                    <li class="list-group-item d-flex justify-content-between align-items-center">
                                        <div>
                                            <i class="bi bi-person-plus text-success"></i>
                                            کاربر جدید ثبت نام کرد
                                        </div>
                                        <small class="text-muted">۱۰ دقیقه پیش</small>
                                    </li>
                                    <li class="list-group-item d-flex justify-content-between align-items-center">
                                        <div>
                                            <i class="bi bi-link-45deg text-primary"></i>
                                            لینک جدید به اشتراک گذاشته شد
                                        </div>
                                        <small class="text-muted">۲۵ دقیقه پیش</small>
                                    </li>
                                    <li class="list-group-item d-flex justify-content-between align-items-center">
                                        <div>
                                            <i class="bi bi-chat-dots text-info"></i>
                                            پیام جدید در چت روم
                                        </div>
                                        <small class="text-muted">۱ ساعت پیش</small>
                                    </li>
                                    <li class="list-group-item d-flex justify-content-between align-items-center">
                                        <div>
                                            <i class="bi bi-shield-check text-warning"></i>
                                            سیستم آپدیت شد
                                        </div>
                                        <small class="text-muted">۲ ساعت پیش</small>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header">
                                <h5>وضعیت سرور</h5>
                            </div>
                            <div class="card-body">
                                <div class="d-flex justify-content-between mb-2">
                                    <span>استفاده از CPU</span>
                                    <span>۴۲٪</span>
                                </div>
                                <div class="progress mb-3">
                                    <div class="progress-bar" role="progressbar" style="width: 42%"></div>
                                </div>
                                
                                <div class="d-flex justify-content-between mb-2">
                                    <span>استفاده از حافظه</span>
                                    <span>۶۷٪</span>
                                </div>
                                <div class="progress mb-3">
                                    <div class="progress-bar" role="progressbar" style="width: 67%"></div>
                                </div>
                                
                                <div class="d-flex justify-content-between mb-2">
                                    <span>فضای ذخیره‌سازی</span>
                                    <span>۳۵٪</span>
                                </div>
                                <div class="progress mb-3">
                                    <div class="progress-bar" role="progressbar" style="width: 35%"></div>
                                </div>
                                
                                <div class="d-flex justify-content-between mb-2">
                                    <span>پهنای باند</span>
                                    <span>۵۸٪</span>
                                </div>
                                <div class="progress">
                                    <div class="progress-bar" role="progressbar" style="width: 58%"></div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- بخش چت روم -->
            <div class="section" id="chat">
                <div class="header">
                    <h4>چت روم مدیریت</h4>
                    <div>
                        <button class="btn btn-sm btn-outline-primary me-2">
                            <i class="bi bi-people"></i> کاربران آنلاین: ۱۲
                        </button>
                        <button class="btn btn-sm btn-outline-danger">
                            <i class="bi bi-x-circle"></i> پاک کردن چت
                        </button>
                    </div>
                </div>

                <div class="chat-container">
                    <div class="chat-header">
                        <h5 class="mb-0">گروه مدیریت VIPZEXNET</h5>
                        <span>۴ کاربر آنلاین</span>
                    </div>
                    <div class="chat-messages" id="adminChatMessages">
                        <div class="message received">
                            <p>سلام! چطور می‌تونم کمک کنم؟</p>
                            <span class="time">۱۰:۰۵</span>
                        </div>
                        <div class="message sent">
                            <p>سلام. من نیاز به گزارش کاربران فعال دارم.</p>
                            <span class="time">۱۰:۰۷</span>
                        </div>
                        <div class="message received">
                            <p>حتماً. گزارش رو براتون آماده می‌کنم.</p>
                            <span class="time">۱۰:۰۸</span>
                        </div>
                        <div class="message received">
                            <p>گزارش کاربران فعال برای امروز آماده است. ۱۲۵ کاربر آنلاین بودند.</p>
                            <span class="time">۱۰:۱۵</span>
                        </div>
                    </div>
                    <div class="chat-input">
                        <input type="text" class="form-control" id="adminMessageInput" placeholder="پیام خود را بنویسید...">
                        <button class="btn btn-primary" id="sendAdminMessage">
                            <i class="bi bi-send"></i>
                        </button>
                    </div>
                </div>
            </div>

            <!-- بخش صندوق پیام -->
            <div class="section" id="messages">
                <div class="header">
                    <h4>صندوق پیام</h4>
                    <div>
                        <button class="btn btn-sm btn-outline-primary me-2">
                            <i class="bi bi-envelope-plus"></i> پیام جدید
                        </button>
                        <div class="btn-group">
                            <button class="btn btn-sm btn-outline-secondary">همه</button>
                            <button class="btn btn-sm btn-outline-secondary">خوانده نشده</button>
                            <button class="btn btn-sm btn-outline-secondary">بایگانی</button>
                        </div>
                    </div>
                </div>

                <div class="card">
                    <div class="card-body p-0">
                        <div class="message-item unread">
                            <div class="d-flex justify-content-between">
                                <div class="sender">محمد رضایی</div>
                                <div class="time">دیروز ۱۴:۳۲</div>
                            </div>
                            <div class="preview">درخواست من برای افزایش محدودیت ارسال لینک بررسی شد؟</div>
                        </div>
                        <div class="message-item unread">
                            <div class="d-flex justify-content-between">
                                <div class="sender">سامانه اطلاع‌رسانی</div>
                                <div class="time">دیروز ۰۹:۱۵</div>
                            </div>
                            <div class="preview">به روزرسانی جدید سیستم آماده نصب است</div>
                        </div>
                        <div class="message-item">
                            <div class="d-flex justify-content-between">
                                <div class="sender">فاطمه محمدی</div>
                                <div class="time">۲ روز پیش</div>
                            </div>
                            <div class="preview">با تشکر از پشتیبانی خوبتون. مشکل من حل شد</div>
                        </div>
                        <div class="message-item">
                            <div class="d-flex justify-content-between">
                                <div class="sender">امیرحسین علیزاده</div>
                                <div class="time">۳ روز پیش</div>
                            </div>
                            <div class="preview">لطفاً راهنمایی کنید چگونه می‌توانم لینک‌هایم را دسته‌بندی کنم</div>
                        </div>
                        <div class="message-item">
                            <div class="d-flex justify-content-between">
                                <div class="sender">پشتیبانی فنی</div>
                                <div class="time">۴ روز پیش</div>
                            </div>
                            <div class="preview">سرور اصلی در تاریخ ۱۴۰۲/۰۵/۲۸ Maintenance خواهد داشت</div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- بخش مدیریت کاربران -->
            <div class="section" id="users">
                <div class="header">
                    <h4>مدیریت کاربران</h4>
                    <div>
                        <button class="btn btn-sm btn-primary me-2">
                            <i class="bi bi-person-plus"></i> کاربر جدید
                        </button>
                        <input type="text" class="form-control form-control-sm d-inline-block" style="width: 200px;" placeholder="جستجوی کاربر...">
                    </div>
                </div>

                <div class="card">
                    <div class="card-body">
                        <div class="table-responsive">
                            <table class="table table-hover">
                                <thead>
                                    <tr>
                                        <th>#</th>
                                        <th>نام کاربری</th>
                                        <th>ایمیل</th>
                                        <th>وضعیت</th>
                                        <th>تاریخ عضویت</th>
                                        <th>عملیات</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td>1</td>
                                        <td>admin</td>
                                        <td>admin@vipzexnet.com</td>
                                        <td><span class="badge bg-success">فعال</span></td>
                                        <td>1402/01/15</td>
                                        <td>
                                            <button class="btn btn-sm btn-outline-primary"><i class="bi bi-eye"></i></button>
                                            <button class="btn btn-sm btn-outline-warning"><i class="bi bi-pencil"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="bi bi-trash"></i></button>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>2</td>
                                        <td>mohammad</td>
                                        <td>mohammad@example.com</td>
                                        <td><span class="badge bg-success">فعال</span></td>
                                        <td>1402/03/22</td>
                                        <td>
                                            <button class="btn btn-sm btn-outline-primary"><i class="bi bi-eye"></i></button>
                                            <button class="btn btn-sm btn-outline-warning"><i class="bi bi-pencil"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="bi bi-trash"></i></button>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>3</td>
                                        <td>fateme</td>
                                        <td>fateme@example.com</td>
                                        <td><span class="badge bg-warning">معلق</span></td>
                                        <td>1402/04/10</td>
                                        <td>
                                            <button class="btn btn-sm btn-outline-primary"><i class="bi bi-eye"></i></button>
                                            <button class="btn btn-sm btn-outline-warning"><i class="bi bi-pencil"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="bi bi-trash"></i></button>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>4</td>
                                        <td>amir</td>
                                        <td>amir@example.com</td>
                                        <td><span class="badge bg-success">فعال</span></td>
                                        <td>1402/05/05</td>
                                        <td>
                                            <button class="btn btn-sm btn-outline-primary"><i class="bi bi-eye"></i></button>
                                            <button class="btn btn-sm btn-outline-warning"><i class="bi bi-pencil"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="bi bi-trash"></i></button>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td>5</td>
                                        <td>sara</td>
                                        <td>sara@example.com</td>
                                        <td><span class="badge bg-danger">غیرفعال</span></td>
                                        <td>1402/05/18</td>
                                        <td>
                                            <button class="btn btn-sm btn-outline-primary"><i class="bi bi-eye"></i></button>
                                            <button class="btn btn-sm btn-outline-warning"><i class="bi bi-pencil"></i></button>
                                            <button class="btn btn-sm btn-outline-danger"><i class="bi bi-trash"></i></button>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            </div>

            <!-- بخش تنظیمات -->
            <div class="section" id="settings">
                <div class="header">
                    <h4>تنظیمات سیستم</h4>
                    <button class="btn btn-sm btn-success">
                        <i class="bi bi-check-circle"></i> ذخیره تغییرات
                    </button>
                </div>

                <div class="row">
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header">
                                <h5>تنظیمات عمومی</h5>
                            </div>
                            <div class="card-body">
                                <div class="mb-3">
                                    <label class="form-label">نام سایت</label>
                                    <input type="text" class="form-control" value="VIPZEXNET">
                                </div>
                                <div class="mb-3">
                                    <label class="form-label">توضیحات سایت</label>
                                    <textarea class="form-control" rows="3">یک دنیای متفاوت از لینک‌ها</textarea>
                                </div>
                                <div class="mb-3">
                                    <label class="form-label">آدرس سایت</label>
                                    <input type="text" class="form-control" value="https://vipzexnet.com">
                                </div>
                                <div class="mb-3">
                                    <label class="form-label">حداکثر کاربران آنلاین</label>
                                    <input type="number" class="form-control" value="1000">
                                </div>
                            </div>
                        </div>
                    </div>
                    <div class="col-md-6">
                        <div class="card">
                            <div class="card-header">
                                <h5>تنظیمات امنیتی</h5>
                            </div>
                            <div class="card-body">
                                <div class="mb-3 form-check form-switch">
                                    <input class="form-check-input" type="checkbox" id="enableCaptcha" checked>
                                    <label class="form-check-label" for="enableCaptcha">فعال کردن کپچا</label>
                                </div>
                                <div class="mb-3 form-check form-switch">
                                    <input class="form-check-input" type="checkbox" id="enable2FA">
                                    <label class="form-check-label" for="enable2FA">فعال کردن احراز هویت دو مرحله‌ای</label>
                                </div>
                                <div class="mb-3 form-check form-switch">
                                    <input class="form-check-input" type="checkbox" id="enableEmailVerification" checked>
                                    <label class="form-check-label" for="enableEmailVerification">فعال کردن تایید ایمیل</label>
                                </div>
                                <div class="mb-3">
                                    <label class="form-label">زمان انقضای توکن (دقیقه)</label>
                                    <input type="number" class="form-control" value="60">
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- اسکریپت پشتیبانی Goftino -->
    <script type="text/javascript">
        !function(){var i="UN9vJh",a=window,d=document;function g(){var g=d.createElement("script"),s="https://www.goftino.com/widget/"+i,l=localStorage.getItem("goftino_"+i);g.async=!0,g.src=l?s+"?o="+l:s;d.getElementsByTagName("head")[0].appendChild(g);}"complete"===d.readyState?g():a.attachEvent?a.attachEvent("onload",g):a.addEventListener("load",g,!1);}();
    </script>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // مدیریت فرم ورود
            document.getElementById('login-form').addEventListener('submit', function(e) {
                e.preventDefault();
                const username = document.getElementById('login-username').value;
                const password = document.getElementById('login-password').value;
                
                // در حالت واقعی، این اطلاعات باید به سرور ارسال شوند
                if (username && password) {
                    document.getElementById('login-page').style.display = 'none';
                    document.getElementById('adminPanel').style.display = 'block';
                }
            });
            
            // مدیریت فرم ثبت نام
            document.getElementById('register-form').addEventListener('submit', function(e) {
                e.preventDefault();
                const username = document.getElementById('register-username').value;
                const email = document.getElementById('register-email').value;
                const password = document.getElementById('register-password').value;
                const confirmPassword = document.getElementById('register-confirm-password').value;
                
                if (password !== confirmPassword) {
                    alert('رمز عبور و تکرار آن مطابقت ندارند!');
                    return;
                }
                
                // در حالت واقعی، این اطلاعات باید به سرور ارسال شوند
                if (username && email && password) {
                    alert('ثبت نام با موفقیت انجام شد! اکنون می‌توانید وارد شوید.');
                    document.getElementById('login-tab').click();
                }
            });
            
            // مدیریت ارسال پیام در چت
            document.getElementById('sendAdminMessage').addEventListener('click', function() {
                const messageInput = document.getElementById('adminMessageInput');
                const message = messageInput.value.trim();
                
                if (message) {
                    const chatMessages = document.getElementById('adminChatMessages');
                    const now = new Date();
                    const time = now.getHours() + ':' + (now.getMinutes() < 10 ? '0' : '') + now.getMinutes();
                    
                    const messageElement = document.createElement('div');
                    messageElement.className = 'message sent';
                    messageElement.innerHTML = `<p>${message}</p><span class="time">${time}</span>`;
                    
                    chatMessages.appendChild(messageElement);
                    messageInput.value = '';
                    
                    // اسکرول به پایین
                    chatMessages.scrollTop = chatMessages.scrollHeight;
                    
                    // پاسخ خودکار (شبیه‌سازی پاسخ پشتیبانی)
                    setTimeout(function() {
                        const responses = [
                            "متشکرم از پیام شما. چگونه می‌توانم کمک کنم؟",
                            "پیام شما دریافت شد. همکاران ما به زودی با شما تماس خواهند گرفت.",
                            "از اینکه با ما در ارتباط هستید سپاسگزاریم. لطفاً منتظر بمانید.",
                            "سوال خوبی پرسیدید. اجازه دهید اطلاعات دقیق‌تری برای شما ارائه دهم."
                        ];
                        
                        const randomResponse = responses[Math.floor(Math.random() * responses.length)];
                        
                        const responseElement = document.createElement('div');
                        responseElement.className = 'message received';
                        responseElement.innerHTML = `<p>${randomResponse}</p><span class="time">${time}</span>`;
                        
                        chatMessages.appendChild(responseElement);
                        
                        // اسکرول به پایین
                        chatMessages.scrollTop = chatMessages.scrollHeight;
                    }, 1000);
                }
            });
            
            // اجازه ارسال پیام با کلید Enter
            document.getElementById('adminMessageInput').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') {
                    document.getElementById('sendAdminMessage').click();
                }
            });
            
            // تغییر تم تاریک/روشن
            document.getElementById('themeSwitch').addEventListener('click', function() {
                document.body.classList.toggle('dark-mode');
                const icon = this.querySelector('i');
                
                if (document.body.classList.contains('dark-mode')) {
                    icon.classList.remove('bi-moon');
                    icon.classList.add('bi-sun');
                } else {
                    icon.classList.remove('bi-sun');
                    icon.classList.add('bi-moon');
                }
            });
            
            // باز کردن چت پشتیبانی Goftino
            document.getElementById('supportButton').addEventListener('click', function(e) {
                e.preventDefault();
                // این کد ویجت Goftino را فعال می‌کند
                if (typeof Goftino !== 'undefined' && typeof Goftino.open === 'function') {
                    Goftino.open();
                } else {
                    alert('سیستم پشتیبانی در حال حاضر در دسترس نیست. لطفاً稍后 مجدداً تلاش کنید.');
                }
            });
            
            // مدیریت ناوبری در پنل
            document.querySelectorAll('.sidebar .nav-link').forEach(link => {
                link.addEventListener('click', function(e) {
                    e.preventDefault();
                    
                    // حذف کلاس active از همه لینک‌ها
                    document.querySelectorAll('.sidebar .nav-link').forEach(l => {
                        l.classList.remove('active');
                    });
                    
                    // افزودن کلاس active به لینک انتخاب شده
                    this.classList.add('active');
                    
                    // مخفی کردن همه بخش‌ها
                    document.querySelectorAll('.section').forEach(section => {
                        section.classList.remove('active');
                    });
                    
                    // نمایش بخش انتخاب شده
                    const sectionId = this.getAttribute('data-section');
                    document.getElementById(sectionId).classList.add('active');
                });
            });
            
            // مدیریت خروج
            document.getElementById('logoutBtn').addEventListener('click', function(e) {
                e.preventDefault();
                if (confirm('آیا از خروج اطمینان دارید؟')) {
                    document.getElementById('adminPanel').style.display = 'none';
                    document.getElementById('login-page').style.display = 'block';
                }
            });
            
            // تنظیم تاریخ امروز
            const today = new Date();
            const persianDate = today.toLocaleDateString('fa-IR');
            document.getElementById('current-date').textContent = persianDate;
        });
    </script>
</body>
</html>
