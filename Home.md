# LISTE DES PROBLEMES

- Ctrl+\ pas geré avec sigabort

- Faire un appel a isatty (si isatty = 1, exit)

- gere + et - dans exit

- '$>' oui ou '$\' etc n'est pas cense marcher


- "$HOMEdskjhfkdshfsd" censé afficher command not found


- <<$USER = segfault


- tentative d'acces a un dossier supprimer = segfault


- rl_outstream = stderr pour que le prompt ne s'affiche pas sur la sortie standard

- cat '"'" = segfault ☑️



- ls || ne devrait pas marcher ☑️

- changer variable globale (enlever struct)

- ctrl+C dans le here_doc = fermeture du shell

- "ls" | "ls" = quote non geres (deuxieme arguments pas trim) ☑️

- "ls | ls"  = quote non geres (arguments considere separements) ☑️

- les " " disparaisse dans export 

- on ne peut pas export si ya pas de =

- faire en sorte que ctrl+c ait le bon retour signal en sortie