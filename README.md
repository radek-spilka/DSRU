<div align="center">

<img src="game_logo.png" alt="DSRU – Deep Space Repair Unit" width="420">

**Textová roguelike hra v konzoli – opravářský dron na rozpadající se vesmírné stanici**

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)
[![Windows](https://img.shields.io/badge/platforma-Windows-0078D6)](#-sestavení-a-spuštění)

</div>

Tento projekt vznikl v rámci předmětu ZOO (Základy Objektového Návrhu) a jeho hlavním cílem bylo vytvořit propracovanou hru s důrazem na čistý kód, objektově orientovaný návrh a využití návrhových vzorů.

## 👥 Autoři
[@radek-spilka](https://github.com/radek-spilka) <br>
[@martin-gabriel](https://github.com/IamNitramis)

## 📖 Prolog
```text
INITIATING BOOT...
UNIT: DSRU-73
SCHEMATICS: CORRUPTED
DIRECTIVE: OVERRIDE MAIN CONTROL

You awaken in a flickering Airlock, a fragile maintenance
drone (D) trapped aboard a colossal, deteriorating space
station. With all internal schematics corrupted, the modular
sectors ahead form a blind, shifting labyrinth of sealed
hatches (H), lethal radiation leaks, and rogue security bots
programmed to dismantle trespassers.
The emergency lighting flickers. Something moves in the
darkness beyond the airlock seal.

AWAITING YOUR COMMAND...
```

## 🎮 O hře
Ve hře se ujímáte ovládání opravářského drona na palubě obří a postupně se rozpadající vesmírné stanice. Vnitřní schéma této modulární stanice bylo ztraceno, takže vás čeká pečlivý průzkum neznámého prostředí.

Váš cíl? Dostat se do zablokované části lodi, kde se nachází hlavní řídící centrum. Zde musíte na hlavním počítači spustit návratový program, který celou loď odnaviguje bezpečně domů. Cestou však budete muset opravit všechny kritické systémy (označené **!**) a vyhýbat se nebezpečím.

## ⚙️ Herní mechaniky
*   **Procedurální generování modulů:** Hra začíná v počáteční lokaci „Airlock“. Jakmile se vydáte do neprozkoumaného směru, náhodně se vygeneruje nový modul (celá stanice je v gridu 50×50, každý modul má vždy 7×7 znaků).
*   **Logická návaznost:** Nové moduly se generují tak, aby jejich přechodové komory (hatche) správně navazovaly na stávající chodby. Některé hatche jsou zamčené – odemknete je dekódovacím čipem.
*   **Inventář:** Během průzkumu sbíráte součástky (oprava poruch), baterie (doplnění energie) a dekódovací čipy (odemčení hatchů).
*   **Hrozby:** Úniky radiace postupně vysávají energii drona. Bezpečnostní boti vás zastaví – střet vyřešíte buď za cenu energie, nebo v hacking mini-hře.
*   **Ukládání a achievementy:** Rozehranou hru lze uložit a později načíst, za splněné výzvy získáte achievementy.

## 🕹️ Ovládání
| Klávesa | Akce |
|---|---|
| `W` `A` `S` `D` / šipky | pohyb drona |
| `E` / `Enter` / `Mezerník` | interakce (oprava, odemčení hatche, sebrání předmětu) |
| `1` `2` `3` | použití předmětu z inventáře |
| `Esc` | pauza a menu (uložit / načíst hru) |

## 🖥️ Ukázka ze hry
Hra využívá barevnou ASCII grafiku. Na obrazovce vidíte objevenou část stanice, každý modul má 7×7 znaků a moduly na sebe navazují přes hatche. Nahoře je počet zbývajících poruch a energie drona, dole inventář.

<p align="center">
  <img src="screenshots/hra.png" alt="Ukázka hry DSRU – objevené moduly stanice, radiace, předměty a dron" width="800">
</p>

## 🗺️ Legenda
| Symbol | Význam |
|---|---|
| `D` (fialové) | dron – to jste vy |
| `H` | hatch do ještě neprozkoumaného modulu |
| `L` (červené) | zamčený hatch, odemkne ho dekódovací čip |
| `?` (žluté) | finální modul s hlavním počítačem |
| `!` (červené) | porucha, kterou je potřeba opravit součástkou |
| `R` a `~` | modul zamořený radiací |
| `E` (červené) | nepřátelský bezpečnostní bot |
| `B` / `C` / `D` (zelené) | předměty: baterie / součástka / dekódovací čip |
| `#` a <code>&#124;</code> | vnější a vnitřní stěny modulů |

## 🧩 Návrhové vzory
| Vzor | Kde ve hře | Třídy |
|---|---|---|
| **State** | obrazovky hry, každá se sama vykresluje a zpracovává vstup | `IGameState` → `MainMenuState`, `ProlougeState`, `PlayingState`, `HackingGameState`, `VictoryState`, `GameOverState`, `CreditsState`, `AchievementsState` |
| **Command** | položky menu | `ICommand` → `NewGameCommand`, `ResumeGameCommand`, `SaveGameCommand`, `LoadGameCommand`, `AchievementsCommand`, `CreditsCommand`, `MainMenuCommand`, `ExitGameCommand` |
| **Factory** | náhodné generování obsahu stanice | `ModuleFactory`, `ItemFactory`, `HazardFactory` |
| **Singleton** | sdílené služby | `Input`, `Colors`, `Achievements` |

## 🏆 Achievementy
| Achievement | Popis ve hře |
|---|---|
| Mechanic in blood | Repair your first malfunction. |
| My first AAA | Heal yourself using battery. |
| Math finally paid off | Defeat an enemy in the hacking minigame. |
| Toxic – Britney Spears | Listen you're not gonna become hulk. |
| Death by WHAT? | I mean, basic math right. |
| Stuck forever | Well, where to go now? |
| Hoarder | I am really full. |
| Survivor of the finest | Successfully escape the space station. |
| Pacifist? Really?... | Beat the game without killing a single enemy. |
| The True ending | Get ALL other achievements without using cheats! |

## 🔧 Sestavení a spuštění
Hra běží v konzoli **pouze na Windows** (používá `conio.h`).

**CLion:** otevřete složku `Game` jako projekt a spusťte konfiguraci `Projekt-zoo`.

**Příkazová řádka** (CMake 3.20+ a kompilátor s C++17, např. MinGW):
```bash
cd Game
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
build\Projekt-zoo.exe
```
Program je linkovaný staticky, takže výsledný `.exe` jde spustit i na počítači bez nainstalovaného kompilátoru.
