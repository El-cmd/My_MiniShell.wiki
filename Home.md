# LISTE DES PROBLEMES

- Ctrl+\ pas gere avec sigabort

- faire un appel a isatty (si isatty = 1, exit)

- export $USER n'affiche pas USER dans env

- <<$USER = segfault

- export += pas gere

- verifier que OLDPWD exite apres un rm -rf pour pas segfault quand on fais pwd ou un cd dans un dossier supprime

- rl_outstream = stderr pour que le prompt ne s'affiche pas sur la sortie standard

- cat '"'" = crash (corrige)

- pwd dans un dossier cree = leaks (corrige)

- 'echo ' ne devrait pas fonctionner

- 'echo' ou "echo" ne mette plusles espaces apres "   oui" par exemple

- ls || ne devrait pas marcher

- changer variable globale (enlever struct)

- ctrl+C dans le here_doc = fermeture du shell

- export oui=non + export oui=oui + env = leaks (corrige)

- export 'oui=        non' = segfault ou bugs

- export oui= '   non'(espaces pas geres)

- '$'?'+'$'?' ou echo '$'?'+'$'?' = leaks

- "ls" | "ls" = quote non geres (deuxieme arguments pas trim)

- "ls | ls"  = quote non geres (arguments considere separements)

- << oui + delimiter = leaks (corrige)

- << oui + ctrl+D = leaks (corrige)

- echo " efwofef non $" = le $ (corrige)

- echo -n'oui' et echo -noui = probleme

- echo $'USER' n'affiche   pas   le   '$'

- "  wewegerre  rergr" = leaks (corrige)

- "" = error (corrige)

- oui | non = invalid read of size (corrige)

- exit avec arguments = leaks (corrige)

- faire en sorte que ctrl+c ait le bon retour signal en sortie