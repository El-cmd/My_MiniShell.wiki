# Fix Export

- export oui=$USER affiche export ☑️

- export += pas gere

- export oui=$USER ne marche que si la variable est cree

- export oui='   non'(espaces pas geres) ☑️

- export > devrait afficher un message d'erreur

- export 9oui ne devrait pas marcher ☑️

- export HOL@=bonjour devrait afficher un message d'erreur ☑️

- export HOLA =bonjour indiquer un message d'erreur ☑️

- export HOLA= bonjour censé afficher HOLA= dans env ☑️

- export hola=$HOME cense affiche le HOME

- export HOLA=bonjour=casse-toi doit etre egal a bonjour=casse-toi si on appel $HOLA

- les " " disparaisse dans export ☑️

- on est cense gere les export sans egal genre export oui mais vu que export est un copier de env on peut pas 
