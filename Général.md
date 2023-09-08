# Problemes Généraux

- $$ devrait afficher un message d'erreur

- """" ou '''' devrait afficher un message d'erreur

- $oui ne devrait rien afficher

- export > ou ls > devrait afficher un message d'erreur

- "$HOMEdskjhfkdshfsd" si il y a un caractere apres une variable d'env qui 
existe, elle est quand meme remplacee

- changer variable globale (enlever struct)

- des "" ou '' dans les redirection fait planter le terminal

- faire en sorte que ctrl+c ait le bon retour signal en sortie

- ctrl+C dans le here_doc = ne devrait pas fermler le shell

- "$HOMEdskjhfkdshfsd" censé afficher command not found ☑️

- gere + et - dans exit ☑️

- Ctrl+\ pas geré avec sigabort ☑️

- Faire un appel a isatty (si isatty = 1, exit) ☑️

- '$>' oui ou '$\' etc n'est pas cense marcher ☑️

- rl_outstream = stderr pour que le prompt ne s'affiche pas sur la sortie standard ☑️

- ls || ne devrait pas marcher ☑️

- "ls" | "ls" = quote non geres (deuxieme arguments pas trim) ☑️

- "ls | ls"  = quote non geres (arguments considere separements) ☑️