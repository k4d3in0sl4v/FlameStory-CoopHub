![Flame Story · CoopHub](docs/cover.png)

<div align="center">

<a href="https://github.com/k4d3in0sl4v/FlameStory-COOP">COOP</a> &nbsp; / &nbsp; <b>CoopHub</b> &nbsp; / &nbsp; <a href="https://github.com/k4d3in0sl4v/FlameStory-CoopSave">CoopSave</a> &nbsp; / &nbsp; <a href="https://github.com/k4d3in0sl4v/FlameStory-CoopChaos">CoopChaos</a>

</div>

# Flame Story · CoopHub

Спільне меню для збережень, позначок на карті та ефектів хаосу. Відкривається в грі без виходу із сесії.

**[Завантажити всі 4 моди](https://github.com/k4d3in0sl4v/FlameStory-COOP/raw/refs/heads/main/downloads/FlameStory-Suite-0.3.zip)** &nbsp; · &nbsp; [Лише CoopHub](https://github.com/k4d3in0sl4v/FlameStory-CoopHub/raw/refs/heads/main/downloads/FlameStory-CoopHub.zip) &nbsp; · &nbsp; [Контрольні суми](downloads/SHA256SUMS.txt)

> **Сумісність** · Windows x86 · Flame Story 1.7 · SA:COOP 0.3.5 · протокол 67

## Встановлення

Для першого встановлення виберіть **усі 4 моди**. Окремий ZIP призначений для оновлення компонента. Меню потребує MoonLoader з Lua 5.1, CoopHub, CoopSave і CoopChaos одночасно.

Закрийте гру, зробіть резервну копію й розпакуйте ZIP у папку з `gta-sa.exe` на кожному ПК. 

## Керування

| Типова клавіша | Дія |
| --- | --- |
| `Insert` | Відкрити або закрити CoopHub |
| `F6` | Збереження |
| `F10` | Ефекти хаосу |
| `F9` | Мережеве меню SA:COOP |

Клавіші можна перепризначити. Якщо попередня збірка вже має власні налаштування, діють вони.

### Якщо меню не відкривається

Перевірте у `moonloader/moonloader.log`, чи завантажився CoopHub. У папці `moonloader/lib` мають бути обидві бібліотеки — `coopSave.dll` і `coopChaos.dll`. У підпапці `CoopHub` потрібні Waypoint.lua, SavePoint.lua та Chaos.lua.

---

[Файли для гри](install/) · [Скрипти Lua](install/moonloader/) · [Архів першої публікації](archive/)
