# 🌀 Otomatik Fan Hız Kontrol Sistemi

> STM32F103C8 mikrodenetleyici ve LM35 sıcaklık sensörü kullanarak fan hızını otomatik olarak kontrol eden gömülü sistem projesi.

**Ders:** Gömülü Sistemler — Bilgisayar Mühendisliği Bölümü  
**Üniversite:** Yozgat Bozok Üniversitesi  
**Hazırlayan:** Anıl Mert Temel  
**Yıl:** 2023

---

## 📌 Proje Hakkında

Laptopların uzun süreli kullanımında ısınma sorunu performans kayıplarına yol açmaktadır. Bu proje, **LM35 sıcaklık sensöründen** okunan analog veriyi işleyerek fan hızını **PWM sinyali** ile otomatik olarak kontrol eden bir soğutma sistemi geliştirmeyi amaçlamaktadır.

Sistem sıcaklığa göre fan hızını dinamik olarak ayarlar; böylece laptop gereksiz gürültü üretmeden, ihtiyaç duyduğunda tam güçle soğutulur. Okunan ADC değeri, fan hızı ve sıcaklık bilgisi anlık olarak LCD ekranda gösterilir.

---

## 🖥️ Proteus Simülasyonu

![Proteus Devre Şeması](sema.png)

> Simülasyonda LCD ekranda `ADC: 996 HIZ:% 53 Sicaklik: 80.26` değerleri anlık olarak görüntülenmektedir.

---

## ⚙️ Donanım Bileşenleri

| Bileşen | Açıklama |
|---|---|
| **STM32F103C8 (Blue Pill)** | Ana mikrodenetleyici — HAL kütüphanesi ile programlandı |
| **LM35** | Analog sıcaklık sensörü — her 1°C için 10mV çıkış üretir |
| **L293D** | Motor sürücü entegresi — fan için H-köprüsü görevi görür |
| **DC Fan** | PWM sinyali ile hız kontrolü yapılan soğutma fanı |
| **LCD (LM016L)** | 16x2 karakter ekran — ADC, hız ve sıcaklık bilgisi gösterir |
| **Potansiyometre** | Test amaçlı analog giriş simülasyonu |

---

## 🔄 Çalışma Prensibi

```
[LM35 Sıcaklık Sensörü]
         │
         │  Analog sinyal (10mV/°C)
         ▼
[STM32F103C8 — ADC1]
         │
         │  12-bit ADC dönüşümü (0–4095)
         │  Sıcaklık hesabı: adc × (3.3 / 4095) × 100
         │
    ┌────┴──────────────────────┐
    ▼                           ▼
[PWM — TIM1 CH1]          [LCD Ekran]
    │                           │
    ▼                       ADC, Hız, Sıcaklık
[L293D Motor Sürücü]        bilgisi gösterilir
    │
    ▼
[DC Fan — Hız Kontrolü]
```

---

## 💻 Yazılım

Proje **STM32CubeIDE** ortamında, **STM32 HAL** kütüphanesi kullanılarak C diliyle geliştirilmiştir.

### Kaynak Dosya Yapısı

```
📁 pwm_lcd/
├── Core/
│   ├── Src/
│   │   ├── main.c              # Ana program — ADC okuma, PWM, LCD
│   │   ├── lcd_txt.c           # LCD sürücüsü (4-bit mod)
│   │   └── stm32f1xx_it.c      # Kesme işleyicileri
│   └── Inc/
│       ├── main.h
│       └── lcd_txt.h           # LCD kütüphane başlık dosyası
├── Drivers/                    # STM32 HAL & CMSIS sürücüleri
├── Debug/
│   └── pwm_lcd.hex             # Derlenmiş HEX dosyası
└── pwm_lcd.ioc                 # STM32CubeMX pin konfigürasyonu
```

### Temel Kod Mantığı

```c
lcd_init();  // LCD'yi başlat

while (1) {
    uint16_t adc = 0;
    char mesaj_1[100];

    // ADC'den sıcaklık sensörü verisini oku
    HAL_ADC_Start(&hadc1);
    HAL_ADC_PollForConversion(&hadc1, 100);
    adc = HAL_ADC_GetValue(&hadc1);
    HAL_ADC_Stop(&hadc1);

    // LCD'ye ADC değerini yaz
    sprintf(mesaj_1, "ADC:%4d", adc);
    lcd_puts(0, 0, (int8_t*) mesaj_1);

    // Fan hızını yüzde olarak hesapla ve yaz
    uint16_t hiz = (uint16_t)(adc * 0.0536);  // 100 * adc / 1865
    sprintf(mesaj_1, "HIZ:%%%3d", hiz);
    lcd_puts(0, 8, (int8_t*) mesaj_1);

    // Sıcaklığı hesapla ve yaz (LM35: 10mV/°C)
    float sicaklik = adc * (3.3 / 4095) * 100;
    sprintf(mesaj_1, "Sicaklik : %.2f", sicaklik);
    lcd_puts(1, 0, (int8_t*) mesaj_1);

    // PWM duty cycle'ı sıcaklığa göre ayarla
    TIM1->CCR1 = 4095 - (uint16_t)(adc * 2.2);
    HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1);

    HAL_Delay(100);

    // Fan kontrolü: düşük ADC'de fan durdur
    if (adc <= 3) HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, 0);
    if (adc > 5)  HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, 1);
}
```

---

## 📊 Teknik Özellikler

| Parametre | Değer |
|---|---|
| Mikrodenetleyici | STM32F103C8T6 |
| Geliştirme Ortamı | STM32CubeIDE + CubeMX |
| ADC Çözünürlüğü | 12-bit (0–4095) |
| ADC Kanalı | ADC1 — Channel 0 |
| Timer | TIM1 — Channel 1 (PWM) |
| PWM Periyodu | 4096 tick |
| Timer Prescaler | 8-1 |
| LCD Modu | 4-bit paralel |
| Sıcaklık Formülü | `adc × (3.3 / 4095) × 100` |
| Fan Hız Formülü | `adc × 0.0536` (% cinsinden) |

---

## 🔧 Kurulum ve Derleme

### Gereksinimler

- [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)
- ST-Link programlayıcı
- [Proteus](https://www.labcenter.com/) (simülasyon için)

### Projeyi Açma

1. STM32CubeIDE'yi açın.
2. `File → Import → Existing Projects into Workspace` seçin.
3. `pwm_lcd` klasörünü seçin.
4. `Build` ile derleyin.
5. ST-Link ile kartı bağlayıp `Run` ile yükleyin.

### Sadece HEX Yükleme

```bash
# STM32CubeProgrammer CLI ile
STM32_Programmer_CLI -c port=SWD -w Debug/pwm_lcd.hex -v -rst
```

---

## 🔮 Gelecek Geliştirmeler

- [ ] Bluetooth ile mobil uygulama entegrasyonu
- [ ] Birden fazla sıcaklık sensörü desteği
- [ ] Ayarlanabilir sıcaklık eşik değerleri
- [ ] OLED ekrana geçiş
- [ ] Güç tasarrufu modu

---

## 📄 Lisans

Bu proje akademik amaçlı geliştirilmiştir.

---

*Yozgat Bozok Üniversitesi — Bilgisayar Mühendisliği Bölümü — Gömülü Sistemler Projesi 2023*
