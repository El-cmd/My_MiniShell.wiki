# Fix Export

- export oui=$USER affiche export

- export += pas gere

- export oui= '   non'(espaces pas geres) 

- export > et export $oui ne devrait pas afficher export

- export > devrait afficher un message d'erreur

- export += pas gere

- export 9oui ne devrait pas marcher ☑️

- export HOL@=bonjour devrait afficher un message d'erreur ☑️

- export HOLA =bonjour indiquer un message d'erreur ☑️

- export HOLA= bonjour censé afficher HOLA= dans env

- export hola=$HOME cense affiche le HOME

- export HOLA=bonjour=casse-toi doit etre egal a bonjour=casse-toi

- separer la gestion de export et env, dans export on peut mettre genre hey et dans env on peut mettre que oui=non par exemple

- les " " disparaisse dans export 
