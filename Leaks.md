# Fix Leaks

- echo 'ww'e'we'f'wef' = invalid read

- ls | | ls + ctrl+d = leaks ☑️

- $DONTEXIST Hola = leaks ☑️

- echo '$':'$'=' | cat -e = leaks ☑️

- echo $DONTEXIST Hola = leaks ☑️

- ctrl+c et ctrl+\ = still reachable ☑️

- echo '   ouoi $' = leaks ☑️

- '$'?'+'$'?' ou echo '$'?'+'$'?' = leaks ☑️

- << oui + delimiter = leaks ☑️

- << oui + ctrl+D = leaks ☑️

- "  wewegerre  rergr" = leaks ☑️

- exit avec arguments = leaks ☑️

- "" et ' ' = leaks ☑️

- 'echo ' = leaks ☑️

- $> oui puis exit = leaks ☑️

- exit avec arguments = leaks ☑️

- pwd dans un dossier cree = leaks ☑️

- ls | | oui = invalid read of size ☑️

- export sans rien puis exit = leaks ☑️

- echo """" = invalid write ☑️

- oui | non = invalid read of size ☑️

- export oui=non + export oui=oui + env = leaks ☑️

- exit avec arguments = leaks ☑️