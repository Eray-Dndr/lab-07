# Todo List

Todo List, React Native ve Expo kullanarak geliştirdiğim bir yapılacaklar listesi uygulamasıdır. Uygulama üzerinden yeni görevler ekleyebilir ve tamamlanan görevleri listeden kaldırabilirsiniz. Eklenen görevler anlık olarak listeye yansıtılır.

## Özellikler

* Yeni görev ekleme
* Görev silme
* Gerçek zamanlı liste güncelleme
* Boş liste durumunda bilgilendirme mesajı
* Mobil cihazlara uygun kullanıcı arayüzü

## Kullanılan Teknolojiler

* React Native
* Expo
* JavaScript

## Proje Yapısı

```text
todo-list
│
├── assets/
├── components/
│   └── TodoItem.js
│
├── App.js
├── index.js
├── package.json
└── app.json
```

## Kurulum

Projeyi klonladıktan sonra aşağıdaki komutları çalıştırabilirsiniz.

```bash
npm install
npx expo start
```

Uygulamayı Expo Go veya Android Emulator üzerinden çalıştırabilirsiniz.

## Kullandığım Yapılar

* React Functional Components
* `useState`
* `FlatList`
* `TextInput`
* `Button`
* `Keyboard`
* `KeyboardAvoidingView`
* `SafeAreaView`
* Component tabanlı yapı
