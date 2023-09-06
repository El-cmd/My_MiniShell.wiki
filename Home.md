# LISTE DES PROBLEMES

- Ctrl+\ pas geré avec sigabort

- ""''echo hola""'''' que""'' tal""''  ou echo "$""" = leaks

- $> echo -nnnnn puis exit = leaks

- |echo ne devrait pas marcher

-  echo " oui $USER" ne doit pas supprimer oui

- echo '$':'$'=' | cat -e = leaks

- echo '$':'$'='| cat -e devrais afficher '$:$=$'

- echo $"HOME" doit afficher HOME

- echo $''HOME doit afficher HOME

- echo $DONTEXIST Hola = leaks

- echo $DONTEXIST Hola = devrait afficher hola

- Faire un appel a isatty (si isatty = 1, exit)

- Export oui=$USER affiche export

- gere + et - dans exit

- '$>' oui ou '$\' etc n'est pas cense marcher

- echo $? | echo $? | echo $? = leaks

- "$HOMEdskjhfkdshfsd" censé afficher command not found

- echo '$?$' sans les quote est censé renvoyer 0$

- export sans rien puis exit = leaks ☑️

- <<$USER = segfault

- export += pas gere

- tentative d'acces a un dossier supprimer = segfault

- verifier que OLDPWD exite apres un rm -rf pour pas segfault quand on fais pwd ou un cd dans un dossier supprime ☑️

- rl_outstream = stderr pour que le prompt ne s'affiche pas sur la sortie standard

- cat '"'" = crash ☑️

- pwd dans un dossier cree = leaks ☑️

- 'echo ' = leaks ☑️

- ls | | ls + ctrl+d = leaks

- 'echo' ou "echo" n'affiche pas les arguments ☑️

- ls || ne devrait pas marcher ☑️

- changer variable globale (enlever struct)

- ls | | oui = invalid read of size ☑️

- ctrl+C dans le here_doc = fermeture du shell

- export oui=non + export oui=oui + env = leaks ☑️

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

- '$'?'+'$'?' ou echo '$'?'+'$'?' = leaks ☑️

- "ls" | "ls" = quote non geres (deuxieme arguments pas trim) ☑️

- "ls | ls"  = quote non geres (arguments considere separements) ☑️

- les " " disparaisse dans export 

- on ne peut pas export si ya pas de =

- << oui + delimiter = leaks ☑️

- << oui + ctrl+D = leaks ☑️

- echo " efwofef non $" = rien ne s'affiche 

- echo '   ouoi $' = leaks ☑️

- echo -noui = manque un saut de ligne

- echo $'USER' n'affiche   pas   le   '$'

- "  wewegerre  rergr" = leaks ☑️

- "" et ' ' = bugs ☑️

- oui | non = invalid read of size ☑️

- exit avec arguments = leaks ☑️

- faire en sorte que ctrl+c ait le bon retour signal en sortie