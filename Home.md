# LISTE DES PROBLEMES

- Ctrl+\ pas geré avec sigabort


- Faire un appel a isatty (si isatty = 1, exit)

- Export oui=$USER affiche export

- gere + et - dans exit

- '$>' oui ou '$\' etc n'est pas cense marcher


- "$HOMEdskjhfkdshfsd" censé afficher command not found

- echo '$?$' sans les quote est censé renvoyer 0$

- <<$USER = segfault

- export += pas gere

- tentative d'acces a un dossier supprimer = segfault

- verifier que OLDPWD exite apres un rm -rf pour pas segfault quand on fais pwd ou un cd dans un dossier supprime ☑️

- rl_outstream = stderr pour que le prompt ne s'affiche pas sur la sortie standard

- cat '"'" = segfault ☑️

- 'echo' ou "echo" n'affiche pas les arguments ☑️

- ls || ne devrait pas marcher ☑️

- changer variable globale (enlever struct)

- ctrl+C dans le here_doc = fermeture du shell


- separer la gestion de export et env, dans export on peut mettre genre hey et dans env on peut mettre que oui=non par exemple

- export 'oui=        non' = segfault ou bugs

- export oui= '   non'(espaces pas geres) 

- export "" ou  > ou / ou \ ou - ou % ou $0 devrait mettre un message d'erreur et ne rien mettre dans export

- export 9oui ne devrait pas marcher

- export HOL@=bonjour devrait afficher un message d'erreur

- export HOLA =bonjour indiquer un message d'erreur

- export HOLA= bonjour censé afficher HOLA= dans env

- export hola=$HOME cense affiche le HOME

- export HOLA=bonjour=casse-toi doit etre egal a bonjour=casse-toi

- "ls" | "ls" = quote non geres (deuxieme arguments pas trim) ☑️

- "ls | ls"  = quote non geres (arguments considere separements) ☑️

- les " " disparaisse dans export 

- on ne peut pas export si ya pas de =

- faire en sorte que ctrl+c ait le bon retour signal en sortie