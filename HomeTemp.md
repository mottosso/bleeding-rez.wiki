
<details>
<summary>I'm familiar with <code>yum</code>, <code>apt-get</code>, <code>virtualenv</code> or <code>conda</code>.
</summary>


</details>
<details><summary>I'm new at this</summary>
</details>

Rez is used to create reproducible environments, to reliably build or collaborate on projects

Rez takes a request such as..

```bash
$ rez env python-3 six-1
```

..and establishes a corresponding command-line environment.

```bash
resolved by marcus@toy, on Tue Jun 25 08:08:36 2019, using Rez v2.32.1

requested packages:
python-3
six-1
~platform==windows       (implicit)
~arch==AMD64             (implicit)
~os==windows-10.0.18362  (implicit)

resolved packages:
arch-AMD64        C:\Users\manima\packages\arch\AMD64                                (local)
platform-windows  C:\Users\manima\packages\platform\windows                          (local)
python-3.7.3      C:\Users\manima\packages\python\3.7.3\platform-windows\arch-AMD64  (local)
six-1.12.0        C:\Users\manima\packages\six\1.12.0                                (local)
```
