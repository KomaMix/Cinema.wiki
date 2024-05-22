# Класс Film
```С#
public class Film
{
    [Key]
    public int Id { get; set; }
    public string? Name { get; set; }
    public string? Director { get; set; }
    public string? Description { get; set; }
    public string Url { get; set; } = string.Empty;
    public List<FilmRating> Ratings { get; set; } = new();
}
```

Класс Film представляет фильм и содержит его идентификатор, название, режиссера, описание, URL и список оценок. Он используется для управления данными о фильмах в приложении.
## Свойства
1. Id (int): Уникальный идентификатор фильма. Является первичным ключом.
2. Name (string?): Название фильма. Может быть пустым.
3. Director (string?): Имя режиссера. Может быть пустым.
4. Description (string?): Описание фильма. Может быть пустым.
5. Url (string): URL фильма. Инициализируется пустой строкой, чтобы гарантировать, что значение никогда не будет null.
6. Ratings (List<FilmRating>): Список оценок фильма. Инициализируется пустым списком, чтобы избежать проверок на null.

# Класс FilmRating
```c#
public class FilmRating
{
    public int Id { get; set; }
    public int FilmId { get; set; }
    public int Rating { get; set; }
    public Film? Film { get; set; }
}
```

Класс FilmRating представляет оценку фильма и содержит её идентификатор, идентификатор связанного фильма, значение оценки и объект фильма. Он используется для управления данными об оценках фильмов в приложении.
## Свойства
1. Id (int): Уникальный идентификатор оценки.
2. FilmId (int): Идентификатор фильма, которому принадлежит эта оценка.
3. Rating (int): Значение оценки фильма.
4. Film (Film?): Объект фильма, к которому относится эта оценка. Может быть пустым.