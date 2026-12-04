# qa_python

Юнит-тесты для класса `BooksCollector` с использованием `pytest`.

## Список тестов

- `test_add_new_book_add_two_books` — добавление двух корректных книг.
- `test_add_new_book_invalid_length_not_added` — проверка, что книги с пустым названием или длиной больше 40 символов не добавляются.
- `test_add_new_book_duplicate_not_added_twice` — проверка, что дубликат не перезаписывает уже заданный жанр.
- `test_set_book_genre_valid_genre` — установка допустимого жанра для книги.
- `test_set_book_genre_unknown_genre_not_set` — проверка поведения при несуществующем жанре.
- `test_set_book_genre_missing_book_returns_none` — проверка поведения при попытке задать жанр несуществующей книге.
- `test_get_books_with_specific_genre_returns_matching_books` — получение списка книг по заданному жанру.
- `test_get_books_for_children_excludes_age_rating_and_empty_genre` — фильтрация книг для детей (исключение возрастного рейтинга и книг без жанра).
- `test_add_book_in_favorites_only_existing_and_unique` — добавление в избранное только существующих книг без дублей.
- `test_delete_book_from_favorites_removes_book` — удаление книги из избранного.
- `test_delete_book_not_in_favorites_does_nothing` — безопасный вызов удаления, если книги нет в избранном.