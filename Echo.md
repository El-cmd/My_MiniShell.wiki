# Fix Echo

- echo '$':'$'='| cat -e devrais afficher '$:$=$'

- echo $"HOME" doit afficher HOME

- echo $"USER" devrait afficher USER

- echo $DONTEXIST Hola = devrait afficher hola

- echo oui -n, le -n ne s'affiche pas si il est apres 

- echo $HOLA doit prendre tout ce qu'il y a dans hola meme si il y a un espace entre

- echo '$?$' sans les quote est censé renvoyer 0$

- |echo ne devrait pas marcher ☑️

- echo " oui $USER" ne doit pas supprimer oui ☑️

- echo $''HOME doit afficher HOME ☑️

- echo " efwofef non $" = rien ne s'affiche ☑️

- echo -noui = manque un saut de ligne ☑️

- echo $'USER' affiche le   '$' ☑️

- 'echo' ou "echo" n'affiche pas les arguments ☑️