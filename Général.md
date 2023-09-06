# Problemes Généraux

- Faire un appel a isatty (si isatty = 1, exit)

- gere + et - dans exit

- Ctrl+\ pas geré avec sigabort

- changer variable globale (enlever struct)

- faire en sorte que ctrl+c ait le bon retour signal en sortie

- ctrl+C dans le here_doc = ne devrait pas fermler le shell

- "$HOMEdskjhfkdshfsd" censé afficher command not found

- '$>' oui ou '$\' etc n'est pas cense marcher ☑️

- "$HOMEdskjhfkdshfsd" censé afficher command not found

- rl_outstream = stderr pour que le prompt ne s'affiche pas sur la sortie standard

- ls || ne devrait pas marcher ☑️

- "ls" | "ls" = quote non geres (deuxieme arguments pas trim) ☑️

- "ls | ls"  = quote non geres (arguments considere separements) ☑️