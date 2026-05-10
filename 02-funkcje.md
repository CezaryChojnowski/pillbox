# 02 — Funkcje

> Ten dokument opisuje funkcje, które aplikacja realizuje. Każda funkcja jest sformułowana jako user story z kryteriami akceptacji w formacie Given/When/Then. Funkcje są pogrupowane w obszary tematyczne.

> **Konwencja identyfikatorów:** `F[obszar]-[numer]`, np. `FM-01` to pierwsza funkcja w obszarze „Medications".

---

## Obszar A: Plan pacjenta (Patient Plan)

### FP-01: Edycja nazwy pacjenta

**Jako** użytkownik
**Chcę** zmienić nazwę pacjenta widoczną w nagłówku planu
**Aby** odróżnić plany różnych osób (mama, ja, tata)

**Kryteria akceptacji:**
- **Given** plan z nazwą pacjenta „Pacjentka"
- **When** użytkownik klika w nazwę i wpisuje nowy tekst
- **Then** nazwa zmienia się natychmiast w nagłówku
- **And** zmiana zapisuje się automatycznie (auto-zapis)
