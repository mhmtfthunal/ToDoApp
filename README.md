# ToDo App - React

Modern, tam fonksiyonel bir Todo uygulaması. React ve Webpack kullanılarak geliştirilmiş TodoMVC uyumlu bir uygulamadır.

## 🚀 Özellikler

- ✅ Todo ekleme, düzenleme ve silme
- ✅ Todo'lari tamamlanmış olarak işaretleme
- ✅ Tüm todo'ları aynı anda tamamlama
- ✅ Todo'lari filtreleme (Tümü, Aktif, Tamamlanan)
- ✅ Tamamlanan todo'ları temizleme
- ✅ Çift tıklayarak todo düzenleme
- ✅ Responsive tasarım
- ✅ Modern ve şık arayüz

## 🛠️ Teknolojiler

- **React 18.2.0** - UI kütüphanesi
- **Webpack 5** - Module bundler
- **Babel** - JavaScript derleyici
- **CSS3** - Stil işleme

## 📦 Kurulum

### Gereksinimler

- Node.js (v14 veya üzeri)
- npm veya yarn

### Adımlar

1. Bağımlılıkları yükleyin:
```bash
npm install
```

2. Geliştirme sunucusunu başlatın:
```bash
npm start
```

3. Tarayıcınızda açın:
```
http://localhost:3000
```

## 🏗️ Build

Prodüksiyon için build oluşturun:
```bash
npm run build
```

Build dosyaları `dist/` klasöründe oluşturulacaktır.

## 📁 Proje Yapısı

```
todo-app-react/
├── public/
│   └── index.html          # Ana HTML şablonu
├── src/
│   ├── App.js              # Ana React bileşeni
│   ├── App.css             # Uygulama stilleri
│   └── index.js            # React giriş noktası
├── package.json            # Proje bağımlılıkları
├── webpack.config.js       # Webpack yapılandırması
└── README.md               # Bu dosya
```

## 💡 Kullanım

### Yeni Todo Ekleme
1. Üstteki input alanına tıklayın
2. Todo metnini yazın
3. **Enter** tuşuna basın

### Todo'yu Düzenleme
- Todo metninin üzerine **çift tıklayın**
- Yeni metni yazın
- Enter tuşuna basın veya başka bir yere tıklayın

### Todo'yu Tamamlama
- Todo'nun solundaki kutucuğa tıklayın
- Veya tümünü tamamlamak için sol üstteki ok işaretine tıklayın

### Todo Silme
- Todo'nun üzerine gelin
- Sağ tarafta görünen × işaretine tıklayın

### Filtreleme
- Alt kısımdan "All", "Active" veya "Completed" seçeneklerine tıklayın

## 🎨 Özelleştirme

Renkleri ve stilleri `src/App.css` dosyasından özelleştirebilirsiniz.

## 📝 Lisans

Bu proje TodoMVC projesinin bir parçası olarak geliştirilmiştir.

## 👨‍💻 Geliştirici

React ile geliştirilmiş modern bir Todo uygulaması.

---

**İyi çalışmalar! 🎉**
