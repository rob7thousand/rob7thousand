```text
~ % cat ~/.gitconfig

[user]
    name = "roberto delgado"
    alias = "rob"
    location = "san francisco, ca"

[profile "work"]
    title = "data manager"

[profile "personal"]
    art = "joan miró"
    short-fiction = "for esmé—with love and squalor"
    programming = true

[alias]
    rob = config get --all --show-names \
        --show-scope --regexp ^profile[.]
```
