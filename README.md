# squirrel-core

Shared Squirrelsoft cores used by multiple apps: `libs/sqgui`, `libs/sqfelica`, `libs/squirrelnum`.

Apps pin a commit of this repo (`squirrel-core.pin`) and check it out into their `libs/` tree.

```bash
make -C libs/sqgui test
make -C libs/sqfelica test
make -C libs/squirrelnum test
```

Suite hub: https://github.com/squirelsoft/squirrelsoft
