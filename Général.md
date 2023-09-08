# Problemes Généraux

- Faire un appel a isatty (si isatty = 1, exit) ☑️

- $$ devrait afficher un message d'erreur

- """" ou '''' devrait afficher un message d'erreur

- $oui ne devrait rien afficher

- '$>' oui ou '$\' etc n'est pas cense marcher ☑️

- rl_outstream = stderr pour que le prompt ne s'affiche pas sur la sortie standard ☑️

- ls || ne devrait pas marcher ☑️

- "ls" | "ls" = quote non geres (deuxieme arguments pas trim) ☑️

- "ls | ls"  = quote non geres (arguments considere separements) ☑️