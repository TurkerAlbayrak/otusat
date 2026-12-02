# OTUSAT OBC – 1. Hafta: STM32 Altyapısının Hazırlanması

> **Sorumlu:** Türker – OBC Yazılım Sorumlusu
> **Tarih:** 23–29 Kasım
> **Hedef MCU:** STM32F407VGT6 (STM32F407G-DISC1 Discovery kartı)

CubeSat OBC (On-Board Computer) yazılımının temel altyapısı kuruldu. HAL tabanlı, CubeMX ile yapılandırılmış ve modüler dosya yapısında (her çevre birimi için ayrı `.c/.h`) bir firmware hazırlandı. Bu hafta elimizde fiziksel kart olmadığı için kod, **Renode** simülatöründe sanal bir STM32F4 Discovery kartı üzerinde çalıştırıldı ve debug edildi. Kodda hiçbir değişiklik yapmadan gerçek karta da yüklenebilir.

![Görev tanımı](ilkhafta.png)

---

## İçindekiler
1. [Görevler ve Durum](#1-görevler-ve-durum)
2. [Klasör Yapısı](#2-klasör-yapısı)
3. [Kullanılan Araçlar](#3-kullanılan-araçlar)
4. [CubeMX Yapılandırması](#4-cubemx-yapılandırması)
5. [Kodun Açıklaması](#5-kodun-açıklaması)
6. [Derleme](#6-derleme)
7. [Renode ile Simülasyon (UART Çıktısı)](#7-renode-ile-simülasyon-uart-çıktısı)
8. [Debug (Breakpoint, Değişken İzleme)](#8-debug-breakpoint-değişken-izleme)
9. [Gerçek Karta Geçiş](#9-gerçek-karta-geçiş)
10. [Karşılaşılan Sorunlar ve Çözümleri](#10-karşılaşılan-sorunlar-ve-çözümleri)
11. [Git](#11-git)
12. [Teslim](#12-teslim)

---

## 1. Görevler ve Durum

| # | Görev | Durum | Nasıl yapıldı |
|---|---|---|---|
| 1 | STM32CubeIDE, CubeMX yapılandırması ve ST-LINK debug sisteminin kurulması | ✅ | CubeIDE 2.2.0 + CubeMX kuruldu, proje oluşturuldu. Kart olmadığı için ST-LINK yerine Renode'un GDB sunucusu kullanıldı (aynı GDB altyapısı). |
| 2 | GPIO, timer ve UART uygulamaları | ✅ | LED'ler (PD12–PD15), buton (PA0), TIM2 1 Hz kesmesi, USART2 115200 baud |
| 3 | UART üzerinden bilgisayara debug mesajı gönderme | ✅ | `printf` → `__io_putchar` → `HAL_UART_Transmit` yönlendirmesi |
| 4 | Git deposunun oluşturulması ve kodların düzenlenmesi | ✅ | Bu depo. CubeMX'te "her çevre birimi için ayrı .c/.h" seçeneği açık. |

**Teslim:** UART üzerinden çalışan debug çıktısı → [12. Teslim](#12-teslim)

---

## 2. Klasör Yapısı

```
otusat/
├── .gitignore
└── otusatfirstweek/                  ← 1. hafta CubeIDE projesi
    ├── otusatfirstweek.ioc           ← CubeMX yapılandırması (pinler, saat, çevre birimleri)
    ├── .project / .cproject          ← CubeIDE proje dosyaları
    ├── .mxproject                    ← CubeMX'in ürettiği dosya listesi
    ├── STM32F407VGTX_FLASH.ld        ← Linker script (Flash'tan çalıştırma)
    ├── STM32F407VGTX_RAM.ld          ← Linker script (RAM'den çalıştırma, kullanılmıyor)
    ├── Core/
    │   ├── Inc/                      ← Başlık dosyaları (main.h, gpio.h, tim.h, usart.h, ...)
    │   ├── Src/
    │   │   ├── main.c                ← Uygulama kodu (printf yönlendirme, timer callback, ana döngü)
    │   │   ├── gpio.c                ← LED ve buton pin ayarları (CubeMX üretti)
    │   │   ├── tim.c                 ← TIM2 ayarları + NVIC (CubeMX üretti)
    │   │   ├── usart.c               ← USART2 ayarları (CubeMX üretti)
    │   │   ├── stm32f4xx_it.c        ← Kesme fonksiyonları (TIM2_IRQHandler burada)
    │   │   ├── stm32f4xx_hal_msp.c   ← Düşük seviye donanım başlatma
    │   │   ├── syscalls.c            ← printf'in _write → __io_putchar zinciri
    │   │   ├── sysmem.c / system_stm32f4xx.c
    │   └── Startup/startup_stm32f407vgtx.s   ← Reset vektörü, kesme tablosu
    ├── Drivers/                      ← ST HAL ve CMSIS kütüphaneleri (CubeMX kopyaladı)
    ├── obc.resc                      ← Renode: normal çalıştırma scripti
    ├── obc_debug.resc                ← Renode: debug scripti (debugger bekler)
    ├── ilkhafta.png                  ← Görev tanımı
    ├── obcteslim.png                 ← TESLİM: UART debug çıktısı
    ├── obc.png                       ← CubeIDE + Renode birlikte çalışırken
    ├── obc_debug.png                 ← Breakpoint'te durmuş debug ekranı
    └── obc_debug2.png                ← Debug + UART çıktısı aynı anda
```

`Debug/` klasörü (derleme çıktıları: `.elf`, `.o`, `.map`) `.gitignore` ile depoya alınmıyor. Projeyi derleyen herkes kendisi üretir.

---

## 3. Kullanılan Araçlar

| Araç | Sürüm | Görevi |
|---|---|---|
| STM32CubeIDE | 2.2.0 | Kod yazma, derleme, debug |
| STM32CubeMX | (CubeIDE ile birlikte + ayrı kurulum) | Pin/saat/çevre birimi yapılandırması, kod üretimi |
| STM32CubeProgrammer | 2.23.0 | Gerçek karta yükleme (kart gelince kullanılacak) |
| GNU Tools for STM32 (arm-none-eabi-gcc) | 14.3 | Derleyici, CubeIDE içinde |
| arm-none-eabi-gdb | 14.3 | Debugger, CubeIDE içinde |
| Renode | 1.17.1 | STM32F4 Discovery simülatörü |
| Git | 2.51 | Sürüm kontrolü |

---

## 4. CubeMX Yapılandırması

Proje **File → New → STM32 Project → Board Selector → `STM32F407G-DISC1`** ile oluşturuldu. Kart seçildiği için LED ve buton pinleri isimleriyle otomatik geldi.

### 4.1 Saat (Clock) Ağacı

```
HSI (16 MHz) ─► PLL (M=8, N=168, P=2) ─► SYSCLK = 168 MHz
                                          ├─ AHB  /1 ─► HCLK  = 168 MHz
                                          ├─ APB1 /4 ─► PCLK1 =  42 MHz ─► APB1 Timer clock = 84 MHz (TIM2 burada)
                                          └─ APB2 /2 ─► PCLK2 =  84 MHz
```
- Hesap: 16 MHz / 8 = 2 MHz → × 168 = 336 MHz (VCO) → / 2 = **168 MHz**
- APB1 bölücüsü 1'den farklı olduğu için APB1'deki timer'lar PCLK1'in **2 katı** ile çalışır: 42 × 2 = **84 MHz**
- Flash latency: 5 wait state (168 MHz için gerekli)
- Not: Kaynak olarak HSI (dahili osilatör) seçili. Gerçek kartta daha hassas zamanlama için HSE (8 MHz harici kristal) seçilebilir. Bkz. [9. Gerçek Karta Geçiş](#9-gerçek-karta-geçiş)

### 4.2 Pin Atamaları

| Pin | Mod | Etiket | Kullanım |
|---|---|---|---|
| PD12 | GPIO_Output (Push-Pull) | LD4 – Yeşil LED | TIM2 kesmesinde her saniye yanıp söner |
| PD13 | GPIO_Output | LD3 – Turuncu LED | Butona basılıyken yanar |
| PD14 | GPIO_Output | LD5 – Kırmızı LED | (ayrıldı) |
| PD15 | GPIO_Output | LD6 – Mavi LED | (ayrıldı) |
| PA0 | GPIO / EXTI0 | B1 – Mavi buton | Ana döngüde okunuyor (`HAL_GPIO_ReadPin`) |
| PA2 | USART2_TX | – | Debug çıktısı (MCU → PC) |
| PA3 | USART2_RX | – | Debug girişi (PC → MCU) |
| PA13 / PA14 | SYS_SWDIO / SWCLK | – | ST-LINK debug bağlantısı (Serial Wire) |

### 4.3 TIM2 – 1 Hz Kesme

| Ayar | Değer |
|---|---|
| Clock Source | Internal Clock |
| Prescaler (PSC) | 8399 |
| Counter Mode | Up |
| Counter Period (ARR) | 9999 |
| NVIC | TIM2 global interrupt **açık** |

**Hesap:**
```
f_kesme = f_timer / ((PSC + 1) × (ARR + 1))
        = 84 000 000 / (8400 × 10000)
        = 1 Hz   → her 1 saniyede bir kesme
```
Timer önce 84 MHz'i 8400'e bölüp 10 kHz'lik bir sayma hızı elde ediyor. Sonra 10000'e kadar sayıp taşıyor, taşınca kesme üretiyor.

### 4.4 USART2

| Ayar | Değer |
|---|---|
| Mode | Asynchronous |
| Baud Rate | 115200 |
| Word Length | 8 bit |
| Parity | None |
| Stop Bits | 1 |
| Kısa gösterim | **115200 8N1** |

### 4.5 Project Manager

- **Code Generator → "Generate peripheral initialization as a pair of '.c/.h' files per peripheral"** açık.
  Böylece `gpio.c`, `tim.c` ve `usart.c` ayrı dosyalara üretildi, `main.c` sade kaldı. Görevdeki "modüler yapı / kodların düzenlenmesi" maddesi bu sayede karşılandı.

---

## 5. Kodun Açıklaması

> ⚠️ **Önemli kural:** CubeMX her "Generate Code" yaptığında dosyaları yeniden yazar. Sadece `/* USER CODE BEGIN xxx */` ile `/* USER CODE END xxx */` arasına yazılan kod korunur. Bütün kullanıcı kodu bu bloklara yazıldı.

### 5.1 `printf` → UART yönlendirmesi (`main.c`, USER CODE 0)

```c
int __io_putchar(int ch)            // printf -> UART2
{
  HAL_UART_Transmit(&huart2, (uint8_t *)&ch, 1, HAL_MAX_DELAY);
  return ch;
}
```
**Nasıl çalışır?**
```
printf("...")  →  newlib  →  _write()  (syscalls.c)  →  __io_putchar()  →  HAL_UART_Transmit()  →  USART2 TX (PA2)
```
CubeIDE'nin ürettiği `syscalls.c` dosyasındaki `_write()` fonksiyonu her karakter için `__io_putchar()` çağırır. Biz bu fonksiyonu tanımlayıp karakteri UART'a gönderiyoruz. Böylece projede normal `printf` kullanılabiliyor.

### 5.2 Timer kesme callback'i (`main.c`, USER CODE 0)

```c
volatile uint32_t tick_s = 0;      // geçen saniye sayısı
volatile uint8_t  tick_flag = 0;   // "yeni saniye oldu" bayrağı

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
  if (htim->Instance == TIM2) {     // 1 Hz
    HAL_GPIO_TogglePin(GPIOD, GPIO_PIN_12);   // yeşil LED
    tick_s++;
    tick_flag = 1;
  }
}
```
**Kesme zinciri** (debug'da call stack'te birebir görüldü, bkz. [8](#8-debug-breakpoint-değişken-izleme)):
```
TIM2 taşma → NVIC → TIM2_IRQHandler() (stm32f4xx_it.c)
                  → HAL_TIM_IRQHandler(&htim2) (HAL)
                  → HAL_TIM_PeriodElapsedCallback()  ← bizim fonksiyonumuz
```
- **Neden `volatile`?** Bu değişkenler hem kesmede hem ana döngüde kullanılıyor. `volatile` olmazsa derleyici, optimizasyon yaparken değerin değişmeyeceğini varsayıp ana döngüde hep eski değeri okuyabilir.
- **Neden printf kesmenin içinde değil?** Kesme fonksiyonları kısa olmalıdır. `printf` + `HAL_UART_Transmit` yavaş ve bloklayıcı işlemler. Bu yüzden kesme sadece bayrak kaldırıyor, yazdırma işini ana döngü yapıyor.

### 5.3 Başlangıç (`main()`, USER CODE 2)

```c
setvbuf(stdout, NULL, _IONBF, 0);   // printf tamponsuz
HAL_TIM_Base_Start_IT(&htim2);      // TIM2'yi kesme modunda başlat
printf("\r\n[OBC] Boot OK - STM32F407 @ %lu Hz\r\n", HAL_RCC_GetHCLKFreq());
```
- `setvbuf(..., _IONBF, ...)`: Normalde newlib `printf` çıktısını bir tamponda biriktirip `\n` görünce gönderir. Tamponu kapattık, her karakter anında UART'a gidiyor.
- `HAL_TIM_Base_Start_IT`: CubeMX timer'ı ayarlıyor ama **başlatmıyor**. Kesmeli modda başlatmak bizim işimiz.
- Boot mesajında `HAL_RCC_GetHCLKFreq()` ile saat frekansını yazdırıyoruz. 168000000 görmek, saat ayarının doğru olduğunu kanıtlıyor.

### 5.4 Ana döngü (`main()`, USER CODE 3)

```c
while (1)
{
  if (tick_flag) {
    tick_flag = 0;
    printf("[OBC] uptime=%lu s\r\n", tick_s);
  }
  // Buton (PA0) basılıyken turuncu LED (PD13) yanar
  HAL_GPIO_WritePin(GPIOD, GPIO_PIN_13,
      HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) ? GPIO_PIN_SET : GPIO_PIN_RESET);
}
```
- Bayrak kalkınca uptime yazdırılıyor (saniyede 1 satır).
- Buton sürekli okunup turuncu LED'e yansıtılıyor (GPIO giriş + çıkış örneği).

### 5.5 Beklenen davranış

| Olay | Sonuç |
|---|---|
| Açılış | UART'ta `[OBC] Boot OK - STM32F407 @ 168000000 Hz` |
| Her 1 saniye | Yeşil LED (PD12) durum değiştirir + UART'ta `[OBC] uptime=N s` |
| Mavi butona basılı | Turuncu LED (PD13) yanar |

---

## 6. Derleme

**CubeIDE:** Projeyi seçip **Project → Build Project** (`Ctrl+B`).

Başarılı derleme çıktısı:
```
arm-none-eabi-size  otusatfirstweek.elf
   text    data     bss     dec     hex filename
  16388     104    2056   18548    4874 otusatfirstweek.elf
Build Finished. 0 errors, 0 warnings.
```
| Bölüm | Anlamı | Boyut |
|---|---|---|
| text | Kod + sabitler (Flash) | 16.0 KB / 1024 KB |
| data | Başlangıç değeri olan değişkenler (Flash'tan RAM'e kopyalanır) | 104 B |
| bss | Sıfırla başlayan değişkenler (RAM) | 2056 B |

Çıktı dosyası: `otusatfirstweek/Debug/otusatfirstweek.elf`

---

## 7. Renode ile Simülasyon (UART Çıktısı)

### 7.1 Neden Renode?
Fiziksel kart henüz elimizde yok. [Renode](https://renode.io), Antmicro'nun açık kaynak simülatörü. STM32F4 Discovery kartını (işlemci, GPIO, timer, UART, NVIC) yazılımla taklit ediyor. Derlediğimiz `.elf` dosyası **hiç değiştirilmeden** gerçek karttaymış gibi çalışıyor.

### 7.2 Kurulum
1. https://github.com/renode/renode/releases → en son sürümün **Assets** bölümünden `renode_X.Y.Z.msi`
2. Kurulumu bitir (varsayılan yol: `C:\Program Files\Renode`)

### 7.3 `obc.resc` – Normal çalıştırma scripti

```
using sysbus
mach create "obc"
machine LoadPlatformDescription @platforms/boards/stm32f4_discovery-kit.repl
sysbus.timer2 Frequency 84000000
sysbus LoadELF @C:/otusat/otusatfirstweek/Debug/otusatfirstweek.elf
showAnalyzer sysbus.usart2
machine StartGdbServer 3333
start
```

| Satır | Ne yapar |
|---|---|
| `using sysbus` | Komutlarda `sysbus.` önekini kısaltmaya izin verir |
| `mach create "obc"` | "obc" adında yeni bir sanal makine oluşturur |
| `machine LoadPlatformDescription @.../stm32f4_discovery-kit.repl` | Makineyi STM32F4 Discovery kartı olarak tanımlar (CPU, bellek, çevre birimleri, LED'ler, buton) |
| `sysbus.timer2 Frequency 84000000` | **Önemli düzeltme:** Renode'da TIM2 varsayılan olarak 10 MHz ile sayıyor. Gerçek karttaki 84 MHz'e eşitliyoruz, yoksa 1 saniyelik kesme ~8.4 saniyede bir gelir. Bkz. [10](#10-karşılaşılan-sorunlar-ve-çözümleri) |
| `sysbus LoadELF @...elf` | Derlenen programı sanal Flash'a yükler (gerçek kartta "flash'a yazma" adımının karşılığı) |
| `showAnalyzer sysbus.usart2` | USART2 için bir terminal penceresi açar (gerçek kartta USB-TTL + PuTTY'nin karşılığı) |
| `machine StartGdbServer 3333` | 3333 portunda GDB sunucusu açar (gerçek kartta ST-LINK GDB server'ın karşılığı) |
| `start` | Simülasyonu başlatır |

### 7.4 Çalıştırma
1. **Renode**'u aç
2. Renode konsoluna yaz:
   ```
   include @C:/otusat/otusatfirstweek/obc.resc
   ```
3. `obc:sysbus.usart2` penceresi açılır ve çıktı akmaya başlar:
   ```
   [OBC] Boot OK - STM32F407 @ 168000000 Hz
   [OBC] uptime=1 s
   [OBC] uptime=2 s
   ...
   ```
4. Durdurmak için Renode konsoluna: `quit`

> Renode konsolunda çıkan `[WARNING] ... Unhandled write ...` satırları normaldir. Simülatörün birebir modellemediği bazı register bitlerini (flash önbelleği, SYSCFG vb.) bildiriyor, programın çalışmasını etkilemiyor.

### 7.5 Sonuç

**CubeIDE (0 hata ile derleme) + Renode konsolu + UART çıktısı birlikte:**

![CubeIDE ve Renode](obc.png)

Sol üstte `obc:sysbus.usart2` penceresinde boot mesajı ve saniyede bir artan uptime. Sol altta Renode konsolunda `include` komutu ve "Starting emulation...". Sağda Renode log'u (ELF'in 0x08000000'a yüklenmesi, GDB sunucusunun 3333 portunda başlaması). Altta CubeIDE build çıktısı: **0 errors, 0 warnings**.

---

## 8. Debug (Breakpoint, Değişken İzleme)

### 8.1 Mantık
```
Gerçek kart:  CubeIDE ──GDB──► ST-LINK GDB Server ──SWD──► STM32F407
Bizde:        CubeIDE ──GDB──► Renode GDB Server (localhost:3333) ──► Sanal STM32F407
```
CubeIDE iki durumda da aynı `arm-none-eabi-gdb` debugger'ını kullanıyor. Sadece bağlandığı hedef farklı. Breakpoint, adım adım çalıştırma, değişken ve register okuma özelliklerinin hepsi aynı şekilde çalışıyor.

### 8.2 `obc_debug.resc` – Debug scripti

```
using sysbus
mach create "obc"
machine LoadPlatformDescription @platforms/boards/stm32f4_discovery-kit.repl
sysbus.timer2 Frequency 84000000
sysbus LoadELF @C:/otusat/otusatfirstweek/Debug/otusatfirstweek.elf
showAnalyzer sysbus.usart2
machine StartGdbServer 3333 true
```
`obc.resc` dosyasından iki farkı var:
- Sonda **`start` yok.** Program hemen koşmaya başlamaz, debugger'ı bekler. Böylece en baştan (`main`'in ilk satırından) yakalayabiliriz.
- `StartGdbServer 3333 **true**`: `true` = *autostart*. GDB bağlandığı anda simülasyon kendiliğinden başlar.

### 8.3 CubeIDE Debug Ayarı (bir kere yapılır)

**Run → Debug Configurations… → GDB Hardware Debugging → sağ tık → New Configuration**

| Sekme | Ayar | Değer |
|---|---|---|
| Main | Project | `otusatfirstweek` |
| Main | C/C++ Application | `Debug/otusatfirstweek.elf` |
| Debugger | GDB Command | `C:\ST\STM32CubeIDE_2.2.0\STM32CubeIDE\plugins\com.st.stm32cube.ide.mcu.externaltools.gnu-tools-for-stm32.14.3.rel1.win32_1.0.100.202602081740\tools\bin\arm-none-eabi-gdb.exe` |
| Debugger | Use remote target | ☑ |
| Debugger | JTAG Device | `Generic TCP/IP` |
| Debugger | Host / Port | `localhost` / `3333` |
| Startup | Reset and Delay | ☐ (kapalı) |
| Startup | Halt | ☐ (kapalı) |
| Startup | Load image | ☐ (kapalı, ELF'i Renode zaten yüklüyor) |
| Startup | Load symbols | ☑ |
| Startup | Set breakpoint at | ☑ `main` |
| Startup | Resume | ☑ |

> ⚠️ CubeIDE'deki böcek butonuna **doğrudan basma**. CubeIDE projeyle birlikte otomatik bir **ST-LINK** ayarı (STM32 C/C++ Application) oluşturuyor ve o ayarla başlatırsa ST-LINK arar. Böceğin **yanındaki oktan** `GDB Hardware Debugging` ayarını seç.

### 8.4 Debug Oturumu Adımları

**Sıra önemli: önce Renode, sonra CubeIDE.**

1. Renode'u aç, konsola yaz:
   ```
   include @C:/otusat/otusatfirstweek/obc_debug.resc
   ```
   Konsolda `GDB server with all CPUs started on port :3333` satırı görünmeli.
2. CubeIDE'de böceğin yanındaki oktan **GDB Hardware Debugging** ayarını seç.
3. "Switch to Debug perspective?" sorusuna **Switch** de.
4. Program `main()` fonksiyonunun ilk satırında durur.
5. `main.c` dosyasında `tick_s++;` satırının sol kenarına **çift tıkla**. Breakpoint (mavi nokta) konur.
6. **F8 (Resume)** ile devam et. 1 saniye sonra timer kesmesi gelir ve program breakpoint'te durur.
7. **Expressions** penceresine `tick_s` ekle. Her F8'de 1 artar.
8. Bitirmek için CubeIDE'de kırmızı kare (Terminate), Renode konsolunda `quit`.

**Kısayollar:**

| Tuş | İşlev |
|---|---|
| F8 | Resume: sonraki breakpoint'e kadar çalış |
| F6 | Step Over: tek satır ilerle, fonksiyonun içine girme |
| F5 | Step Into: fonksiyonun içine gir |
| F7 | Step Return: bulunulan fonksiyondan çık |
| Kırmızı kare | Debug oturumunu sonlandır |

### 8.5 Sonuç

**Breakpoint'te durmuş program:**

![Debug ekranı](obc_debug.png)

- **Debug penceresi (sol):** `otusatfirstweek Debug [GDB Hardware Debugging]`, `Thread #1 (Suspended : Breakpoint)`
- **Call stack**, yukarıdan aşağı:
  ```
  HAL_TIM_PeriodElapsedCallback()  main.c:70          ← breakpoint burada (tick_s++)
  HAL_TIM_IRQHandler()             stm32f4xx_hal_tim.c
  TIM2_IRQHandler()                stm32f4xx_it.c:209
  <signal handler called>                             ← donanım kesmesi girişi
  HAL_GPIO_ReadPin()               stm32f4xx_hal_gpio.c
  main()                           main.c:126         ← kesme geldiğinde ana döngü buton okuyordu
  ```
  Bu zincir, [5.2](#52-timer-kesme-callbacki-mainc-user-code-0)'de anlatılan kesme akışının **gerçekten** bu şekilde çalıştığını gösteriyor. Ana döngü butonu okurken TIM2 araya girmiş.
- **Expressions (sağ):** `tick_s` = `volatile uint32_t` = **27**

**Debug ve UART çıktısı aynı anda:**

![Debug ve UART](obc_debug2.png)

Program `tick_s++` satırında dururken UART penceresinde son satır `uptime=27 s`, Expressions penceresinde `tick_s = 27`. Debugger'dan okunan değer ile UART'tan gelen değer aynı. Alttaki build çıktısında da **0 errors, 0 warnings** görünüyor.

---

## 9. Gerçek Karta Geçiş

Kart geldiğinde **kod değişmeden** aşağıdaki adımlar yeterli.

### 9.1 UART bağlantısı (USB-TTL çevirici ile)

| STM32F407 Discovery | USB-TTL (CH340 / CP2102 / FT232) |
|---|---|
| PA2 (USART2_TX) | RX |
| PA3 (USART2_RX) | TX |
| GND | GND |

> TX ↔ RX **çapraz** bağlanır. VCC/3.3V **bağlanmaz**, kart güç alır ST-LINK USB'sinden.

COM port numarasını bulmak için PowerShell:
```powershell
Get-CimInstance Win32_PnPEntity | Where-Object Name -match 'COM\d' | Select-Object Name
```
Terminal: PuTTY veya CubeIDE → *Window → Show View → Console → Open Console → Command Shell Console → Serial Port*, **115200 8N1**.

### 9.2 Yükleme ve debug
- CubeIDE: Böceğin yanındaki oktan **STM32 C/C++ Application** (ST-LINK) ayarını seçmek yeterli.
- Veya CubeProgrammer CLI ile (PowerShell):
  ```powershell
  & "C:\Program Files\STMicroelectronics\STM32Cube\STM32CubeProgrammer\bin\STM32_Programmer_CLI.exe" -c port=SWD -w C:\otusat\otusatfirstweek\Debug\otusatfirstweek.elf -v -rst
  ```
  `-c port=SWD` ST-LINK'e bağlanır, `-w` yazar, `-v` doğrular, `-rst` reset atar.

### 9.3 Önerilen iyileştirme
- **RCC → HSE: Crystal/Ceramic Resonator** seçilip PLL kaynağı HSE yapılabilir. Discovery kartında 8 MHz kristal var ve kristal, HSI'dan daha hassas (UART baud hatası ve zamanlama için daha iyi). Simülasyonda fark etmez.

---

## 10. Karşılaşılan Sorunlar ve Çözümleri

| # | Belirti | Sebep | Çözüm |
|---|---|---|---|
| 1 | `main.c:144:1: error: expected identifier or '(' before '}' token` | Ana döngü kodu hem `USER CODE BEGIN 2` hem `USER CODE BEGIN 3` bloğuna yapıştırılmış. İki `while(1)` ve fazladan bir `}` oluşmuş. | `USER CODE 2` bloğuna sadece bir kere çalışan başlangıç kodu, `USER CODE 3` bloğuna döngü içeriği yazıldı. `while (1)` satırını CubeMX zaten üretiyor. |
| 2 | Renode'da `Boot OK` geliyor ama `uptime` satırları ~8 saniyede bir geliyor | Renode'un `stm32f4.repl` dosyasında `timer2` için `frequency: 10000000` (10 MHz) tanımlı. Gerçekte 84 MHz. | `.resc` dosyalarına `sysbus.timer2 Frequency 84000000` eklendi. (`LoadPlatformDescriptionFromString` ile değiştirmeye çalışınca `Error E35` veriyor, çünkü frequency bir constructor parametresi. Çalışma anında property olarak ayarlamak doğru yol.) |
| 3 | `tim.c` içinde `Prescaler = 8339` | CubeMX'te yazım hatası. 1 Hz yerine ~1.007 Hz olur. | CubeMX'te `8399` olarak düzeltildi ve kod yeniden üretildi. **`tim.c` elle düzenlenmedi**, çünkü CubeMX üzerine yazar. |
| 4 | CubeIDE: `could not connect (error 138): Sistem, sürücüyü birleştirilmiş bir sürücüdeki...` | Windows'un Türkçe hata mesajı çevirisi anlamsız ama asıl anlamı: **3333 portunda dinleyen yok**. Renode açık değildi ya da `.resc` yüklenmemişti. | Önce Renode'da `include @.../obc_debug.resc` çalıştırılıp `GDB server ... started on port :3333` satırı görüldü, sonra CubeIDE'de debug başlatıldı. |
| 5 | Debug'a basınca ST-LINK arıyor | Böcek butonu, CubeIDE'nin otomatik oluşturduğu ST-LINK ayarını çalıştırıyor. | Böceğin yanındaki oktan **GDB Hardware Debugging** ayarı seçildi. |

Port kontrolü (PowerShell):
```powershell
Get-NetTCPConnection -LocalPort 3333 -State Listen
```
Sonuç boşsa Renode GDB sunucusu çalışmıyor demektir.

---

## 11. Git

Depo: https://github.com/TurkerAlbayrak/otusat

Depo `C:\otusat` klasöründe. Her hafta yeni bir alt klasör (CubeIDE projesi) eklenecek.

**`.gitignore`:**
```
**/Debug/
**/Release/
**/.settings/
*.launch
```
| Satır | Neden |
|---|---|
| `**/Debug/`, `**/Release/` | Derleme çıktıları (`.o`, `.elf`, `.map`). Kaynak koddan her zaman yeniden üretilebilir, depoyu şişirir. |
| `**/.settings/` | Kişisel IDE ayarları |
| `*.launch` | Kişisel debug ayarları (bilgisayara özel yollar içerir) |

**Yapılan işlemler (PowerShell):**
```powershell
Set-Location C:\otusat
git init -b main
git add .
git commit -m "Hafta 1: GPIO, TIM2 1Hz kesme, USART2 debug ciktisi, Renode simulasyonu"
git remote add origin https://github.com/TurkerAlbayrak/otusat.git
git push -u origin main
```

**Projeyi başka bilgisayarda açmak:**
```powershell
git clone https://github.com/TurkerAlbayrak/otusat.git C:\otusat
```
CubeIDE → *File → Import → General → Existing Projects into Workspace* → `C:\otusat\otusatfirstweek` → Build.

> `.resc` dosyalarındaki ELF yolu (`C:/otusat/otusatfirstweek/...`) mutlak bir yol. Depo başka bir klasöre klonlanırsa bu yol da güncellenmeli.

---

## 12. Teslim

**Teslim: UART üzerinden çalışan debug çıktısı (bilgisayara veri gönderilmesi)**

![Teslim – UART çıktısı](obcteslim.png)

```
[OBC] Boot OK - STM32F407 @ 168000000 Hz
[OBC] uptime=1 s
[OBC] uptime=2 s
```

- `Boot OK` → MCU başladı, saat 168 MHz'e doğru ayarlandı, USART2 çalışıyor.
- `uptime=N s` → TIM2 kesmesi her saniye tetikleniyor, kesme → ana döngü haberleşmesi (volatile bayrak) çalışıyor, `printf` → UART yönlendirmesi çalışıyor.

### Kontrol Listesi
- [x] CubeIDE + CubeMX kurulumu ve proje yapılandırması
- [x] Debug altyapısı (GDB, breakpoint, değişken izleme, call stack). Renode ile, gerçek kartta ST-LINK'e hazır
- [x] GPIO: LED çıkışı + buton girişi
- [x] Timer: TIM2 1 Hz kesme
- [x] UART: 115200 8N1, `printf` yönlendirmesi
- [x] Bilgisayara debug mesajı gönderimi (ekran görüntüleri yukarıda)
- [x] Git deposu ve modüler dosya yapısı

### Sonraki Adımlar (öneri)
- Gerçek kart gelince ST-LINK + USB-TTL ile aynı testin tekrarlanması
- HSE kristaline geçiş
- Debug çıktısının ayrı bir `debug_uart.c/.h` modülüne taşınması ve log seviyeleri (`INFO/WARN/ERR`)
- UART'ın `HAL_UART_Transmit_IT` / DMA ile bloklamayan hale getirilmesi
