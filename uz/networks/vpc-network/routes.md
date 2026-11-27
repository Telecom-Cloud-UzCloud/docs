# Marshrutlar va xususiy shlyuzlar

## Statik marshrutlar

VPC sahifasining **Маршруты** (Marshrutlar) yorligʻida router statik marshrutlari belgilanadi: manzil tarmogʻiga trafikni router koʻrsatilgan manzilga (next hop) yuboradi, masalan VPN shlyuz serveriga yoki boshqa maydonchaga. Marshrutlarsiz VPC ichidagi va internetga trafik odatdagidek oʻtadi.

1. **Добавить маршрут** (Marshrut qoʻshish) ni bosing.
2. **Сеть назначения (CIDR)** (Manzil tarmogʻi) ni belgilang, masalan `192.168.50.0/24`. U VPC oraligʻi ichida boʻlishi mumkin emas.
3. **Следующий переход (next hop)** (Keyingi oʻtish) ni belgilang — router trafikni u orqali yuboradigan IP manzil, odatda VPC quyi tarmogʻidagi server.
4. **Добавить маршрут** (Marshrut qoʻshish) ni bosing.

![Marshrut qoʻshish](../../../images/net-vpc-route-add.png)

## Xususiy shlyuzlar

**Xususiy shlyuz** VPC’ni internetga chiqmasdan xususiy tarmoqqa, masalan maʼlumotlar markazi tarmogʻiga ulaydi. **Частные шлюзы** (Xususiy shlyuzlar) yorligʻida **Добавить шлюз** (Shlyuz qoʻshish) ni bosing va belgilang:

- xususiy tarmoqdagi shlyuz **IP-адрес** (IP manzil), **Шлюз** (Shlyuz) va **Маска** (Niqob);
- shlyuz orqali trafik uchun **ACL-список** (ACL roʻyxati);
- **Source NAT через этот шлюз** (Ushbu shlyuz orqali source NAT) — VPC’ga shu shlyuz orqali tashqariga chiqishga ruxsat berish.

![Xususiy shlyuz](../../../images/net-vpc-private-gw.png)

> [!NOTE]
> Xususiy tarmoq parametrlarini (manzillar, VLAN) UzCloud qoʻllab-quvvatlash xizmati bilan oldindan kelishib oling.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[VPC](create-vpc-network.md)**
> - **[VPC VPN shlyuzi](vpn-gateway.md)**
