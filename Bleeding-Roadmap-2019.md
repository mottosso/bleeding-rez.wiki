![image](https://user-images.githubusercontent.com/2152766/59941458-21b2ae80-9455-11e9-9673-7a4fb57085c0.png)

Notes on where Bleeding Rez is headed for 2019.

```bash
$ pip install rez                                 # Simplified installation
$ rez install pipz yumz scoopz                    # Native package manager
$ rez env scoopz -- install python git 7zip nano  # Utilise global repositories..
$ rez env python-3.7 pipz -- install PySide2      # ..for both applications and libraries
$ rez env PySide2                                 # 
> $                                               # Profit
```

That is..

- [ ] **Rez Core** - Facilitate third-party extensions, such as external package management and localisation
- [ ] **Favour adoption** - First-use is critical to the success of Rez, and every first-time user is working on a small scale, in his home environment