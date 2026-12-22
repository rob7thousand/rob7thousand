<pre><code>~ % cat ~/.gitconfig

[user]
    name = "roberto delgado"
    location = "san francisco, ca"

[profile "work"]
    company = "samara"
    title = "data manager"

[profile "personal"]
    art = "joan miró"
    short-fiction = "for esmé—with love and squalor"
    programming = true
    curious = true

[profile "website"]
    url = "<a href="https://www.radeljr.com/">radeljr.com</a>"
    try = "tree"

[alias]
    rob = config get --all --show-names \
        --show-scope --regexp ^profile[.]
</code></pre>
