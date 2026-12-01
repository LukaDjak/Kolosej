# Mjerenja

Protokol: MDD Prilog A. Build (ne Editor), 1920×1080, cijeli ekran, VSync isključen, ostale aplikacije zatvorene.
Svako mjerenje **tri puta, uzima se medijan**. Svaki unos nosi hash commita, uvjete, brojke prije i poslije, snimku Profilera i jednu rečenicu zaključka.

## Postupak (isti svaki put, inače mjerenja nisu usporediva)

1. Zatvori Unity Editor i sve ostale aplikacije, uključujući overlaye (Discord, GeForce Experience, Game Bar).
2. Windows plan napajanja na „Najbolje performanse"; monitor na 1920×1080.
3. Build: File → Build Profiles → Windows. **Development Build isključen** za vremena frameova (Prilog A traži obični build). Zaseban Development Build radi se samo za Profiler.
4. Build u **prazan** folder izvan repozitorija, npr. `..\Build\baseline\`.
5. Svaki argument pokreni **tri puta**, iz PowerShella u tom folderu:

```powershell
1..3 | ForEach-Object { Start-Process -FilePath .\ProjektniZadatakKolosej.exe -ArgumentList '-benchmark','-screen-fullscreen','1','-screen-width','1920','-screen-height','1080' -Wait; Copy-Item "$env:USERPROFILE\AppData\LocalLow\DefaultCompany\ProjektniZadatakKolosej\Player.log" ".\Player_benchmark_$_.log" }
```

6. Igra se sama zatvori na kraju scenarija (`-benchmark` ≈ 63 s, `-benchmark-runde` ≈ 5 min).
   **`Player.log` se prepisuje pri svakom pokretanju**, zato ga petlja kopira nakon svakog prolaza.
7. Sažetak pročitaj iz redova s oznakom `[Benchmark]`, a sirove podatke iz CSV-a.

Izlaz: `benchmark_frames_*.csv` / `benchmark_rounds_*.csv` i `Player.log` u
`%USERPROFILE%\AppData\LocalLow\DefaultCompany\ProjektniZadatakKolosej\`.

---

---

## M0 — baseline, vremena frameova

Commit: `5205b664234ec9b72d8b6764ccb13c44293d41f0` (tag `baseline`)
Uvjeti: Laptop — i7-13620H, RTX 4060 Laptop (8 GB), 16 GB RAM, Windows 11 Pro; 1920×1080 cijeli ekran, non-development build, VSync isključen
Datum: 1. 12. 2026.

| Vrijednost | Mjerenje 1 | Mjerenje 2 | Mjerenje 3 | Medijan |
|---|---|---|---|---|
| medijan (ms) | 5,68 | 5,68 | 5,85 | **5,68** |
| p95 (ms) | 7,42 | 7,39 | 7,50 | **7,42** |
| p99 (ms) | 8,15 | 8,05 | 8,48 | **8,15** |
| max (ms) | 16,94 | 14,41 | 15,74 | **15,74** |
| prosjek FPS | 173,79 | 174,30 | 169,40 | **173,79** |
| broj frameova u 60 s | 10 428 | 10 458 | 10 164 | **10 428** |

CSV: `Mjerenja/Run 1..3/benchmark_frames_*.csv`
Zaključak: scenarij finala drži ~176 FPS uz razliku medijana i p99 manju od 3 ms, pa na ovoj konfiguraciji nema izraženih zastoja; Prilog B nema upisane pragove, pa R2.4 zasad nema ciljnu vrijednost.

---

## M0 — baseline, deset rundi

Commit: `5205b664234ec9b72d8b6764ccb13c44293d41f0` (tag `baseline`)
Uvjeti: isti kao gore
Datum: 1. 12. 2026.

| Vrijednost | Mjerenje 4 | Mjerenje 5 | Mjerenje 6 | Medijan |
|---|---|---|---|---|
| managed memorija, meni (MB) | 2,23 | 2,23 | 2,23 | **2,23** |
| managed memorija, runda 1 (MB) | 3,17 | 3,16 | 3,16 | **3,16** |
| managed memorija, runda 10 (MB) | 6,50 | 6,52 | 6,59 | **6,52** |
| rast 1 → 10 (MB) | 3,33 | 3,36 | 3,43 | **3,36** |
| živi objekti, runda 1 | 4476 | 4480 | 4476 | **4476** |
| živi objekti, runda 10 | 4480 | 4480 | 4480 | **4480** |
| rast živih objekata 1 → 10 | 4 | 0 | 4 | **4** |
| najdulji frame prijelaza (ms) | 345,99 | 341,16 | 336,63 | **341,16** |
| najdulji prijelaz u arenu nakon runde 1 (ms) | 148,16 | 166,42 | 164,75 | **164,75** |
| najdulji prijelaz u meni (ms) | 14,62 | 16,51 | 18,04 | **16,51** |

CSV: `Mjerenja/Run 4..6/benchmark_rounds_*.csv`
Zaključak: broj živih objekata kroz deset rundi praktički se ne mijenja (+4), ali managed memorija raste ravnomjerno ~0,37 MB po rundi i nijednom se ne vrati natrag, što je curenje, a ne fragmentacija — poklapa se s neodjavljenom pretplatom `enemy.Died` (ISP-2) i statičkim `GameEvents`.

---

## Predložak za usko grlo (R1.11)

## <naziv mjerenja>

Commit prije / poslije: <hash> / <hash>
Uvjeti: <računalo, rezolucija, build>
Promijenjeno je **samo** ovo: <jedna izmjena>

| Vrijednost | Prije | Poslije |
|---|---|---|
| medijan (ms) | | |
| p95 (ms) | | |
| GC Alloc po frameu | | |

Snimka Profilera: <putanja>
Zaključak: <jedna rečenica>
