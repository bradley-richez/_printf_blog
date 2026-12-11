# Revue de notre projet `_printf` en C

## 1. Introduction

Dans cet article, je présente mon analyse de notre projet de groupe : une version de la fonction `printf` qui prend en charge `%c`, `%s`, `%d`, `%i` et `%%`.

La revue couvre les cinq fichiers du projet : `_printf.c`, `_dispatcher.c`, `_handler.c`, `_support_functions.c` et `main.h`. Le projet doit compiler en GNU89, utiliser uniquement les fonctions autorisées et respecter le style Betty. Chaque fichier peut contenir au maximum cinq fonctions, et les variables globales sont interdites.

## 2. Axe d’analyse

**Axe choisi : analyse de la chaîne de format et identification des spécificateurs.**

`_printf` doit interpréter la chaîne de format pour savoir quoi afficher. Dans `_printf.c`, la fonction la parcourt caractère par caractère. Un caractère ordinaire est affiché directement. Lorsqu’elle rencontre `%`, elle examine le caractère suivant : les deux caractères peuvent former une conversion comme `%d`, `%s`, `%i`, `%c` ou `%%`.

La fonction `dispatcher()` identifie les spécificateurs pris en charge et sélectionne la fonction correspondante. `_printf` doit ensuite avancer au bon endroit dans la chaîne. `%d` utilise deux caractères du format et consomme un argument entier, tandis que `%%` utilise aussi deux caractères. Si le spécificateur est inconnu, comme dans `%q`, notre programme affiche `%q` tel quel au lieu d'une erreur.

Cet axe comprend également la gestion des formats incomplets. La fonction `null_flag()` vérifie le format avant l’affichage et rejette un `%` seul en fin de chaîne. Le cas `"%%%"` révèle toutefois une incohérence : la vérification l’accepte, alors que les deux premiers `%` forment déjà une paire et laissent le troisième isolé. Mon analyse porte donc sur la lecture du format, son découpage en conversions, la détection des spécificateurs et la gestion des formats mal formés.

## 3. Prompt envoyé à l’IA

Le prompt original est reproduit en anglais, tel qu’il a été envoyé.

```text
My printf project in C (\_printf.c, \_dispatcher.c, \_handler.c, \_support_functions.c, main.h).



Review my project code as a code reviewer. **Do not modify any files or provide corrected or optimized versions of the code.** For each issue or notable observation, specify the file and line number, describe what you observed, and explain why it matters. If you find no issues in a category, say so clearly.



Review the following:

1. Code structure and readability
2. Logical correctness
3. Memory safety and low-level concerns
4. Edge cases and undefined behavior
5. Efficiency and architectural decisions

Also check whether the project meets these constraints:

- The code must compile with `-Wall -Werror -Wextra -pedantic -std=gnu89 -Wno-format`.
- The only permitted functions are `write`, `malloc`, `free`, `va_start`, `va_end`, `va_copy`, and `va_arg`.
- The code must follow Betty style.
- Each file may contain no more than five functions.
- Global variables are prohibited.
```

## 4. Résumé des retours de l’IA

- **Structure du code.** Le tableau de `_dispatcher.c` indique clairement quelle fonction traite chaque spécificateur. `%d` et `%i` utilisent la même fonction, ce qui évite de dupliquer le code de conversion des entiers (lignes 15 à 21).
- **Analyse de la chaîne de format.** Le programme rejette `"%"` : il n’affiche rien et renvoie `-1`. En revanche, il accepte `"%%%"`, affiche `%%` et renvoie `2` si les écritures réussissent.
- **Fiabilité des écritures.** Le compteur augmente sans vérifier combien d’octets `write()` a réellement écrits. Si la sortie standard est fermée, `_printf("abc")` renvoie quand même `3`. De même, si une chaîne n’est écrite qu’en partie, sa longueur entière est comptée.
- **Mémoire et arguments.** La conversion de `INT_MIN` évite un débordement et la mémoire allouée est libérée. Deux risques subsistent : si `_rev_string` reçoit une chaîne vide, elle accède à `s[-1]`, avant le début de la chaîne. De plus, sur certaines plateformes, la façon de transmettre `va_list` aux fonctions de traitement peut conduire à relire le même argument.
- **Efficacité.** Avec `%s`, la fonction transmet toute la chaîne en un seul appel à `write()`. En revanche, `_printf("CHAINE")` appelle `write()` à chaque caractères de  CHAINE, une fois par lettre.

## 5. Évaluation critique

J’ai distingué les remarques que je peux vérifier directement dans le code de celles qui dépendent de la plateforme ou de conditions particulières.

### Ce que je peux confirmer

**Le traitement du `%` final est incohérent.** C’est la remarque la plus pertinente pour mon axe d’analyse. Dans `"%%%"`, `null_flag()` accepte le dernier `%` parce que le caractère précédent est aussi un `%`. Pourtant, dans la boucle d’affichage, ce caractère précédent fait déjà partie de la première paire. La validation laisse donc passer un `%` isolé.

**L’identification des spécificateurs est claire.** Le tableau de `_dispatcher.c` associe chaque caractère à sa fonction. Le cas `"%%%"` montre que le problème vient de la façon dont les deux parcours lisent la chaîne, et non du choix de la fonction associée à `%%`.

### Les remarques que je dois nuancer

**Le risque dans `_rev_string` dépend de la chaîne reçue.** Avec une chaîne vide, la fonction peut accéder à `s[-1]`. Toutefois, lorsque `_printf` convertit un entier, même zéro produit la chaîne `"0"`. Le défaut existe donc dans `_rev_string`, mais la conversion habituelle des entiers ne lui fournit pas de chaîne vide.

**Le résultat du contrôle de compilation dépend de l’environnement.** Le contrôle en GNU89 avec Clang et les en-têtes MinGW a signalé un conflit sur `_itoa`. Notre projet déclare cette fonction avec deux paramètres, alors que MinGW en déclare trois. La compilation avec GCC sous Linux reste à confirmer.

## 6. Réflexion sur l’IA comme outil de revue

**Point fort.** L’IA a mis en relation deux fonctions dont la logique paraît cohérente quand on les lit séparément. Les références aux lignes et l’exemple `"%%%"` m’ont permis de suivre le raisonnement caractère par caractère. Je peux ainsi expliquer où les deux parcours divergent.

**Limite.** Lors de la première lecture, l’IA n’avait relevé aucun obstacle évident à la compilation. C’est le contrôle avec les en-têtes qui a révélé le conflit sur `_itoa`.

**Risque propre au C bas niveau.** `va_list` sert à lire les arguments dans l’ordre. Avec `_printf("%d %d", 10, 20)`, la fonction doit lire `10`, puis `20`. Sur certaines plateformes, la façon dont notre code transmet cette liste peut lui faire lire `10` deux fois. Avec un seul `%d`, ce problème passe inaperçu.

## 7. Conclusion

On peut faire confiance à l’IA pour une première relecture du code. Avec `"%%%"`, elle m’a montré un problème simple à comprendre : les deux premiers % forment une paire, mais mon programme accepte aussi le dernier `%` alors qu’il est seul.

Pour la mémoire ou la compilation, elle n'a pas pu compiler et réelement vérifier ses remarques avec des tests. L’IA m’aide surtout à savoir où regarder et quoi vérifier.
