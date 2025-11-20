# Wymagania funkcjonalne

1. **Zarządzanie treścią**
- Tworzenie, edycja i usuwanie treści (strony, artykuły, wpisy).
- Wizualny edytor (WYSIWYG) do budowania stron z komponentów.
- Zarządzanie mediami: przesyłanie, organizowanie i osadzanie obrazów, filmów i plików.
- Kategorie i tagi do organizacji i wyszukiwania treści.
- Wersjonowanie i przywracanie poprzednich wersji.
- Publikacja treści dla użytkowników zewnętrznych.

2. **Administracja**
- System ról (administrator, redaktor, autor) z przypisanymi uprawnieniami.
- Tworzenie, edycja i usuwanie kont użytkowników.

3. **Prezentacja**
- Dostępne motywy i możliwość ich zmiany.

# Wymagania niefunkcjonalne

1. **Wydajność**
- Strona publiczna ładuje się w ≤ 1 s dla typowej zawartości.
- Operacje w panelu administracyjnym wykonują się w ≤ 1,5 s.

2. **Bezpieczeństwo**
- HTTPS w środowisku produkcyjnym.
- Hasła użytkowników hashowane (np. bcrypt/Argon2).
- Zapytania do bazy danych przez prepared statements.
- Podstawowe zabezpieczenia przed XSS (escapowanie).

3. **Logowanie i obsługa błędów**
- Logi żądań i błędów zapisywane do pliku, przegląd dostępny z panelu.
- Brak danych wrażliwych w logach (hasła, tokeny, dane osobowe).

4. **Wdrożenie**
- Uruchomienie przez Docker Compose.
- Konfiguracja przez plik `.env`.