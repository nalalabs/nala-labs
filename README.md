# Nalabs Website

Website professional untuk **Nalabs** - Software House & AI Solutions Provider berbasis di Makassar.

## 📁 Struktur Folder

```
nalabs-website/
├── index.html                 # Homepage utama
├── README.md                  # Dokumentasi ini
│
├── css/
│   ├── style.css             # Stylesheet utama
│   ├── auth.css              # Styles untuk login/register
│   └── dashboard.css         # Styles untuk client dashboard
│
├── js/
│   └── main.js               # JavaScript utama
│
├── pages/
│   ├── login.html            # Halaman login client
│   ├── register.html         # Halaman registrasi
│   └── dashboard.html        # Client dashboard
│
└── images/                   # ⚠️ FOLDER UNTUK GAMBAR (Anda perlu isi)
    ├── logo.png              # Logo Nalabs (WAJIB)
    ├── favicon.png           # Favicon browser
    ├── avatar-placeholder.png # Default avatar
    │
    ├── portfolio/            # Screenshot project
    │   ├── project-1.jpg     # 800x600px
    │   ├── project-2.jpg
    │   ├── project-3.jpg
    │   ├── project-4.jpg
    │   ├── project-5.jpg
    │   └── project-6.jpg
    │
    ├── testimonials/         # Foto testimoni
    │   ├── person-1.jpg      # 100x100px (square)
    │   ├── person-2.jpg
    │   └── person-3.jpg
    │
    ├── clients/              # Logo klien
    │   ├── client-1.png      # Height: 32px (transparent PNG)
    │   ├── client-2.png
    │   ├── client-3.png
    │   ├── client-4.png
    │   └── client-5.png
    │
    ├── team/                 # Foto tim (optional)
    │   └── ...
    │
    └── icons/                # Custom icons (optional)
        └── ...
```

---

## 🖼️ Panduan Ukuran Gambar

| File | Ukuran | Format | Keterangan |
|------|--------|--------|------------|
| `logo.png` | 200x200px | PNG (transparent) | Logo utama, akan di-resize oleh CSS |
| `favicon.png` | 32x32px | PNG/ICO | Icon di browser tab |
| `avatar-placeholder.png` | 100x100px | PNG | Default user avatar |
| `portfolio/project-*.jpg` | 800x600px | JPG/WebP | Ratio 4:3, compressed |
| `testimonials/person-*.jpg` | 100x100px | JPG | Square, face-focused |
| `clients/client-*.png` | Auto x 32px | PNG (transparent) | Logo grayscale OK |

---

## ⚙️ Konfigurasi yang Perlu Diubah

### 1. WhatsApp Number
Cari dan ganti `6281234567890` dengan nomor WhatsApp asli:
- `index.html` - CTA buttons dan chat widget
- `js/main.js` - Form submission

### 2. Email
Ganti `hello@nalabs.id` dengan email asli di:
- `index.html` - Contact section

### 3. Statistik Hero
Edit di `index.html`:
```html
<span class="count" data-target="50">0</span>  <!-- Project selesai -->
<span class="count" data-target="30">0</span>  <!-- Klien puas -->
<span class="count" data-target="99">0</span>  <!-- Kepuasan % -->
```

### 4. Pricing
Edit harga di `index.html`:
```html
<div class="pricing-price">
    <span class="currency">Rp</span>5<span class="period">jt</span>
</div>
```

### 5. Social Media Links
Update di footer `index.html`:
```html
<a href="https://linkedin.com/company/nalabs" class="social-link">in</a>
<a href="https://instagram.com/nalabs.id" class="social-link">ig</a>
<a href="https://github.com/nalabs" class="social-link">gh</a>
```

---

## 🎨 UX Design Principles (Jakob's Laws)

Website ini didesain berdasarkan **Jakob's 10 Laws of UX**:

1. **Jakob's Law** - Menggunakan pattern familiar (navigation, buttons, forms)
2. **Fitts's Law** - Touch target minimum 44px untuk semua interactive elements
3. **Hick's Law** - Menu maksimal 7 item, choices sederhana
4. **Miller's Law** - Grouping informasi dalam chunk 5-9 items
5. **Aesthetic-Usability Effect** - Design beautiful = perceived as usable
6. **Von Restorff Effect** - CTA buttons stand out dengan warna dan shadow
7. **Doherty Threshold** - Semua transitions < 400ms untuk feedback instant
8. **Peak-End Rule** - Memorable moments di hero dan CTA section
9. **Serial Position Effect** - Important items di awal dan akhir navigation
10. **Zeigarnik Effect** - Progress indicators (loader, scroll progress)

---

## 🚀 Deployment

### Option 1: Static Hosting (Recommended)
Upload semua file ke:
- Vercel (vercel.com)
- Netlify (netlify.com)
- GitHub Pages
- Cloudflare Pages

### Option 2: Traditional Hosting
Upload via FTP ke shared hosting dengan struktur folder intact.

### Option 3: Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

---

## 📱 Responsive Breakpoints

| Breakpoint | Target |
|------------|--------|
| > 1200px | Desktop |
| 768px - 1200px | Tablet |
| < 768px | Mobile |

---

## 🔧 Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+
- Opera 67+

---

## 📝 Checklist Sebelum Launch

- [ ] Upload logo.png ke folder images/
- [ ] Upload favicon.png
- [ ] Upload 6 screenshot portfolio
- [ ] Upload 3 foto testimonial
- [ ] Upload 5 logo klien
- [ ] Ganti nomor WhatsApp
- [ ] Ganti email contact
- [ ] Update statistik hero
- [ ] Update pricing
- [ ] Update social media links
- [ ] Test di mobile
- [ ] Test semua links
- [ ] Test contact form

---

## 📄 License

© 2025 Nalabs. All rights reserved.

---

## 🆘 Support

Butuh bantuan? Hubungi:
- Email: hello@nalabs.id
- WhatsApp: +62 812-3456-7890
