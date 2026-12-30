# LIR interpreter

An interpreter for LIR (_Langage IUT de Rodez_), a small BASIC-like language with French keywords, written in Java without any library.

> Archived student project, made by a team of five in the first year of a computer science degree at IUT de Rodez (2020-2021). The subject was proposed by F. Barrios.
>
> It lives on as [**lir-lang**](https://github.com/LucasVbr/lir-lang), a port in Rust that gives the same output, with downloads for Linux and Windows and a [user guide](https://projects.lucasvbr.dev/lir-lang/) in English and French.

## Example

[`examples/factorielle.lir`](examples/factorielle.lir) computes a factorial:

```
? charge examples/factorielle.lir
ok
? lance
Bienvenue dans le programme factorielle.lir !
Entrez un entier : 5
5! = 120
```

Instructions can also be typed directly. With a line number, they are added to the program; without one, they run at once:

```
? var $nom = "LIR"
? 10 affiche "Bonjour " + $nom
? lance
```

## Getting started

Requires Java 18 or later.

```sh
git clone https://github.com/LucasVbr/lir-interpreter.git
cd lir-interpreter
javac -encoding UTF-8 -d out $(find src -name '*.java' -not -path '*/tests/*')
java -cp out interpreteurlir.Analyseur
```

## Language

| Commands                 | Role                                             |
| ------------------------ | ------------------------------------------------ |
| `lance`                  | Run the program                                  |
| `liste`, `efface`        | List or delete lines                             |
| `charge`, `sauve`        | Load a program from a file, or save it           |
| `defs`                   | List the defined variables                       |
| `debut`, `fin`           | Start over, or quit                              |

| Instructions             | Role                                             |
| ------------------------ | ------------------------------------------------ |
| `var`                    | Assign a variable: `x` for integers, `$x` for text |
| `affiche`, `entre`       | Print a value, or read one from the user         |
| `si … vaen`, `vaen`      | Jump to a line, with or without a condition      |
| `procedure`, `retour`    | Call a procedure, and return from it             |
| `stop`                   | End the program                                  |

The full reference is in the [user manual](docs/manuel-utilisateur.pdf).

## Content

- [`src`](src): the interpreter and its tests
- [`examples`](examples): programs to load
- [`docs`](docs): [project report](docs/dossier.pdf), [project plan](docs/plan-projet.pdf), [user manual](docs/manuel-utilisateur.pdf) and [slides](docs/soutenance.pdf), in French

The tests need a small library from the IUT which is not in this repository. The `rendu-2021` tag holds the project as it was handed in, with all the working documents.

## Authors

- Nicolas Caminade
- Sylvan Courtiol
- Pierre Debas
- Heïa Dexter
- Lucàs Vabre
