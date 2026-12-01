# Mini TDD — Kolosej

*Autor: Luka Djak*

*Verzija: 0.4*

*Baseline: `5205b66`*

*Unity: 6000.3.24f1*

*Dodatna dokumentacija: `BASELINE.md` (popis problema) i `MJERENJA.md` (brojke)*

## Problem

Prototip se da odigrati, ali **podaci su u kodu, prikaz upravlja stanjem, a pretplate nadžive objekte**. Puni popis je u `BASELINE.md`; ovdje je ono što određuje plan. Moguće je da postoji još problema koji nisu još otkriveni.

**Sadržaj je u kodu.** `UpgradeDatabase` gradi nadogradnje `switch`-em, a `WaveDirector` drži valove kao polja — nova nadogradnja ili val traže izmjenu koda (**R1.5**, **R1.6**, boduju se uživo).

**Invarijanta statova ne vrijedi.** `PlayerStats` ne čita nadogradnje za `MaxHealth`, `ArrowCapacity` ni štetu, a `MoveSpeed` je hardkodirana; četiri nadogradnje nemaju nikakav učinak (**R1.9**). `PlayerVitals` i `UpgradeSet` ispravni su i ostaju.

**Runda puca i curi.** `WaveDirector:86` indeksira `openGates` rasponom iz `gates`; `EnemyFactory:51` pretplaćuje `Died` bez odjave, pa val završi prerano; `GameEvents` se u buildu ne čisti, a `HudPresenter` odjavljuje krivi handler — otuda i rast managed memorije iz mjerenja (**R1.4**, R2.6).

**Prikaz upravlja stanjem.** `HudPresenter` odbrojava i zove `Flow.StartWave()`, uz četiri stringa po frameu (R1.8, R1.11). Nedostaju pauza (R1.4), stanja neprijatelja (R1.2), pad oduševljenja (R1.7) i zvuk (R1.13). Također, HUD se osvježava svaki frame.

## Ciljna struktura

```
Podaci (ScriptableObject) ──> Domena (čisti C#) ──> Sustavi (MonoBehaviour)
                                    ^                        │
                                    └──────── čita ───── Prikaz (View)
```

- **Podaci** — `UpgradePool`, `WaveSet`, `ThrowTable`, `CrowdConfig`, `PlayerConfig`, definicije oružja i neprijatelja: samo za čitanje, mijenjaju se u Inspectoru.
- **Domena** — `RunState`, `UpgradeSet`, `PlayerStats`, `PlayerVitals`, `WeaponLoadout`, `CrowdMeter`, `WaveRunner`: bez `UnityEngine` ovisnosti, pa su testabilni u EditModeu (R2.11).
- **Sustavi** — `GameFlow`, `WaveDirector`, `CrowdDirector`, `CrowdThrower`, `EnemyFactory`, `PrefabPool`, `AudioDirector`: drže scenu i vrijeme i jedini mijenjaju stanje.
- **Prikaz** — `HudPresenter`, `UpgradePanelPresenter`, `CrowdView`, `PauseView`, `ResultView`: samo se pretplaćuje i crta.

Pravilo za R1.8: prikaz zove sustav samo kao posljedicu izričite radnje igrača — nikad tajmer ni izračun. Odbrojavanje seli u `GameFlow`.

## Obrasci

| Obrazac | Gdje | Zašto |
|---|---|---|
| **ScriptableObject kao podaci** | `UpgradePool`, `WaveSet` | jedini način da nadogradnja i val nastanu bez koda (R1.5, R1.6) |
| **Observer** | `RunState`, `PlayerVitals`, `CrowdMeter` → prikaz | miče polling iz `Update()`, drži ovisnost jednosmjernom (R1.8, R1.11) |
| **StateMachine** | `Enemy` | zastavice → stanja s vlastitim telegrafom; Strijelac (R2.1) nasljeđuje isti stroj |
| **Strategy** | ponašanja oružja i predmeta | novo oružje nastaje kao asset, bez `switch`-a (R2.9) |
| **Object Pooling** | `PrefabPool` + projektili | rast živih objekata mjeri `-benchmark-runde` (R2.6) |

## Plan refaktoriranja

Svaki korak ostavlja igru u radnom stanju te završava commitom.
| # | Korak | Kriterij |
|---|---|---|
| 1 | Stabilizacija: `openGates`, odjava `Died`, kopija liste, odjava u HUD-u | R1.4 |
| 2 | `PlayerStats` računa sve statove iz `UpgradeSet` | R1.9 |
| 3 | Nadogradnje i valovi kao asseti; Nove nadogradnje i valovi bez promjene koda | R1.5, R1.6 |
| 4 | `GameEvents` kao instanca, `ArenaContext.Instance` se miče | R1.4, R2.6 |
| 5 | Odbrojavanje u `GameFlow`; pauza, ekran rezultata, Ponovo | R1.8, R1.1, R1.3 |
| 6 | `Enemy` kao `state machine` s vidljivim telegrafom | R1.2 |
| 7 | `CrowdMeter` + `ThrowTable`; marker se ispravno iscratava na zaslonu | R1.7 |
| 8 | `AudioDirector` (pet događaja + hit stop), spremanje rekorda | R1.13, R2.8 |
| 9 | Profiler: mjerenje → uklanjanje uskog grla → ponovno mjerenje | R1.11 |

Korak 1 je uvjet da pet rundi prođe bez iznimke, koraci 2–3 su podloga za obranu R1.5 i R1.6, a korak 9 traži stabilnu igru da bi mjerenje bilo usporedivo.

## R1.5 i R1.6 — bez koda

**Nova nadogradnja.** `UpgradePool` je asset s listom `UpgradeDefinition` asseta. Na obrani: *Create → Kolosej → Nadogradnja*, upis naziva, opisa, ikone i jednog `StatModifier` ili `BehaviourModifier`, pa povlačenje u listu. Ponuda se gradi isključivo iz nje. Preduvjet je da svaki `StatType` ima izvedbu u `PlayerStats` — zato je korak 2 prije koraka 3.

**Novi val.** `WaveSet` je asset s listom `WaveDefinition` asseta; svaki drži tipove i broj neprijatelja, dopuštena vrata, razmak ulaska i najveći broj istovremeno živih. Na obrani se mijenja polje u Inspectoru ili se doda novi `WaveDefinition`.

## Mjerenje

Prilog A: build, 1920×1080, VSync isključen, tri ponavljanja, medijan; svaki unos u `MJERENJA.md` s hashem commita, uvjetima, snimkom Profilera i rečenicom zaključka.

- **vremena frameova** — baseline ✔, pa nakon koraka 9 — `-benchmark`, obični build
- **managed memorija i živi objekti** kroz 10 rundi — baseline ✔, pa nakon koraka 4 — `-benchmark-runde`
- **alokacije, draw callovi, SetPass** — prije i poslije koraka 5 i 9 — Profiler, Development Build

**Baseline (Laptop):** medijan 5,68 ms · p95 7,42 ms · p99 8,15 ms · 173,79 FPS; kroz deset rundi managed memorija naraste 3,36 MB uz +4 živa objekta, najdulji prijelaz 341 ms.

**Usko grlo za R1.11: `CrowdView.Update()`.** Komentar iznad klase tvrdi GPU instancing, a kod po gledatelju *i po podmeshu* radi `new MaterialPropertyBlock()` i `Graphics.DrawMesh` — uz 442 sjedala to je alokacija po frameu i draw call po gledatelju. Popravak je `Graphics.DrawMeshInstanced` s jednim property blockom po kombinaciji (varijanta, poza). Frame nije zasićen, pa dobitak neće biti u FPS-u nego u alokacijama i draw callovima; mjerim ih na istom commitu osim te promjene. Prije toga mora otići `Random.InitState(...)` iz `CrowdThrower`, inače seed nije ponovljiv.

## Rizici i plan B

| Rizik | Plan B |
|---|---|
| Kartica parametara još nije stigla | zamjena vrijednosti je izmjena asseta, ne koda |
| Repozitorij ne stane u besplatnu LFS kvotu | radim lokalno; klon za R1.12 provjeravam iz bare repozitorija |
| Unity 6000.3.25f1 umjesto 24f1 | tag `baseline` čuva stanje; nadogradnja je zaseban commit |

**Odstupanja tijekom rada** upisujem ovdje: datum, odstupanje, razlog i kriterij kojeg dira.
