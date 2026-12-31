<div align="center">

# 📡 Основи радіоелектроніки

**Інтерактивний конспект лекцій українською мовою**

Національний університет «Чернігівська політехніка»

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian)
[![PDF](https://img.shields.io/badge/PDF-завантажити-B31B1B?logo=adobeacrobatreader&logoColor=white)](https://github.com/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/releases/latest)
[![Відеолекції](https://img.shields.io/badge/Відеолекції-16-FF0000?logo=youtube&logoColor=white)](https://vim4all.github.io/video/basics/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25606391.svg)](https://doi.org/10.5281/zenodo.25606391)
[![Check notebooks](https://github.com/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/actions/workflows/notebooks.yml/badge.svg)](https://github.com/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/actions/workflows/notebooks.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)
![PySpice](https://img.shields.io/badge/PySpice-ngspice-2E7D32)
![Мова](https://img.shields.io/badge/мова-українська-FFD500?labelColor=0057B7)

</div>

---

> [!NOTE]
> **🇬🇧 In English: Basics of Radio Electronics.** An interactive course on circuit analysis and signals in 16 Jupyter notebooks (two semesters), taught in Ukrainian at Chernihiv Polytechnic National University by Bohdan Pakhaliuk, PhD.
>
> **Topics:** Kirchhoff's laws, nodal and mesh analysis, Thévenin and superposition, the phasor method, power and resonance, mutual inductance and two-port networks, three-phase circuits, transients (classical and Laplace methods, second-order circuits), transmission lines, signals, Fourier series and transforms, correlation and modulation.
>
> **Inside:** formulas with derivations, schematics drawn with SchemDraw, interactive plots with sliders, SPICE simulation in PySpice + ngspice, symbolic calculation in SymPy.
>
> **Video:** [16 video lectures](https://vim4all.github.io/video/basics/) in Ukrainian, with chapters.
>
> Open any notebook in your browser with the **Binder** or **Colab** badge above (nothing to install), or download the **PDF** versions from the [latest release](https://github.com/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/releases/latest). The notebooks are free to reuse under [CC BY 4.0](LICENSE).

**Викладач:** Пахалюк Богдан Петрович, доктор філософії

**Дисципліна:** Основи радіоелектроніки (2 семестри, 16 тем)

**Мова викладання:** українська

## ✨ Що всередині

Кожна тема — окремий Jupyter-зошит, який можна відкрити й виконати незалежно від інших. Одна тема може тривати кілька лекцій.

- 🎬 **[Відеолекції](https://vim4all.github.io/video/basics/)**: 16 відео з розділами, посилання є і в таблиці змісту нижче
- 📖 **Теорія** з формулами та виведеннями
- 🔌 **Схеми**, побудовані кодом у [SchemDraw](https://schemdraw.readthedocs.io/) з умовними позначеннями за ДСТУ
- 🔬 **Інтерактивні графіки**: змінюйте параметри повзунками й одразу бачте результат
- ⚙️ **Моделювання** схем у [PySpice](https://pyspice.fabrice-salvaire.fr/) + [ngspice](https://ngspice.sourceforge.io/)
- 🧮 **Символьні розрахунки** у [SymPy](https://docs.sympy.org/): системи рівнянь, перетворення Лапласа
- ✅ **Питання для самоперевірки** та 📝 **задачі** для самостійного розв'язання в кожному розділі
- 📥 **PDF-версії** тем для читання без Jupyter і друку

## 📥 Завантажити PDF

Готові PDF-версії не зберігаються в репозиторії: вони публікуються як файли [релізу](../../releases/latest). Інтерактивні графіки в PDF показано для значень параметрів за замовчуванням (значення підписано під графіком).

- 📘 [Усі теми одним файлом (PDF)](../../releases/latest/download/Lectures_all.pdf)

**Частина 1:** [Тема 1](../../releases/latest/download/Topic_01.pdf) · [Тема 2](../../releases/latest/download/Topic_02.pdf) · [Тема 3](../../releases/latest/download/Topic_03.pdf) · [Тема 4](../../releases/latest/download/Topic_04.pdf) · [Тема 5](../../releases/latest/download/Topic_05.pdf) · [Тема 6](../../releases/latest/download/Topic_06.pdf) · [Тема 7](../../releases/latest/download/Topic_07.pdf) · [Тема 8](../../releases/latest/download/Topic_08.pdf) · [Тема 9](../../releases/latest/download/Topic_09.pdf)

**Частина 2:** [Тема 10](../../releases/latest/download/Topic_10.pdf) · [Тема 11](../../releases/latest/download/Topic_11.pdf) · [Тема 12](../../releases/latest/download/Topic_12.pdf) · [Тема 13](../../releases/latest/download/Topic_13.pdf) · [Тема 14](../../releases/latest/download/Topic_14.pdf) · [Тема 15](../../releases/latest/download/Topic_15.pdf) · [Тема 16](../../releases/latest/download/Topic_16.pdf)

## 🗺️ Карта курсу

```mermaid
flowchart LR
    subgraph S1["Частина 1 · кола постійного та змінного струму"]
        direction TB
        T1["01 Елементи кола"] --> T2["02 Кірхгоф"] --> T3["03 Вузлові потенціали"] --> T4["04 Контурні струми"] --> T5["05 Еквів. генератор"]
        T5 --> T6["06 Символічний метод"] --> T7["07 Потужність, резонанс"] --> T8["08 Чотириполюсники"] --> T9["09 Трифазні кола"]
    end
    subgraph S2["Частина 2 · перехідні процеси, лінії, сигнали"]
        direction TB
        T10["10 Класичний метод"] --> T11["11 Операторний метод"] --> T12["12 Процеси 2-го порядку"] --> T13["13 Довга лінія"]
        T13 --> T14["14 Сигнали"] --> T15["15 Фур'є"] --> T16["16 Кореляція, модуляція"]
    end
    S1 --> S2
```

## 📚 Зміст

> Натисніть назву теми, щоб переглянути її на GitHub, або ▶️, щоб запустити в Binder чи Google Colab (без встановлення, у браузері).

### Частина 1 · 1-й семестр — кола постійного та змінного струму

| № | Тема | Ключові питання | Binder | Colab | Відео |
|:---:|---|---|:---:|:---:|:---:|
| **01** | [Елементи електричного кола](Тема_01_Елементи_та_перетворення_електричних_кіл.ipynb) | ідеальні та реальні елементи, схеми заміщення, еквівалентні перетворення, послідовне й паралельне з'єднання | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_01_%D0%95%D0%BB%D0%B5%D0%BC%D0%B5%D0%BD%D1%82%D0%B8_%D1%82%D0%B0_%D0%BF%D0%B5%D1%80%D0%B5%D1%82%D0%B2%D0%BE%D1%80%D0%B5%D0%BD%D0%BD%D1%8F_%D0%B5%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%B8%D1%87%D0%BD%D0%B8%D1%85_%D0%BA%D1%96%D0%BB.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_01_%D0%95%D0%BB%D0%B5%D0%BC%D0%B5%D0%BD%D1%82%D0%B8_%D1%82%D0%B0_%D0%BF%D0%B5%D1%80%D0%B5%D1%82%D0%B2%D0%BE%D1%80%D0%B5%D0%BD%D0%BD%D1%8F_%D0%B5%D0%BB%D0%B5%D0%BA%D1%82%D1%80%D0%B8%D1%87%D0%BD%D0%B8%D1%85_%D0%BA%D1%96%D0%BB.ipynb) | [🎬](https://vim4all.github.io/video/basics/01/) |
| **02** | [Закони Кірхгофа](Тема_02_Закони_Кірхгофа.ipynb) | вузли, гілки, контури; перший і другий закони; складання системи рівнянь | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_02_%D0%97%D0%B0%D0%BA%D0%BE%D0%BD%D0%B8_%D0%9A%D1%96%D1%80%D1%85%D0%B3%D0%BE%D1%84%D0%B0.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_02_%D0%97%D0%B0%D0%BA%D0%BE%D0%BD%D0%B8_%D0%9A%D1%96%D1%80%D1%85%D0%B3%D0%BE%D1%84%D0%B0.ipynb) | [🎬](https://vim4all.github.io/video/basics/02/) |
| **03** | [Метод вузлових потенціалів](Тема_03_Метод_вузлових_потенціалів.ipynb) | алгоритм методу, матриця провідностей, випадок двох вузлів | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_03_%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%B2%D1%83%D0%B7%D0%BB%D0%BE%D0%B2%D0%B8%D1%85_%D0%BF%D0%BE%D1%82%D0%B5%D0%BD%D1%86%D1%96%D0%B0%D0%BB%D1%96%D0%B2.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_03_%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%B2%D1%83%D0%B7%D0%BB%D0%BE%D0%B2%D0%B8%D1%85_%D0%BF%D0%BE%D1%82%D0%B5%D0%BD%D1%86%D1%96%D0%B0%D0%BB%D1%96%D0%B2.ipynb) | [🎬](https://vim4all.github.io/video/basics/03/) |
| **04** | [Метод контурних струмів](Тема_04_Метод_контурних_струмів.ipynb) | алгоритм методу, матриця контурних опорів, перевірка в PySpice | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_04_%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%BA%D0%BE%D0%BD%D1%82%D1%83%D1%80%D0%BD%D0%B8%D1%85_%D1%81%D1%82%D1%80%D1%83%D0%BC%D1%96%D0%B2.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_04_%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%BA%D0%BE%D0%BD%D1%82%D1%83%D1%80%D0%BD%D0%B8%D1%85_%D1%81%D1%82%D1%80%D1%83%D0%BC%D1%96%D0%B2.ipynb) | [🎬](https://vim4all.github.io/video/basics/04/) |
| **05** | [Еквівалентний генератор. Накладення](Тема_05_Метод_еквівалентного_генератора_та_накладення.ipynb) | теорема Тевенена, перетворення «трикутник – зірка», принцип суперпозиції | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_05_%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%B5%D0%BA%D0%B2%D1%96%D0%B2%D0%B0%D0%BB%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B3%D0%BE_%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0_%D1%82%D0%B0_%D0%BD%D0%B0%D0%BA%D0%BB%D0%B0%D0%B4%D0%B5%D0%BD%D0%BD%D1%8F.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_05_%D0%9C%D0%B5%D1%82%D0%BE%D0%B4_%D0%B5%D0%BA%D0%B2%D1%96%D0%B2%D0%B0%D0%BB%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B3%D0%BE_%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%B0_%D1%82%D0%B0_%D0%BD%D0%B0%D0%BA%D0%BB%D0%B0%D0%B4%D0%B5%D0%BD%D0%BD%D1%8F.ipynb) | [🎬](https://vim4all.github.io/video/basics/05/) |
| **06** | [Символічний метод](Тема_06_Символічний_метод.ipynb) | комплексні амплітуди, імпеданс, векторні діаграми, АЧХ і ФЧХ RLC-кола | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_06_%D0%A1%D0%B8%D0%BC%D0%B2%D0%BE%D0%BB%D1%96%D1%87%D0%BD%D0%B8%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_06_%D0%A1%D0%B8%D0%BC%D0%B2%D0%BE%D0%BB%D1%96%D1%87%D0%BD%D0%B8%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4.ipynb) | [🎬](https://vim4all.github.io/video/basics/06/) |
| **07** | [Потужність і резонанс](Тема_07_Потужність_та_резонанс.ipynb) | діюче та середнє значення, потужності, резонанс, добротність, реальний паралельний контур, вплив джерела на смугу | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_07_%D0%9F%D0%BE%D1%82%D1%83%D0%B6%D0%BD%D1%96%D1%81%D1%82%D1%8C_%D1%82%D0%B0_%D1%80%D0%B5%D0%B7%D0%BE%D0%BD%D0%B0%D0%BD%D1%81.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_07_%D0%9F%D0%BE%D1%82%D1%83%D0%B6%D0%BD%D1%96%D1%81%D1%82%D1%8C_%D1%82%D0%B0_%D1%80%D0%B5%D0%B7%D0%BE%D0%BD%D0%B0%D0%BD%D1%81.ipynb) | [🎬](https://vim4all.github.io/video/basics/07/) |
| **08** | [Зв'язані контури. Чотириполюсники](Тема_08_Взаємна_індуктивність_та_чотириполюсники.ipynb) | взаємна індуктивність, зв'язані контури, параметри чотириполюсників | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_08_%D0%92%D0%B7%D0%B0%D1%94%D0%BC%D0%BD%D0%B0_%D1%96%D0%BD%D0%B4%D1%83%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%96%D1%81%D1%82%D1%8C_%D1%82%D0%B0_%D1%87%D0%BE%D1%82%D0%B8%D1%80%D0%B8%D0%BF%D0%BE%D0%BB%D1%8E%D1%81%D0%BD%D0%B8%D0%BA%D0%B8.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_08_%D0%92%D0%B7%D0%B0%D1%94%D0%BC%D0%BD%D0%B0_%D1%96%D0%BD%D0%B4%D1%83%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%96%D1%81%D1%82%D1%8C_%D1%82%D0%B0_%D1%87%D0%BE%D1%82%D0%B8%D1%80%D0%B8%D0%BF%D0%BE%D0%BB%D1%8E%D1%81%D0%BD%D0%B8%D0%BA%D0%B8.ipynb) | [🎬](https://vim4all.github.io/video/basics/08/) |
| **09** | [Трифазні кола](Тема_09_Трифазні_кола.ipynb) | «зірка» і «трикутник», лінійні та фазні величини, нейтральний провід, перекіс фаз, потужність | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_09_%D0%A2%D1%80%D0%B8%D1%84%D0%B0%D0%B7%D0%BD%D1%96_%D0%BA%D0%BE%D0%BB%D0%B0.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_09_%D0%A2%D1%80%D0%B8%D1%84%D0%B0%D0%B7%D0%BD%D1%96_%D0%BA%D0%BE%D0%BB%D0%B0.ipynb) | [🎬](https://vim4all.github.io/video/basics/09/) |

### Частина 2 · 2-й семестр — перехідні процеси, довга лінія, сигнали

| № | Тема | Ключові питання | Binder | Colab | Відео |
|:---:|---|---|:---:|:---:|:---:|
| **10** | [Перехідні процеси. Класичний метод](Тема_10_Перехідні_процеси_класичний_метод.ipynb) | закони комутації, характеристичне рівняння, RL- та RC-кола, вмикання на синусоїду | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_10_%D0%9F%D0%B5%D1%80%D0%B5%D1%85%D1%96%D0%B4%D0%BD%D1%96_%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D0%B8_%D0%BA%D0%BB%D0%B0%D1%81%D0%B8%D1%87%D0%BD%D0%B8%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_10_%D0%9F%D0%B5%D1%80%D0%B5%D1%85%D1%96%D0%B4%D0%BD%D1%96_%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D0%B8_%D0%BA%D0%BB%D0%B0%D1%81%D0%B8%D1%87%D0%BD%D0%B8%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4.ipynb) | [🎬](https://vim4all.github.io/video/basics/10/) |
| **11** | [Операторний метод](Тема_11_Операторний_метод.ipynb) | перетворення Лапласа, закони Кірхгофа в операторній формі, таблиця пар | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_11_%D0%9E%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%BD%D0%B8%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_11_%D0%9E%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%BE%D1%80%D0%BD%D0%B8%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4.ipynb) | [🎬](https://vim4all.github.io/video/basics/11/) |
| **12** | [Перехідні процеси другого порядку](Тема_12_Перехідні_процеси_другого_порядку.ipynb) | послідовне та паралельне RLC: аперіодичний, критичний і коливальний режими | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_12_%D0%9F%D0%B5%D1%80%D0%B5%D1%85%D1%96%D0%B4%D0%BD%D1%96_%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D0%B8_%D0%B4%D1%80%D1%83%D0%B3%D0%BE%D0%B3%D0%BE_%D0%BF%D0%BE%D1%80%D1%8F%D0%B4%D0%BA%D1%83.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_12_%D0%9F%D0%B5%D1%80%D0%B5%D1%85%D1%96%D0%B4%D0%BD%D1%96_%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D0%B8_%D0%B4%D1%80%D1%83%D0%B3%D0%BE%D0%B3%D0%BE_%D0%BF%D0%BE%D1%80%D1%8F%D0%B4%D0%BA%D1%83.ipynb) | [🎬](https://vim4all.github.io/video/basics/12/) |
| **13** | [Довга лінія](Тема_13_Довга_лінія.ipynb) | телеграфне рівняння, відбиття і КСХ, вхідний опір, шлейфи, чвертьхвильовий трансформатор, рефлектометрія | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_13_%D0%94%D0%BE%D0%B2%D0%B3%D0%B0_%D0%BB%D1%96%D0%BD%D1%96%D1%8F.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_13_%D0%94%D0%BE%D0%B2%D0%B3%D0%B0_%D0%BB%D1%96%D0%BD%D1%96%D1%8F.ipynb) | [🎬](https://vim4all.github.io/video/basics/13/) |
| **14** | [Радіотехнічні сигнали](Тема_14_Радіотехнічні_сигнали.ipynb) | класифікація сигналів, норма, скалярний добуток, ортогональні базиси | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_14_%D0%A0%D0%B0%D0%B4%D1%96%D0%BE%D1%82%D0%B5%D1%85%D0%BD%D1%96%D1%87%D0%BD%D1%96_%D1%81%D0%B8%D0%B3%D0%BD%D0%B0%D0%BB%D0%B8.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_14_%D0%A0%D0%B0%D0%B4%D1%96%D0%BE%D1%82%D0%B5%D1%85%D0%BD%D1%96%D1%87%D0%BD%D1%96_%D1%81%D0%B8%D0%B3%D0%BD%D0%B0%D0%BB%D0%B8.ipynb) | [🎬](https://vim4all.github.io/video/basics/14/) |
| **15** | [Ряди та перетворення Фур'є](Тема_15_Ряди_та_перетворення_Фурє.ipynb) | тригонометрична й комплексна форми, спектр послідовності імпульсів, перетворення Фур'є, ДПФ | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_15_%D0%A0%D1%8F%D0%B4%D0%B8_%D1%82%D0%B0_%D0%BF%D0%B5%D1%80%D0%B5%D1%82%D0%B2%D0%BE%D1%80%D0%B5%D0%BD%D0%BD%D1%8F_%D0%A4%D1%83%D1%80%D1%94.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_15_%D0%A0%D1%8F%D0%B4%D0%B8_%D1%82%D0%B0_%D0%BF%D0%B5%D1%80%D0%B5%D1%82%D0%B2%D0%BE%D1%80%D0%B5%D0%BD%D0%BD%D1%8F_%D0%A4%D1%83%D1%80%D1%94.ipynb) | [🎬](https://vim4all.github.io/video/basics/15/) |
| **16** | [Кореляційний аналіз і модуляція](Тема_16_Кореляційний_аналіз_та_модуляція.ipynb) | АКФ і ВКФ, АМ / БМ / ОМ, ФМ і ЧМ, теорема Котельникова | [▶️](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD?labpath=%D0%A2%D0%B5%D0%BC%D0%B0_16_%D0%9A%D0%BE%D1%80%D0%B5%D0%BB%D1%8F%D1%86%D1%96%D0%B9%D0%BD%D0%B8%D0%B9_%D0%B0%D0%BD%D0%B0%D0%BB%D1%96%D0%B7_%D1%82%D0%B0_%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8F%D1%86%D1%96%D1%8F.ipynb) | [▶️](https://colab.research.google.com/github/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/blob/main/%D0%A2%D0%B5%D0%BC%D0%B0_16_%D0%9A%D0%BE%D1%80%D0%B5%D0%BB%D1%8F%D1%86%D1%96%D0%B9%D0%BD%D0%B8%D0%B9_%D0%B0%D0%BD%D0%B0%D0%BB%D1%96%D0%B7_%D1%82%D0%B0_%D0%BC%D0%BE%D0%B4%D1%83%D0%BB%D1%8F%D1%86%D1%96%D1%8F.ipynb) | [🎬](https://vim4all.github.io/video/basics/16/) |

## 🧭 Як читати конспект

Код демонстрацій **згорнуто**, щоб не відволікати від матеріалу; розгорнути його можна натиснувши «⋯» ліворуч від комірки. Для роботи повзунків виконайте всі комірки: *Run → Run All Cells*.

| Позначка | Значення | | Позначка | Значення |
|:---:|---|---|:---:|---|
| 🎯 | Мета вивчення розділу | | ✅ | Питання для самоперевірки |
| 📖 | Основні поняття | | 📝 | Задачі для самостійного розв'язання |
| 🔬 | Інтерактивне моделювання | | ⚠️ | Типова помилка |
| ⚡ | Практичне застосування | | 💡 | Цікаво знати |
| 📌 | Підсумок розділу | | 📚 | Рекомендована література |

## 🚀 Запуск

**Онлайн:** натисніть [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian/HEAD) — середовище з усіма бібліотеками та ngspice збереться автоматично (перший запуск триває кілька хвилин).

**Google Colab:** натисніть ▶️ у колонці Colab. Перша комірка зошита сама встановить ngspice, PySpice і schemdraw (близько хвилини); потрібен обліковий запис Google.

**Локально** (Linux / WSL):

```bash
git clone https://github.com/vim4all/Lectures_Basics_of_radio_electronics_in_Ukrainian.git
cd Lectures_Basics_of_radio_electronics_in_Ukrainian
sudo apt install ngspice libngspice0-dev   # симулятор для PySpice
pip install -r requirements.txt jupyterlab
jupyter lab
```

<details>
<summary><b>🛠️ Для викладача: перевірка конспектів і PDF</b></summary>

Перед публікацією всі зошити перевіряються: посилання змісту й навігації між темами мають вести на існуючі якорі та файли, а всі комірки — виконуватися без помилок. Те саме автоматично виконується в GitHub Actions після кожного push.

```bash
python tools/check_notebooks.py            # посилання + виконання всіх комірок
python tools/check_notebooks.py --no-exec  # лише посилання (швидко)
python tools/check_notebooks.py --inplace  # також зберегти результати виконання в зошитах
```

PDF-версії для релізу генеруються з уже виконаних зошитів (повторне виконання не потрібне); потрібні `xelatex` і `pandoc`:

```bash
sudo apt install texlive-xetex texlive-latex-extra texlive-fonts-recommended texlive-plain-generic texlive-lang-cyrillic pandoc fonts-dejavu
pip install nbconvert pypdf
python tools/regenerate_pdfs.py            # усі PDF -> pdf/
python tools/regenerate_pdfs.py Тема_04    # лише вибрані
```

Щоб опублікувати новий реліз, достатньо створити тег версії — GitHub Actions збере всі PDF і прикріпить їх до релізу:

```bash
git tag v1.0.0 && git push origin v1.0.0
```

Структура репозиторію:

```
Тема_NN_*.ipynb            теми 1–16
requirements.txt, apt.txt  залежності Python і системні пакети (також для Binder)
tools/check_notebooks.py   перевірка посилань і виконання зошитів
tools/regenerate_pdfs.py   експорт зошитів у PDF
.github/workflows/         перевірка зошитів і збирання PDF для релізу в GitHub Actions
```

</details>

## 🎓 Інші курси

- [Схемотехніка радіотехнічних пристроїв](https://github.com/vim4all/Lectures_Schematics_of_radio_technical-devices_in_Ukrainian)
- [Електронні прилади та мікроелектроніка](https://github.com/vim4all/Lectures_Electronic_devices)
- [MicroPython на ESP32](https://github.com/vim4all/Lectures_MicroPython_for_ESP32)
- [Використання онлайн-інструментів на базі Python](https://github.com/vim4all/Jupyter_workshop): воркшоп з інструментів, на яких побудовано конспекти

## 📝 Як цитувати

Курс заархівовано в [Zenodo](https://doi.org/10.5281/zenodo.25606391) з DOI, тож на нього можна посилатися в статтях, методичних матеріалах і робочих програмах. DOI 10.5281/zenodo.25606391 завжди веде на найновішу версію.

> Пахалюк Б. П. Основи радіоелектроніки : інтерактивний конспект лекцій. Чернігів : НУ «Чернігівська політехніка», 2026. Zenodo. DOI: [10.5281/zenodo.25606391](https://doi.org/10.5281/zenodo.25606391)

**In English:**

> Pakhaliuk, B. (2026). *Основи радіоелектроніки / Basics of Radio Electronics: interactive Jupyter lecture notes (in Ukrainian)*. Zenodo. [https://doi.org/10.5281/zenodo.25606391](https://doi.org/10.5281/zenodo.25606391)

<details>
<summary>BibTeX</summary>

```bibtex
@misc{pakhaliuk2026basics,
  author    = {Pakhaliuk, Bohdan},
  title     = {Основи радіоелектроніки / Basics of Radio Electronics: interactive Jupyter lecture notes (in Ukrainian)},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25606391},
  url       = {https://doi.org/10.5281/zenodo.25606391}
}
```

</details>

Те саме посилання GitHub показує в меню **Cite this repository** праворуч (файл [`CITATION.cff`](CITATION.cff)).

## 📄 Ліцензія

Матеріали поширюються за ліцензією [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): їх можна вільно використовувати, змінювати й поширювати з посиланням на автора.

---

<div align="center">

*Конспект підготовлено: [Пахалюк Богдан Петрович](https://vim4all.github.io), НУ «Чернігівська політехніка»*

</div>
