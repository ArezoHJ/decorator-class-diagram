# Decorator Class Diagram

Ett litet Java-projekt som visar hur **Decorator-mönstret** kan användas för att lägga till funktionalitet till en befintlig klass utan att ändra den.

Projektet visar en `Shape` som kan vara en `Circle` eller `Rectangle`. Klassen `RedShapeDecorator` använder dekoratormönstret för att lägga till en röd ram när formen ritas.

## Funktionalitet

- Rita en cirkel
- Rita en rektangel
- Lägg till en röd ram till en cirkel
- Lägg till en röd ram till en rektangel

## Klasser

| Klass | Ansvar |
|---|---|
| `Shape` | Gränssnitt som definierar metoden `draw()` |
| `Circle` | Grundimplementering av en cirkel |
| `Rectangle` | Grundimplementering av en rektangel |
| `ShapeDecorator` | Abstrakt basklass som omsluter ett `Shape`-objekt |
| `RedShapeDecorator` | Konkret dekorator som lägger till en röd ram |
| `Main` | Startklass som demonstrerar dekoratormönstret |

## Hur det fungerar

Decorator-mönstret låter `RedShapeDecorator` utöka beteendet hos ett `Shape`-objekt:

1. Dekoratorn tar emot ett `Shape`-objekt i konstruktorn.
2. Den anropar formens befintliga `draw()`-metod.
3. Den lägger sedan till extra beteende, i detta fall utskrift av `Border Color: Red`.

Det går därför att kombinera eller dekorera befintliga objekt utan att ändra deras ursprungliga klasser.

## Köra projektet

Projektet är skapat som ett IntelliJ IDEA Java-projekt. Öppna projektmappen i IntelliJ IDEA och kör `Main.main()`.

Det går också att kompilera och köra projektet från terminalen:

```bash
javac -d out src/*.java
java -cp out Main
```

## Exempeloutput

```text
Circle:
Shape: Circle

Circle with red border:
Shape: Circle
Border Color: Red

Rectangle with red border:
Shape: Rectangle
Border Color: Red
```

## Projektstruktur

```text
decorator-class-diagram/
├── src/
│   ├── Shape.java
│   ├── ShapeDecorator.java
│   ├── RedShapeDecorator.java
│   ├── Circle.java
│   ├── Rectangle.java
│   └── Main.java
├── out/
├── .gitignore
└── README.md
```
