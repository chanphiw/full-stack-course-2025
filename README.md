# 🎓 Full-Stack Developer Academy 2025

## 📖 ภาพรวมโปรเจกต์

เว็บไซต์นำเสนอหลักสูตรการเรียนรู้การพัฒนาเว็บแอปพลิเคชันแบบ Full-Stack ที่ออกแบบมาอย่างสวยงามและทันสมัย ประกอบด้วย 3 หน้าหลัก:

### 🏠 หน้าหลัก (home.html)
หน้า Landing Page ที่สวยงามพร้อม:
- **Navigation Bar** แบบ Fixed พร้อม Blur Effect
- **Hero Section** พร้อม Animated Background Blobs
- **Course Cards** แสดง 2 คอร์สหลักพร้อม Hover Effects
- **Features Section** แสดงจุดเด่น 6 ข้อ
- **CTA Section** เชิญชวนให้เรียน
- **Footer** พร้อมลิงก์โซเชียล
- **Back to Top Button** ที่ปรากฏเมื่อเลื่อนลง

### 🔴 Laravel Full-Stack Course (index.html)
หลักสูตร 5 วันสอน Laravel 12:
- **Day 1**: HTML5, Tailwind CSS & JavaScript
- **Day 2**: Laravel Installation & Authentication
- **Day 3**: Database & Eloquent ORM
- **Day 4**: Image Upload System
- **Day 5**: Update, Delete & Authorization
- **Progress Bar** แสดงความคืบหน้าการเลื่อนหน้า
- **Smooth Scroll Navigation**

### 💜 Vibe Coding Executive Masterclass (vibecode.html)
Workshop 1 วันสำหรับผู้บริหาร:
- **Morning Session**: AI Development Tools (Cursor, v0.dev)
- **Afternoon Session**: Building Business Logic & Strategy
- **Timeline Design** แสดงตารางเวลาแบบสวยงาม
- **Glass Morphism UI** เอฟเฟกต์กระจกพร้อม Backdrop Blur

---

## ✨ คุณสมบัติพิเศษ

### 🎨 การออกแบบ UX/UI
- ✅ **Responsive Design** - รองรับทุกขนาดหน้าจอ
- ✅ **Smooth Scrolling** - การเลื่อนหน้าที่ลื่นไหล
- ✅ **Animated Backgrounds** - Gradient Blobs เคลื่อนไหว
- ✅ **Glass Morphism** - การ์ดแบบกระจกพร้อม Backdrop Blur
- ✅ **Hover Effects** - เอฟเฟกต์เมื่อวางเมาส์
- ✅ **Gradient Buttons** - ปุ่มสีไล่โทนพร้อม Shadow
- ✅ **Progress Indicator** - แถบแสดงความคืบหน้า

### 🔄 ระบบนำทาง
- ✅ **Fixed Navigation** - เมนูติดด้านบน
- ✅ **Cross-Page Navigation** - เชื่อมโยงระหว่างหน้า
- ✅ **Anchor Links** - กระโดดไปยังส่วนต่างๆ
- ✅ **Back to Top** - ปุ่มกลับขึ้นด้านบน

### 🎭 Animations
- ✅ **Fade In Up** - ปรากฏขึ้นจากล่าง
- ✅ **Scale In** - ขยายเข้ามา
- ✅ **Float** - ลอยขึ้นลง
- ✅ **Pulse** - เปล่งประกาย
- ✅ **Intersection Observer** - Animation เมื่อเลื่อนเข้ามา

---

## 🚀 วิธีใช้งาน

### การเปิดเว็บไซต์
1. เปิดไฟล์ `home.html` เป็นหน้าแรก
2. คลิกปุ่ม **Laravel Course** เพื่อดูหลักสูตร Laravel
3. คลิกปุ่ม **Vibe Coding** เพื่อดู Workshop

### การนำทางระหว่างหน้า
- จาก **Home** → คลิกปุ่มคอร์สที่สนใจ
- จาก **Laravel/Vibe** → คลิก **Home** ในเมนู
- ใช้ปุ่ม **Back to Top** เพื่อกลับขึ้นด้านบน
- คลิกเมนูในแต่ละหน้าเพื่อกระโดดไปยังส่วนนั้นๆ

---

## 🛠️ เทคโนโลยีที่ใช้

- **HTML5** - โครงสร้างหน้าเว็บ
- **Tailwind CSS** (CDN) - Utility-First CSS Framework
- **Font Awesome** - ไอคอน
- **Google Fonts** - Anuphan & Space Grotesk
- **Vanilla JavaScript** - Animations & Interactions

---

## 📂 โครงสร้างไฟล์

```
fullstack2025/
├── home.html          # 🏠 หน้าหลัก Landing Page
├── index.html         # 🔴 Laravel Full-Stack Course
├── vibecode.html      # 💜 Vibe Coding Workshop
└── README.md          # 📖 คู่มือการใช้งาน
```

---

## 🎨 Color Palette

### Laravel Course (Red Theme)
- **Primary**: `#FF2D20` (Laravel Red)
- **Secondary**: `#EA580C` (Orange)
- **Gradient**: Red to Orange

### Vibe Coding (Purple/Cyan Theme)
- **Primary**: `#8B5CF6` (Purple)
- **Secondary**: `#06B6D4` (Cyan)
- **Gradient**: Purple to Cyan

### Base Colors
- **Background**: `#0F172A` / `#0A0A0F` (Dark Slate)
- **Card**: `#1E293B` (Slate 800)
- **Text**: `#F8FAFC` (White)
- **Muted**: `#64748B` (Slate 400)

---

## 💡 การปรับแต่ง

### เปลี่ยนสี
แก้ไขใน CSS Variables:
```css
:root {
  --vibe-purple: #8b5cf6;
  --vibe-cyan: #06b6d4;
  --vibe-dark: #0f172a;
}
```

### เปลี่ยนฟอนต์
แก้ไขใน Google Fonts URL และ CSS:
```css
font-family: 'Anuphan', sans-serif;
```

### เพิ่ม/ลด Animation
แก้ไขใน `@keyframes` และ `.animate-*` classes

---

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

---

## ✅ Browser Support

- ✅ Chrome (แนะนำ)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ⚠️ IE (ไม่รองรับ)

---

## 📝 License

© 2025 Full-Stack Developer Academy. All rights reserved.

---

## 🤝 Contact

- **Website**: www.dev-academy.th
- **Email**: info@dev-academy.th
- **Social**: @DevAcademyTH

---

**Made with ❤️ in Thailand**
