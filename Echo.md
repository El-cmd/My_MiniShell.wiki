# Fix Echo

- |echo ne devrait pas marcher

- echo " oui $USER" ne doit pas supprimer oui

- echo '$':'$'=' | cat -e = leaks

- echo '$':'$'='| cat -e devrais afficher '$:$=$'

- echo $"HOME" doit afficher HOME

- echo $''HOME doit afficher HOME

- echo $DONTEXIST Hola = devrait afficher hola

- echo '$?$' sans les quote est censé renvoyer 0$

- echo " efwofef non $" = rien ne s'affiche 

- echo -noui = manque un saut de ligne

- echo $'USER' n'affiche   pas   le   '$' ☑️

- echo $"USER" devrait afficher USER

- echo '$?$' sans les quote est censé renvoyer 0$

- 'echo' ou "echo" n'affiche pas les arguments ☑️