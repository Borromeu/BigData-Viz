# Verificare și Reproducere pe Windows x64 (Task V6 - Vlad)

- **Commit verificat**: `7247e49`
- **Sistem de operare**: Windows x64
- **Versiune Python**: 3.13.17 (în mediu `.venv`)
- **Motor SQL**: DuckDB 1.5.0
- **Lockfile utilizat**: `requirements-windows-x64-py313.lock`
- **Stare dependențe (`pip check`)**: `No broken requirements found.`

## 1. Suita de Teste pe Windows
- **Comandă rulată**: `python -m unittest discover -s tests -p "test_*.py" -v`
- **Rezultat**: `Ran 82 tests in 2.145s -> OK` (toate cele 82 de teste au trecut cu succes).

## 2. Calitatea Datelor și Reconcilierea Excluderilor
- **Comandă CLI**: `python -m src.data --dataset all --check`

| Dataset | Brute | Eligibile | Excluse | Defalcarea excluderilor |
| :--- | :--- | :--- | :--- | :--- |
| **jan** | 3.475.226 | 3.384.311 | 90.915 | 0 timestamp lipsă, 22 în afara perioadei, 0 distanță invalidă, 90.893 distanță nepozitivă |
| **q1** | 11.198.026 | 10.903.615 | 294.411 | 0 timestamp lipsă, 25 în afara perioadei, 0 distanță invalidă, 294.386 distanță nepozitivă |

*Reconciliere confirmată:* `3.475.226 = 3.384.311 + 90.915` (pentru `jan`) și `11.198.026 = 10.903.615 + 294.411` (pentru `q1`).

## 3. Comparația Benchmark cu `pilot_01`
- **ID Rulare locală Windows**: `pilot_win_01` (folosit local pentru verificare)
- **Comparație `method=exact`**: 29/29 potriviri exacte (0 diferențe) față de `pilot_01` pe cele 24 de ore și 5 intervale de distanță.
- **Comparație totală rânduri**: 87/87 potriviri exacte pe seturile de rezultate (exact + eșantioane 1% și 10% cu seed 42).

## 4. Rularea Demo și Vizualizările Offline
- **Notebook `notebooks/demo.ipynb`**: Setat pe `RUN_ID = "pilot_01"` pentru compatibilitate cu repozitoriul. Rulat prin `Restart Kernel → Run All`.
  - *Observație cunoscută pe `main`:* Celula `sample_build` afișează erorile în locul costurilor de construire (remediere separată).
- **Verificare Artefacte HTML Offline**:
  - `results/hours.html` -> Deschidere offline confirmată, selector 1%/10% funcțional.
  - `results/distance.html` -> Deschidere offline confirmată, selector 1%/10% funcțional.
  - `results/verificare_setup.html` -> Redare vizuală corectă.