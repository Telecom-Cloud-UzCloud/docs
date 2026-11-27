# Ishga tushirish skripti

**Ishga tushirish skripti** — server oʻrnatilganda bajariladigan cloud-init (user data).

1. Server sahifasida **Управление** (Boshqaruv) yorligʻini oching.
2. **Скрипт запуска** (Ishga tushirish skripti) blokida **Изменить** (Oʻzgartirish) ni bosing, skriptni kiriting va saqlang.

![«Управление» yorligʻi](../../../images/vm-tab-manage-1.png)

> [!WARNING]
> Ishga tushirish skriptini oʻzgartirish server holatini oʻzgartiradi: **ishlayotgan server qayta yuklanadi**, **toʻxtatilgan server esa yoqiladi**. Skriptni texnik xizmat koʻrsatish oynasida oʻzgartiring.

> [!NOTE]
> - Skript hajmi **3072 baytdan** oshmasligi kerak. Katta stsenariylar uchun skriptni tashqi manzildan yuklang, masalan `curl -fsSL https://example.com/setup.sh | bash`.
> - Bulut avval berilgan skriptni qaytarmaydi, shuning uchun blokda «Не возвращается облаком» (bulut tomonidan qaytarilmaydi) deb koʻrsatilgan. Skript nusxasini oʻzingizda saqlang.

> [!TIP]
> **Shuningdek qarang:**
>
> - **[Serverni boshqarish](settings.md)**
