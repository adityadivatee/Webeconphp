# Webecon — PHP SDK (v17.2.6 PRO)

Official PHP SDK for the **Webecon Universal Animated Icon Engine**. 

### **1,031+ Premium Animated Icons | Professional Themes | 100% Free for Commercial Use**

Webecon is a professional-grade iconography ecosystem. This SDK allows PHP developers to generate themeable, animated icon tags natively in their backend or templates.

---

## 🚀 Quick Start

### Installation
Install via Composer:
```bash
composer require webecon/sdk
```

### Usage
```php
<?php
use Webecon\Webecon;

// Generate a high-performance icon tag
echo Webecon::icon("rocket")
             ->size(64)
             ->theme("shine")
             ->trigger("hover")
             ->build();

// Output: <webecon-icon name='rocket' size='64' ...></webecon-icon>
```

---

## 🌟 Key Features
- **✨ Professional Themes**: Shine (Glossy), Duo Tone, Glitch, Neon, and Glassmorphism.
- **🎨 Dual-Color System**: Full support for Primary and Secondary branding colors.
- **🎬 20+ Motion Presets**: Pulse, Spin, Jello, Rubber-Band, and more.
- **🦾 Lightweight**: Zero dependencies, extremely fast rendering.

---

## 📝 Commercial License
Webecon is 100% Free for commercial projects. Standalone resale of the icons is prohibited.

Produced by **Aditya Divte Production**  
Official Website: [adityadivte.com](https://adityadivte.com)  
Visit - [webecon.adityadivte.com](https://webecon.adityadivte.com/) for more info