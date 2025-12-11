# 🤖 BOBres Bot Panel - Server Management Dashboard

<div align="center">

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![PHP](https://img.shields.io/badge/PHP-7.4%2B-blue.svg)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-blue.svg)](https://www.mysql.com/)
[![Responsive](https://img.shields.io/badge/Responsive-Yes-success.svg)](#)

**A powerful, responsive server management and monitoring dashboard for BOBres Bot infrastructure**

[Features](#-features) • [Getting Started](#-getting-started) • [Installation](#-installation) • [Project Structure](#-project-structure) • [Contributing](#-contributing)

</div>

---

## 📋 Overview

**BOBres Bot Panel** is a comprehensive web-based dashboard for managing and monitoring server infrastructure, user accounts, and bot operations. Built with **PHP**, **MySQL**, and **TailwindCSS**, it provides real-time system monitoring, multi-language support, and an intuitive admin interface.

This project is part of the BOBres infrastructure ecosystem and handles server management, user provisioning, subscription plans, and system monitoring.

---

## ⭐ Features

### 🎯 Core Functionality
- **Dashboard Analytics** - Real-time overview of system status and metrics
- **Server Management** - Add, configure, and manage multiple servers
- **User Administration** - Complete user account management system
- **Subscription Plans** - Multiple pricing tiers (single plans, multiple plans)
- **Order Management** - Track and manage customer orders
- **Discount Management** - Create and apply promotional discounts
- **Real-time Monitoring** - CPU, memory, disk, temperature monitoring

### 🖥️ Server Monitoring
- **CPU Usage Tracking** - Real-time CPU metrics
- **Memory Monitoring** - RAM usage statistics
- **Disk Space Analysis** - Storage utilization tracking
- **Temperature Monitoring** - System temperature tracking (Raspberry Pi support)
- **JSON API Endpoints** - Export monitoring data via REST APIs
- **Visual Dashboards** - Pie progress charts for metrics visualization

### 🌐 Internationalization
- **Multi-Language Support** - English (EN) and Farsi (FA) support
- **Dynamic Language Switching** - Easy locale switching for administrators
- **Localized Content** - All UI strings properly localized

### 🎨 User Experience
- **Responsive Design** - Mobile, tablet, and desktop optimization
- **Dark Mode Support** - Eye-friendly dark theme
- **TailwindCSS Framework** - Modern, maintainable styling
- **Alpine.js Interactivity** - Lightweight JavaScript framework
- **Session Management** - Secure user authentication

### 🔐 Security Features
- **Authentication System** - Login session validation
- **Database Security** - Prepared statements and MySQL best practices
- **UTF-8 Support** - Full international character support
- **Admin Authorization** - Role-based access control

---

## 🚀 Getting Started

### Prerequisites
- **PHP 7.4+** with MySQLi extension
- **MySQL 8.0+** database server
- **Web Server** (Apache or Nginx)
- **Composer** (optional, for package management)
- **Node.js & npm** (for TailwindCSS compilation if modifying styles)

### Quick Start
1. Clone the repository
2. Configure database connection in `includ/db.php`
3. Import database schema (if provided)
4. Configure server details in `bobres-bot/baseInfo.php`
5. Access via web browser at `http://your-domain/`

---

## 📦 Installation

### Step 1: Clone Repository
```bash
git clone https://github.com/sobhanaz/BOBres-Botpanel.git
cd BOBres-Botpanel
```

### Step 2: Configure Database
Edit `includ/db.php`:
```php
$servername = "localhost";
$dbUserName = "your_username";
$dbPassword = "your_password";
$dbName = "bobres_db";
```

### Step 3: Setup Server Configuration
Edit `bobres-bot/baseInfo.php` with your server information

### Step 4: Set Permissions
```bash
chmod -R 755 .
chmod -R 777 storage/ # if exists
```

### Step 5: Access Dashboard
Navigate to `http://your-domain/` and login with admin credentials

---

## 📁 Project Structure

```
BOBres-Botpanel/
├── 📄 index.php                    # Dashboard homepage
├── 📄 login.php                    # User authentication
├── 📄 servers.php                  # Server management
├── 📄 orders.php                   # Order management
├── 📄 category.php                 # Category management
├── 📄 singleplans.php             # Single subscription plans
├── 📄 multipleplans.php           # Multiple subscription plans
├── 📄 discount.php                # Discount management
├── 📄 settings.php                # Admin settings
├── 📄 software.php                # Software management
├── 📄 volume.php                  # Volume management
├── 📄 add-volume.php              # Add volume interface
├── 📄 pays.php                    # Payment management
├── 📄 gift.php                    # Gift/promo management
│
├── 📁 assets/                      # Frontend assets
│   ├── 📁 css/                    # Stylesheets
│   │   ├── login.css              # Login page styles
│   │   ├── tailwind.output.css    # Compiled TailwindCSS
│   │   └── talwind.min.css        # Minified styles
│   ├── 📁 js/                     # JavaScript files
│   │   ├── alpine.js              # Alpine.js framework
│   │   ├── init-alpine.js         # Alpine initialization
│   │   ├── focus-trap.js          # Focus management
│   │   ├── tailwind.js            # Tailwind utilities
│   │   └── jquery.js              # jQuery library
│   ├── 📁 fonts/                  # Font files
│   ├── 📁 lotti/                  # Lottie animations
│   │   └── *.json                 # Animation files
│   └── bobres.js                  # Main application script
│
├── 📁 includ/                      # Include files
│   ├── db.php                     # Database connection
│   ├── header.php                 # Page header template
│   ├── footer.php                 # Page footer template
│   ├── top-header.php             # Top navigation
│   ├── session.php                # Session management
│   ├── fun.php                    # Utility functions
│   ├── notif.php                  # Notification system
│   └── jdf.php                    # Date conversion utilities
│
├── 📁 langs/                       # Language files
│   ├── lang_en.php                # English translations
│   └── lang_fa.php                # Farsi translations
│
├── 📁 monitor/                     # Server monitoring
│   ├── ServerMonitor.php          # Core monitoring class
│   ├── cpu.json.php               # CPU metrics endpoint
│   ├── memory.json.php            # Memory metrics endpoint
│   ├── disk.json.php              # Disk metrics endpoint
│   ├── temperature.json.php       # Temperature metrics endpoint
│   └── 📁 gauge/                  # Gauge visualizations
│       ├── jquery-asPieProgress.js
│       └── 📁 css/
│           └── asPieProgress.css
│
├── 📁 icons/                       # Icon assets
├── 📄 LICENSE                      # License file
└── 📄 README.md                    # This file
```

---

## 🎯 Key Modules

### 📊 Dashboard Module
- System overview and statistics
- Quick navigation to all features
- Admin account management

### 🖥️ Server Management
- Add/edit/delete servers
- Monitor server health
- Manage server credentials

### 📦 Subscription Plans
- **Single Plans**: Individual product offerings
- **Multiple Plans**: Bundle offerings with discounts
- Dynamic pricing management

### 💳 Order Management
- Track customer orders
- Order status updates
- Revenue analytics

### 🎁 Promotions & Gifts
- Discount code generation
- Gift account creation
- Promotion tracking

### 📡 Real-time Monitoring
JSON-based API endpoints for monitoring:
- `/monitor/cpu.json.php` - CPU usage
- `/monitor/memory.json.php` - Memory stats
- `/monitor/disk.json.php` - Disk usage
- `/monitor/temperature.json.php` - System temperature

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Backend** | PHP 7.4+ | Server-side logic |
| **Database** | MySQL 8.0+ | Data persistence |
| **Frontend** | TailwindCSS | Responsive styling |
| **Framework** | Alpine.js | Lightweight interactivity |
| **Language** | JavaScript/jQuery | DOM manipulation |
| **Animations** | Lottie | Smooth animations |

---

## 🌍 Localization

The panel supports multiple languages through the `langs/` directory:

- **English** (`lang_en.php`) - Primary language
- **Farsi** (`lang_fa.php`) - Regional language support

To add a new language:
1. Create `langs/lang_xx.php` file
2. Copy strings from existing language file
3. Translate all strings
4. Update admin settings to select language

---

## 🔌 API Endpoints

### Monitoring APIs (JSON)
```
GET /monitor/cpu.json.php      → CPU usage metrics
GET /monitor/memory.json.php   → Memory statistics
GET /monitor/disk.json.php     → Disk space info
GET /monitor/temperature.json.php → System temperature
```

---

## 📝 Usage Examples

### Access Dashboard
1. Navigate to main application URL
2. Login with admin credentials
3. View system dashboard

### Add a New Server
1. Go to "Servers" section
2. Click "Add Server"
3. Enter server details and credentials
4. Monitor server health in real-time

### Create Subscription Plans
1. Navigate to "Plans" section
2. Choose single or multiple plan type
3. Set pricing and features
4. Publish plan

---

## 🤝 Contributing

Contributions are welcome! This project is developed by **Sobhan Azimzadeh** at **TECSO Digital Agency**.

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow PHP PSR-12 coding standards
- Ensure responsive design compatibility
- Add localization strings for new UI elements
- Update documentation for new features

---

## 🐛 Known Issues & Improvements

### TODO
- [ ] Add unit tests
- [ ] Implement API authentication
- [ ] Add export functionality (CSV/PDF)
- [ ] Enhance security with CSRF tokens
- [ ] Add admin activity logging

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💼 About the Developer

**Sobhan Azimzadeh** - CEO & Technical Leader at TECSO Digital Agency

- 🎯 Full-Stack Developer & System Architect
- 💼 Leading high-performance development teams
- 🚀 Building scalable, enterprise-grade solutions
- 📊 10+ years of web development experience

### Connect with Me
- **Portfolio**: [tecso.team](https://tecso.team/)
- **Resume**: [cv.tecso.team](https://cv.tecso.team/)
- **GitHub**: [@sobhanaz](https://github.com/sobhanaz)
- **Telegram**: [@sobhanazimzadeh](https://t.me/sobhanazimzadeh)
- **Instagram**: [@sobhan_azimzadeh](https://www.instagram.com/sobhan_azimzadeh)
- **LinkedIn**: [sobhan-azimzadeh](https://www.linkedin.com/in/sobhan-azimzadeh-b956aa234)

---

## 🙏 Acknowledgments

- Built with ❤️ using TailwindCSS and Alpine.js
- Monitoring powered by ServerMonitor class
- Multi-language support with modern PHP practices
- Open-source libraries: jQuery, Lottie, Alpine.js

---

## 📞 Support

For issues, questions, or feature requests:
- 📧 Email: Contact via TECSO website
- 💬 Telegram: Quick response guaranteed
- 🐙 GitHub Issues: Report bugs and feature requests

---

<div align="center">

**Built by [Sobhan Azimzadeh](https://github.com/sobhanaz) | TECSO Digital Agency**

*Transforming Ideas Into Profitable Digital Solutions*

⭐ If you find this useful, please consider giving it a star on GitHub!

</div>
