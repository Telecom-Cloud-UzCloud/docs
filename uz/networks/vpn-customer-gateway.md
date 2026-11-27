# Mijoz VPN shlyuzlari

**Mijoz VPN shlyuzi** — site-to-site tunnelning masofaviy tomoni tavsifi: ofisingiz yoki boshqa bulutning VPN shlyuzi. U VPC’da VPN ulanish yaratishda ishlatiladi.

Shlyuzlar **Сети** (Tarmoqlar) boʻlimidagi **Клиентские VPN-шлюзы** (Mijoz VPN shlyuzlari) yorligʻida joylashgan.

![Mijoz VPN shlyuzlari](../../images/net-cgw-list.png)

## Shlyuz qoʻshish

1. **Добавить шлюз** (Shlyuz qoʻshish) ni bosing va **Регион** (Mintaqa) ni tanlang.
2. **Название сети** (Nom) maydoniga shlyuz nomini kiriting.
3. **IP-адрес шлюза** (Shlyuz IP manzili) ni belgilang — masofaviy tomondagi VPN qurilmasining ommaviy manzili.
4. **Сети за шлюзом** (Shlyuz ortidagi tarmoqlar) ni belgilang — masofaviy tarmoqlar CIDR’lari vergul bilan.
5. **Общий ключ IPsec (PSK)** (IPsec umumiy kaliti) ni kiriting — masofaviy tomondagi bilan bir xil.

![Shlyuz qoʻshish](../../images/net-cgw-create-1.png)

6. **Параметры IKE / ESP** (IKE / ESP parametrlari) ni oching va IKE versiyasi, shifrlash, xesh, DH guruhi, kalitlarning amal qilish muddati va Perfect Forward Secrecy’ni masofaviy qurilmadagidek belgilang. Qoʻshimcha ravishda **Dead Peer Detection**, **Force encapsulation** va **Split connections** mavjud.
7. **Добавить шлюз** (Shlyuz qoʻshish) ni bosing.

![IKE / ESP parametrlari](../../images/net-cgw-create-2.png)

> [!TIP]
> Standart holatda mos, ammo eskirgan algoritmlar tanlangan (aes128, sha1, modp1024). Masofaviy qurilma qoʻllab-quvvatlasa, mustahkamroqlaridan foydalaning: **aes256**, **sha256** va **modp2048** yoki undan yuqori guruh.

Soʻng VPC sahifasining **VPN** yorligʻida ulanish yarating — **[VPC VPN shlyuzi](vpc-network/vpn-gateway.md)** ga qarang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[VPC](vpc-network/create-vpc-network.md)**
