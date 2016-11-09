# Notatki z Workshop #1
> **Strona internetowa** (ang. web page) – dokument HTML udostępniony w Internecie przez serwer WWW. Po stronie hosta użytkownika, strona WWW jest otwierana i wyświetlana za pomocą przeglądarki internetowej. [...] Strony tworzy się np. za pomocą HTML5, CSS3 i JavaScript. ~[Wikipedia](https://pl.wikipedia.org/wiki/Strona_internetowa)

## HyperText Markup Language

Aby zrozumieć tworzenie stron internetowych musimy zacząć do języka HTML.
> HTML – hipertekstowy język znaczników, obecnie szeroko wykorzystywany do tworzenia stron internetowych. HTML pozwala opisać strukturę informacji zawartych wewnątrz strony internetowej, nadając znaczenie poszczególnym fragmentom tekstu – formując hiperłącza, akapity, nagłówki, listy – oraz osadza w tekście dokumentu obiekty plikowe np. multimedia bądź elementy baz danych np. interaktywne formularze danych. ~[Wikipedia](https://pl.wikipedia.org/wiki/HTML)

Struktura pliku HTML:
```html
<!DOCTYPE html>
<html lang="pl">
  <head>
    <!-- Informacje o stronie, oraz zasobach !-->
  </head>
  <body>
    <!-- Opis struktury strony internetowej !-->
  </body>
</html>
```

Utwórzmy plik o nazwie `index.html` i skopiujmy do niego powyższy kod. Teraz wypełnijmy własnym kodem sekcję nagłówkową i ciało strony.

Do sekcji nagłówkowej dodaj tag `<title>`, oraz tytuł strony jako jego zawartość. Przykład: 
```html
<title>Twoja nazwa strony</title>
```

Do ciała strony dodajmy nagłówek najwyższego poziomu:
```html
<h1>Twój nagłówek</h1>
```
> PROTIP: na całej podstronie powinien znajdować się tylko jeden tag <h1>

Zapisujemy zmiany. Tak przygotowany plik możemy uruchomić w przeglądarce.

### Sekcja nagłówkowa

Niestety, natknęliśmy się na problem - brak polskich znaków. by temu zaradzi, musimy poinformować przeglądarkę, z jakiego kodowania znaków chcemy korzystać.
```html
<meta charset=“utf-8”>
```
[Więcej o tagach meta](https://github.com/akai-org/frontend-workshops/wiki/Tagi--meta-)

Nadajmy nagłówkowi trochę koloru:
```html
<style type="text/css">
  h1 { color: red }
</style>
```

Stylowanie w pliku HTML nie jest dobrą praktyką. Powinniśmy przenieść nasze style do innego pliku z rozszerzeniem *.css np. `main.css`.

Załączamy go do naszej strony w taki sposób:
```html
<link rel="stylesheet" type="text/css" href="main.css">
```

Tym samym tagiem możemy również załączyć faviconę:
```html
<link rel="icon" href="favicon.ico" />
```

### Ciało strony
Stronę budujemy z tagów o różnych właściwościach i przeznaczeniach.

#### Nagłówki
```html
<h1>Nagłówek 1</h1>
<h2>Nagłówek 2</h2>
<h3>Nagłówek 3</h3>
<h4>Nagłówek 4</h4>
<h5>Nagłówek 5</h5>
<h6>Nagłówek 6</h6>
```

#### Akapit
```html
<p>Lorem ipsum ...</p>
```
Interpreter HTML domyślnie ignoruje niektóre znaki, takie jak przełamanie lini, dlatego efektem tego kodu:
```html
<p>
  Pierwsza linijka
  Druga linijka
</p>
```
będzie: `Pierwsza linijka Druga linijka`. Najprostszym sposobem będzie dodanie tagu przełamania lini:

#### Przełamanie lini
```html
<br> 
<!-- lub !-->
<br />
```

#### Pozioma linia oddzielająca
```html
<hr>
```

#### Cytaty
```html
<blockquote>
  Programować, albo nie programować <br />
  Oto jest pytanie...
</blockquote>
```

#### Blok
```html
<div>
  <p></p>
</div>
```

### Atrybuty
```html
<div id="header"></div>
<div class="blue"></div>
```