# Fix Leaks

- echo '   ouoi $' = leaks ☑️

- "$ewgrytruru" puis exit = leaks

- echo $DONTEXIST Hola = leaks

- ctrl+c et ctrl+\ = still reachable

- '$'?'+'$'?' ou echo '$'?'+'$'?' = leaks ☑️

- << oui + delimiter = leaks ☑️

- << oui + ctrl+D = leaks ☑️

- "  wewegerre  rergr" = leaks ☑️

- exit avec arguments = leaks ☑️

- "" et ' ' = leaks ☑️

- 'echo ' = leaks ☑️

- ls | | ls + ctrl+d = leaks

- $> oui puis exit = leaks ☑️

- exit avec arguments = leaks ☑️

- pwd dans un dossier cree = leaks ☑️

- ls | | oui = invalid read of size ☑️

- export sans rien puis exit = leaks ☑️

- echo """" = invalid write ☑️

- oui | non = invalid read of size ☑️

- export oui=non + export oui=oui + env = leaks ☑️

- exit avec arguments = leaks ☑️