# Türkiye Havalimanları Emisyon Atlası

Türkiye'deki havalimanlarının 2021-2025 uçuş emisyonlarını gösteren etkileşimli harita, iç hat uçuşunun neye denk olduğunu gösteren hesaplayıcı ve açık veri tablosu. Sayfa tek dosyadır (`index.html`), sunucu ya da kurulum gerektirmez.

## Dosyalar

- `index.html`: atlas
- `thumb.png`: bağlantı paylaşıldığında görünen görsel
- `turkiye-havalimani-emisyonlari-2021-2025.csv`: havalimanı ve yıl bazında veri
- `CITATION.cff`: atıf bilgisi

## Veri sütunları

`ic_` iç hat, `dis_` dış hat. `co2e_t` tüm uçuş (ton CO2e), `lto_co2_t` iniş ve kalkış (ton CO2), `ucus` iniş ve kalkış sayısı, `yolcu` gelen ve giden yolcu. Her uçuşun emisyonunun yarısı kalkış, yarısı varış havalimanına yazılır.

## Kaynaklar ve lisans

- Emisyon ve uçuş sayısı: Climate TRACE Emissions Inventory v5.10.0, CC BY 4.0, https://climatetrace.org
- Yolcu: DHMİ 2025 Faaliyet Raporu
- NOx referansları: ICAO Aircraft Engine Emissions Databank v32B, EASA
- Harita sınırları: Natural Earth

Değerler bağımsız bir tahmindir, resmi envanter değildir.
