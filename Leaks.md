# Fix Leaks

- echo '   ouoi $' = leaks ☑️

- echo $DONTEXIST Hola = leaks

- '$'?'+'$'?' ou echo '$'?'+'$'?' = leaks ☑️

- << oui + delimiter = leaks ☑️

- << oui + ctrl+D = leaks ☑️

- "  wewegerre  rergr" = leaks ☑️

- exit avec arguments = leaks ☑️

- "" et ' ' = leaks ☑️

- 'echo ' = leaks ☑️

- ls | | ls + ctrl+d = leaks

- $> echo -nnnnn puis exit = leaks

- exit avec arguments = leaks ☑️

- echo $? | echo $? | echo $? = leaks

- pwd dans un dossier cree = leaks ☑️

- ls | | oui = invalid read of size ☑️

- export sans rien puis exit = leaks ☑️

- ""''echo hola""'''' que""'' tal""''  ou echo "$""" = leaks

- oui | non = invalid read of size ☑️

- export oui=non + export oui=oui + env = leaks ☑️

- exit avec arguments = leaks ☑️