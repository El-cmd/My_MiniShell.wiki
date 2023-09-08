# Fix Export

- export HOLA=bonjour=casse-toi doit etre egal a bonjour=casse-toi si on appel $HOLA

- export += pas gere

- export hola=$HOME cense affiche le HOME

- export oui=$USER ne marche que si la variable est cree

- export oui=$USER affiche export ☑️

- export oui='   non'(espaces pas geres) ☑️

- export 9oui ne devrait pas marcher ☑️

- export HOL@=bonjour devrait afficher un message d'erreur ☑️

- export HOLA =bonjour indiquer un message d'erreur ☑️

- export HOLA= bonjour censé afficher HOLA= dans env ☑️

- les " " disparaisse dans export ☑️
