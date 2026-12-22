# Симуляції (Digital + Falstad CircuitJS)

| Файл | Призначення | Перевірка |
|---|---|---|
| `01_logic_and_tests.dig` | Комбінаційна логіка (XNOR, підрахунок збігів $M$, порівняння $G-C$) + автотест | `F8` → **`Test_Variant9_Formulas: passed`** |
| `02_kmap_xnor_compare.dig` | 4-входовий вузол для побудови карт Карно XNOR і порівняння | `F9` → `K-Map` |
| `03_kmap_control.dig` | 4-входовий вузол для карт Карно логіки керування (`GAME_OVER`, `STEP_CLK`, `LE`, `FAIL_CLK`) | `F9` → `K-Map` |
| `04_full_guess_code.dig` | Повна послідовнісна емуляція всієї гри (7-сегм, 5 спроб, блокування, показ коду) | `F8` → **`Test_Full_Game: passed`** |
| `rc_debounce_falstad.txt` | Аналогова модель RC-антибрязкоту (`10 кОм + 1 кОм + 10 мкФ + 74HC14`) | Falstad CircuitJS → `File → Import From Text` |
