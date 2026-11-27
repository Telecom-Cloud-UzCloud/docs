# VPC VPN shlyuzi

**Site-to-site VPN** — VPC va mijoz maydonchasi (ofis routeri yoki boshqa bulut) oʻrtasidagi doimiy IPsec tunnel. U VPC sahifasining **VPN** yorligʻida sozlanadi.

## VPN shlyuz yaratish

**VPN** yorligʻida **Создать VPN-шлюз** (VPN shlyuz yaratish) ni bosing. Bir necha soniyadan soʻng **Публичный адрес шлюза** (Shlyuzning ommaviy manzili) paydo boʻladi — u tunnelning masofaviy tomonida koʻrsatiladi.

## Ulanish yaratish

1. Avval masofaviy tomon parametrlari bilan mijoz VPN shlyuzini qoʻshing — **[Mijoz VPN shlyuzlari](../vpn-customer-gateway.md)** ga qarang.
2. **VPN** yorligʻida **Создать подключение** (Ulanish yaratish) ni bosing.
3. **Клиентский VPN-шлюз** (Mijoz VPN shlyuzi) ni tanlang.
4. Kerak boʻlsa, **Пассивный режим (ждать инициатора)** (Passiv rejim) ni yoqing — bu tomon tunnelni boshlamaydi, mijoz tomonidan ulanishni kutadi.
5. **Создать подключение** (Ulanish yaratish) ni bosing.

![Ulanish yaratish](../../../images/net-vpc-vpn-conn.png)

Ulanish **VPN-подключения** (VPN ulanishlar) jadvalida tomonlar manzillari, PSK kaliti va holati bilan paydo boʻladi.

![VPN ulanishlar](../../../images/net-vpc-vpn.png)

- Koʻz va nusxa belgilari **IPsec-ключ (PSK)** (IPsec kaliti) ni koʻrsatadi va nusxalaydi.
- **Скачать конфиг** (Konfiguratsiyani yuklab olish) — masofaviy tomon uchun tayyor konfiguratsiya.
- **Переподключить** (Qayta ulash) — tunnelni qayta ishga tushirish.
- Savat belgisi ulanishni oʻchiradi.

> [!IMPORTANT]
> Shifrlash parametrlari (IKE/ESP), PSK va shlyuzlar ortidagi tarmoqlar ikkala tomonda mos kelishi kerak. Tunnel koʻtarilmaguncha ulanish «Подключается» (Ulanmoqda) holatida boʻladi.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Mijoz VPN shlyuzlari](../vpn-customer-gateway.md)**
> - **[VPC](create-vpc-network.md)**
