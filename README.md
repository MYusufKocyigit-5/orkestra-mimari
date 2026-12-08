# Orkestra Mimarı

> **Durum: taslak · tasarım aşaması.** Bu depoda henüz kod yok; proje dosyası ve mimari karar burada. Geliştirme Kasım 2026 – Haziran 2027 arasında 5 kişilik ekiple yürüyor.

Küçük bir işletmeye **hangi işini otomatikleştireceğini** söyleyen, bu kararı **işletmenin kendi kayıtlarında ölçen** ve onay alınca **n8n üzerine kuran** bir sistem.

Otomasyon kuran araç çok. Eksik olan karar: hangi iş kurulmaya değer, her adımda kural mı, yapay zekâ mı, insan mı gerekir, ve bu kararın dayanağı ne?

📄 Proje dosyası (12 sayfa): [docs/Orkestra-Mimari-Proje-Dosyasi.pdf](docs/Orkestra-Mimari-Proje-Dosyasi.pdf)

## Dört adım

| Adım | Ne olur | Karar |
|---|---|---|
| 1 · Anlat | Durum makinesiyle yürüyen keşif görüşmesi ("haftada ne yaparsın" değil, "dün ne yaptın") | Süreç haritasını onayla |
| 2 · Planla | İşler açık bir formülle sıralanır: haftalık saat, düzenlilik, istisna, uygunluk, hata riski | Bir işi seç |
| 3 · Dene | Öneri işletmenin kendi kayıtlarında üç yolla yarışır: elle, yalnız kural, kural + model | Modeli tut ya da çıkar |
| 4 · Kur | Reçete n8n akışına çevrilir, **pasif** kurulur | Sahip ve çalışan onayıyla yayına al |

## Beş kapı

Her iş adımı sırayla beş kapıdan geçer. Karar modele bırakılmaz; sürümlü bir karar tablosu (`kapilar.yaml`) ve düz bir değerlendirici verir. Aynı girdi her seferinde aynı reçeteyi üretir.

1. **Veriyi işleyebilir miyiz?** İzin, örnek veri, sorumlu, çalışan onayı yoksa iş bekler; kişisel veri varsa önce gizleme.
2. **Hata olursa ne olur?** Para ve hukuk kararı insanda kalır; doğrulanamayan sonuç otomatik geçmez.
3. **Basit bir kural yeter mi?** Sabit biçimli veri kuralla yapılır, model kullanılmaz.
4. **Model gerekiyorsa hangisi?** En küçük yeterli model; büyüğü ancak ölçülmüş kazanç maliyete değerse.
5. **Nasıl ve ne sıklıkla çalışacak?** n8n akışı ya da mesajlaşma botu; anlık ya da gece toplu.

Her karar, hangi görüşme cevabından ve hangi kural sürümünden doğduğuyla birlikte **karar izine** yazılır.

## İlk kit: sipariş kaydını birleştirme

```
Pazaryeri API (sabit biçim) ──kural──────────┐
                                             ├─► Doğrula (ürün kodu, adet, mükerrer) ─► Sipariş tablosu
WhatsApp / e-posta / not ──küçük model───────┘                    │
                                                                  └─ emin değil ─► Çalışana sor (Telegram)
```

Aynı işin iki kanalı, beş kapının neyi ayırdığının en kısa kanıtı: biri 3. kapıda durur (model gereksiz), öbürü 4. kapıya geçer.

## Ölçüm

100 gerçek kayıt (kişisel alanlar sentetik değerlerle gizlenmiş), iki kişinin bağımsız etiketlediği dondurulmuş altın set, her yol için dört sayı: doğru sonuç, yanlış otomatik sonuç, insana düşen kayıt, toplam insan süresi. Sonuç tek bir yüzde değil, **risk–kapsama eğrisi**: "sıfır yanlış istiyorsanız kayıtların şu kadarı otomatik geçer."

## Mimari

- **Python + FastAPI + SQLite**; sayısal ve karar veren her şey kodda, model yalnız iki yerde (mülakatçı, bilgi çıkarıcı) ve yalnız gizlenmiş metinde.
- **n8n** kendi sunucuda; akışlar API ile pasif oluşturulur, onaydan sonra etkinleşir. Kullanıcının hesap anahtarları sisteme hiç gelmez.
- Planlanan API: `POST /analiz`, `GET /recete/{id}`, `GET /recete/{id}/n8n`, `POST /recete/{id}/kur`, `GET /karar-izi/{id}`.

## Etik

İşi otomatikleştirecek plan, o işi yapan **çalışana** onaylatılır; **vetosu nihaidir**. Çıktı "bu kişinin işi kaldırılabilir" değil, "bu adım kuralla yapılabilir" düzeyindedir. Düzeltme kayıtları performans ölçümünde kullanılmaz.

## Takvim

- **Faz 1 (Kasım – Mart):** altın set, görüşmeler, karar tablosu, Şablon A ve B, üç yollu ölçüm, n8n kurulumu. Geçiş ölçütü: kit uçtan uca çalışıyor ve 100 kayıtta ölçüm tamam.
- **Faz 2 (Mart – Haziran):** çok kiracılı barındırma, gerçek işletme denemesi, isteğe bağlı ağ izleme kiti.

---
Muhammed Yusuf Koçyiğit · [GitHub](https://github.com/MYusufKocyigit-5)
