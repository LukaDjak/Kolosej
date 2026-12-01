# Baseline — Kolosej

## Projekt

| | |
|---|---|
| Unity verzija | 6000.3.24f1 |
| Commit / tag | `baseline` (`5205b664234ec9b72d8b6764ccb13c44293d41f0`) |

**Referentna računala**

- Intel Core i7-13620H, NVIDIA GeForce RTX 4060 Laptop GPU (8 GB), 16 GB RAM, Windows 11 Pro — *u mjerenjima: Laptop*
- AMD Ryzen 7 9850X3D, AMD Radeon RX 9070 XT (16 GB), 32 GB RAM, Windows 11 Pro — *u mjerenjima: Računalo*

### Kako se pokreće

- Otvori projekt u Unityju, scena `MainMenu` je prva u Build Profiles.
- Build: File → Build Profiles → Windows → Build.
- Benchmark (iz foldera builda, PowerShell):

```powershell
.\ProjektniZadatakKolosej.exe -benchmark -screen-fullscreen 1 -screen-width 1920 -screen-height 1080
.\ProjektniZadatakKolosej.exe -benchmark-runde -screen-fullscreen 1 -screen-width 1920 -screen-height 1080
```

Rezultati: `%USERPROFILE%\AppData\LocalLow\DefaultCompany\ProjektniZadatakKolosej\`

---

## Struktura

### Scene

**MainMenu**

Glavni objekti:

- `MainCamera`
- `EventSystem`
- `MenuCanvas` (`MainMenuController`, `BenchmarkMenuAdapter`)
  - `Main` → gumbi Nova igra, Postavke, Izlaz
  - `SettingsPanel` (`SettingsPanel`)
- `UI_LoadingScreen` (`LoadingScreen`), prefab

Uloga: glavni izbornik, postavke (glasnoća), prikaz najboljeg rezultata, prijelaz u arenu.

**Arena**

Glavni objekti:

- `Game` (prazan GameObject)
  - `Systems` (`ArenaContext`, `GameFlow`, `TimeController`, `WaveDirector`, `EnemyFactory`, `EnemyRegistry`, `ProjectileSystem`, `CrowdDirector`, `CrowdThrower`, `UpgradeController`, `PlayerInputReader`, `BenchmarkArenaAdapter`, `ProvjeraMode`)
  - `Pool` (`PrefabPool`)
- `Publika` (`CrowdView`, 442 postavljena sjedala)
- `Gladiator`, prefab
- `HUDCanvas` (`HudPresenter`, `UpgradePanelPresenter`)
  - `UpgradePanel` (`Cart_1`–`Cart_3`)
- `MainCamera`
- `EventSystem`
- `Arena`
  - `Pod`
  - `Zid`
  - `Gates` → 4 × `ArenaGate` (NE, SE, SW, NW)
- `GlobalVolume`
- `UI_LoadingScreen`, prefab
- ~1350 instanci Synty prefaba za okolinu

Uloga: igra, valovi, borba, publika, HUD, nadogradnje.

**SampleScene**

- `MainCamera`, `DirectionalLight` (scena iz template-a projekta)
- Uloga: ne koristi se, a na baseline commitu je u Build Profiles.

### Skripte po sustavima

Folder: `Assets/_Kolosej/Scripts` · Assembly Definition: `Kolosej.asmdef` · Namespace: `Kolosej`

| Sustav | Folder | Skripte |
|---|---|---|
| Borba | `Combat/` | `DamageInfo` (+ `IDamageable`), `Projectile`, `ProjectileSystem`, `WeaponLoadout` |
| Jezgra | `Core/` | `ArenaContext`, `CommandLine`, `Format`, `GameEvents`, `GameFlow`, `Layers`, `Lazy`, `PrefabPool`, `RunState`, `TimeController` |
| Publika | `Crowd/` | `CrowdDirector`, `CrowdThrower`, `CrowdView`, `DropMarker`, `GroundPickup`, `PickupEffects`, `ThrownItem` |
| Podaci (SO) | `Data/` (kod), `Assets/_Kolosej/Data` (assetei) | `CrowdConfig`, `CrowdViewProfile`, `EnemyDefinition`, `GameEnums`, `PickupDefinition`, `PlayerConfig`, `ProvjeraConfig`, `ThrowableDefinition`, `UpgradeDefinition`, `WeaponDefinition` |
| Alati | `DevTools/` | `BenchmarkArenaAdapter`, `BenchmarkMenuAdapter`, `ProvjeraMode` |
| Protivnici | `Enemies/` | `Enemy`, `EnemyFactory`, `EnemyRegistry` |
| Kamera | `Feedback/` | `CameraRig` |
| Igrač | `Player/` | `Gladiator`, `GladiatorAnimation`, `GladiatorAutoPilot`, `GladiatorCombat`, `GladiatorMotor`, `PlayerCommands`, `PlayerInputReader`, `PlayerStats`, `PlayerVitals` |
| Korisničko sučelje | `UI/` | `ButtonFeedback`, `GameSettings`, `HudPresenter`, `LoadingScreen`, `MainMenuController`, `SceneNames`, `SettingsPanel`, `UpgradePanelPresenter` |
| Nadogradnje | `Upgrades/` | `UpgradeController`, `UpgradeDatabase`, `UpgradeSet` |
| Valovi | `Waves/` | `ArenaGate`, `WaveDirector` |

### Tok podataka

```
PlayerInputReader ──> Gladiator ──> GladiatorCombat ──> Enemy.ApplyDamage
                                                          │
                                            GameEvents (statički hub)
                                                          │
                          ┌───────────────┬───────────────┴───────────────┐
                    WaveDirector     CrowdDirector                   HudPresenter
                          │                │                              │
                     GameFlow <────────────┘                   StartWave()  ← UI gura stanje
```

Problem je što HUD odbrojava i pokreće val, pa prikaz upravlja stanjem.

---

## Prvo mjerenje

**Uvjeti:** non-development build, 1920×1080, cijeli ekran, VSync isključen, ostale aplikacije zatvorene, bez korištenja računala tijekom mjerenja. Svako mjerenje ponovljeno je 3 puta i uzet je medijan.

**Računalo:** Laptop (i7-13620H, RTX 4060 Laptop, 16 GB RAM).
Mjerenja na konfiguraciji *Računalo* još nisu napravljena.

### `-benchmark`

Sirovi podaci: `Mjerenja/Run 1`, `Run 2`, `Run 3`.

| | Run 1 | Run 2 | Run 3 | **Medijan** |
|---|---|---|---|---|
| Medijan framea (ms) | 5,68 | 5,68 | 5,85 | **5,68** |
| p95 (ms) | 7,42 | 7,39 | 7,50 | **7,42** |
| p99 (ms) | 8,15 | 8,05 | 8,48 | **8,15** |
| Max (ms) | 16,94 | 14,41 | 15,74 | **15,74** |
| Prosjek FPS | 173,79 | 174,30 | 169,40 | **173,79** |
| Broj frameova u 60 s | 10 428 | 10 458 | 10 164 | **10 428** |

Najviše 30 neprijatelja i 1 projektil istovremeno. Strijelac ne postoji, pa se umjesto njega stvara Mačevalac.

**Zaključak.** Scenarij finala na ovoj konfiguraciji drži ~176 FPS i razlika medijana i p99 je manja od 3 ms, dakle nema izraženih zastoja. Prilog B nema upisane pragove, pa R2.4 zasad nema ciljnu vrijednost. To ne znači da nema uskog grla: `CrowdView.Update()` (PERF-1) troši 14–30 % jeftinog framea i jedini je pojedinačni trošak tog reda veličine.

### `-benchmark-runde`

Sirovi podaci: `Mjerenja/Run 4`, `Run 5`, `Run 6`.

| | Run 4 | Run 5 | Run 6 | **Medijan** |
|---|---|---|---|---|
| Managed memorija u meniju, runda 0 (MB) | 2,23 | 2,23 | 2,23 | **2,23** |
| Managed memorija nakon runde 1 (MB) | 3,17 | 3,16 | 3,16 | **3,16** |
| Managed memorija nakon runde 10 (MB) | 6,50 | 6,52 | 6,59 | **6,52** |
| Rast managed memorije, runde 1→10 (MB) | 3,33 | 3,36 | 3,43 | **3,36** |
| Živi objekti nakon runde 1 | 4476 | 4480 | 4476 | **4476** |
| Živi objekti nakon runde 10 | 4480 | 4480 | 4480 | **4480** |
| Rast živih objekata, runde 1→10 | 4 | 0 | 4 | **4** |
| Najdulji frame prijelaza (ms) | 345,99 | 341,16 | 336,63 | **341,16** |
| Najdulji prijelaz u arenu **nakon** runde 1 (ms) | 148,16 | 166,42 | 164,75 | **164,75** |
| Najdulji prijelaz u meni (ms) | 14,62 | 16,51 | 18,04 | **16,51** |

**Zaključak.** Broj živih objekata je kroz deset rundi praktički nepromijenjen (+4), dakle bazen objekata radi. Managed memorija, naprotiv, raste ravnomjerno ~0,37 MB po rundi i **nijednom se ne vrati natrag** — to nije fragmentacija nego curenje, i poklapa se s ISP-2 (pretplata `enemy.Died` koja se nikad ne odjavljuje) i sa statičkim `GameEvents` koji se u buildu ne čisti pri učitavanju scene.

Najdulji frame prijelaza (341 ms) uvijek je **prvi** ulazak u arenu; svi kasniji su oko 165 ms. Prvi ulazak dakle plaća jednokratnu cijenu (kompilacija shadera, `Prewarm` bazena), a ostali su stvarna cijena prijelaza. Za R2.7 mjerodavan je medijan 341 ms, ali popravak treba ciljati na ono što se ponavlja.

### Profiler (Development Build)

| Vrijednost | Baseline |
|---|---|
| GC Alloc po frameu | <!-- TODO --> |
| Draw callovi / SetPass | <!-- TODO --> |
| Memorija tekstura | <!-- TODO --> |
| Najveći pojedinačni uzorak | `CrowdView.Update()`, 14–30 % framea <!-- TODO: potvrditi brojku iz builda --> |

---

## Uočeni problemi

| # | Skupina | Gdje | Što je | Kako se vidi | Ugroženi kriterij |
|---|---|---|---|---|---|
| ARH-1 | Arhitektura | `Core/ArenaContext.cs:65` | `public static Instance` + reference na 13 sustava | čitanje koda :D | R1.8 |
| ARH-2 | Arhitektura | `Upgrades/UpgradeDatabase.cs` | nadogradnje se grade `switch`-em u runtimeu | nova nadogradnja traži izmjenu koda | R1.5 |
| ARH-3 | Arhitektura | `Waves/WaveDirector.cs:19–22, 32` | valovi su polja u kodu (`{8,12,16}`), `WaveCount => 3` | novi val traži izmjenu koda | R1.6 |
| ARH-4 | Arhitektura | `UI/HudPresenter.cs:116–126` | HUD odbrojava i zove `context.Flow.StartWave()` | val počne zato što HUD tako kaže | R1.8 |
| ISP-1 | Ispravnost | `Waves/WaveDirector.cs:86` | `openGates[Random.Range(0, gates.Count)]`; u trećem valu `openGates` ima jedan element manje od `gates` | `IndexOutOfRangeException` u valu 3 | R1.4 |
| ISP-2 | Ispravnost | `Enemies/EnemyFactory.cs:51` | `enemy.Died += (e, info) => …` pri svakom stvaranju, bez ijednog `-=`; instance dolaze iz bazena i ponovno se koriste | val završi prije nego što su svi neprijatelji ubijeni; managed memorija raste kroz runde (vidi mjerenje rundi) | R1.1, R1.4, R2.6 |
| ISP-3 | Ispravnost | `Core/TimeController.cs`, `Player/PlayerInputReader.cs:44`, `UI/HudPresenter.cs:37` | `SetPaused()` nitko ne zove, `PausePressed` nitko ne čita, `pauseButton` nema listener, panela pauze nema | igra se ne može pauzirati ni gumbom ni Esc-om | R1.1, R1.4, R1.10 |
| PERF-1 | Performanse | `Crowd/CrowdView.cs:137–144` | `new MaterialPropertyBlock()` i `Graphics.DrawMesh` po instanci, u `for` petlji unutar `Update()` | `CrowdView.Update` u Profileru uzima 14–30 % framea; GC Alloc svaki frame | R1.11, R2.4, R2.5 |
| PERF-2 | Performanse | `Combat/Projectile.cs:62` | `FindObjectsByType<Enemy>()` svaki frame, za svaki projektil | skok u Profileru pri rafalu | R1.11, R2.4 |
| PERF-3 | Performanse | `Enemies/EnemyFactory.cs:43` | `Debug.Log` pri svakom stvaranju neprijatelja | u finalu desetci logova; `Player.log` raste, string se gradi i u buildu | R1.11, R1.14 |
| CJ-1 | Cjevovod | `ProjectSettings/EditorBuildSettings.asset` | `SampleScene` je uključena u build profile | nepotreban sadržaj u buildu | R1.14, R2.5 |
| CJ-2 | Cjevovod | cijeli projekt | nijedan `AudioSource` ni `PlayOneShot` | igra nema nikakvog zvuka | R1.13 |

---
