<div align="center">

```
                                                  
 mm    mm            mmmm      mmmm               
 ##    ##            ""##      ""##               
 ##    ##   m####m     ##        ##       m####m  
 ########  ##mmmm##    ##        ##      ##"  "## 
 ##    ##  ##""""""    ##        ##      ##    ## 
 ##    ##  "##mmmm#    ##mmm     ##mmm   "##mm##" 
 ""    ""    """""      """"      """"     """"   
                                                  
                                                  
```

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=3200&pause=900&color=00FF41&center=true&vCenter=true&width=520&lines=astronomy+student+%40+BNU;plasma+simulations+%26+fast+radio+bursts;Fortran+%2B+Python+%2B+too+many+dotfiles)](https://git.io/typing-svg)

[![Website](https://img.shields.io/badge/Website-songyushen.com-0D1117?style=flat-square&logo=githubpages&logoColor=00FF41)](https://songyushen.com/)
[![Blog](https://img.shields.io/badge/Blog-blog.stic.work-1F2430?style=flat-square&logo=astro&logoColor=FF5D01)](https://blog.stic.work)
![Profile views](https://komarev.com/ghpvc/?username=marc-shen&style=flat-square&color=00FF41&label=visitors)

</div>

---

```console
marc@bnu:~$ whoami --verbose
┌───────────────────────────────────────────────────────────────────────┐
│  name      : Songyu Marc Shen                                         │
│  role      : Astronomy student, Beijing Normal University             │
│  location  : Beijing, China                                           │
│  research  : PIC plasma simulations / Fast Radio Bursts               │
│  stack     : Fortran, Python, C++, Jupyter, LaTeX                     │
│  editor    : Emacs with helix-mode                                    │
│  shell     : zsh on macOS and HPC clusters                            │
│  message   : Don't be like the Visigoths, who crouch in the ruins of  │
│              Rome's faded glory yet proclaim themselves civilized.    │
└───────────────────────────────────────────────────────────────────────┘

marc@bnu:~$ cat /etc/motd
"When we try to pick out anything by itself,
 we find it hitched to everything else in the universe." — John Muir
```

---

```console
marc@bnu:~$ ls -la ~/projects --sort=recent
total 7
drwxr-xr-x  research/    EMPI-Fortran/       # plasma wave propagation, Fortran
drwxr-xr-x  research/    EMPi/               # plasma propagation & polarimetry, Python
drwxr-xr-x  research/    empi-work/          # analysis pipeline, Python
drwxr-xr-x  research/    pic-tristan/        # Tristan-MP setups
drwxr-xr-x  teaching/    computing-for-astronomy/
drwxr-xr-x  web/         dream-quest/        # blog.stic.work, Astro
drwxr-xr-x  web/         marc-shen.github.io/  # songyushen.com, Jekyll
```

| repo | what it is | stack |
|:--|:--|:--|
| [**EMPI-Fortran**](https://github.com/marc-shen/EMPI-Fortran) | Standalone high-performance plasma wave propagation & polarimetry: ray tracing, Stokes IQUV, dedispersion and RM analysis | `Fortran 2018` `MPI` `OpenMP` `HDF5` |
| [**EMPi**](https://github.com/marc-shen/EMPi) | Electromagnetic Propagation Imager: Python framework for radio-wave propagation through magnetised plasma, Jones-matrix transport and FRB dynamic spectra | `Python` `NumPy` `MPI` `HDF5` |
| [**empi-work**](https://github.com/marc-shen/empi-work) | Post-processing & visualization for the EMPi runs | `Python` `NumPy` |
| [**computing-for-astronomy**](https://github.com/marc-shen/computing-for-astronomy) | *Why Computing for Astronomy?* — notes & lectures | `Makefile` `LaTeX` |
| [**Dream-Quest**](https://github.com/marc-shen/Dream-Quest) | The way to Kadath — personal blog at [blog.stic.work](https://blog.stic.work) | `Astro` `TS` |
| [**marc-shen.github.io**](https://github.com/marc-shen/marc-shen.github.io) | Personal site at [songyushen.com](https://songyushen.com/) — Jekyll / minimal-mistakes | `Jekyll` `JS` |
| [**pic-tristan**](https://github.com/marc-shen/pic-tristan) | Tristan-MP setups & diagnostics for PIC experiments | `Fortran` |

---

<!--START_SECTION:waka-->

```console
marc@bnu:~$ gh-stats --summary
storage        930.5 MB
contributions  396 in 2026
public repos   10 (forks excluded)
member since   2019 (6 years)

marc@bnu:~$ gh-stats --commits --group-by=daypart
🌞 Morning                30 commits          █░░░░░░░░░░░░░░░░░░░░░░░░   05.08 % 
🌆 Daytime                148 commits         ██████░░░░░░░░░░░░░░░░░░░   25.04 % 
🌃 Evening                247 commits         ██████████░░░░░░░░░░░░░░░   41.79 % 
🌙 Night                  166 commits         ███████░░░░░░░░░░░░░░░░░░   28.09 % 

marc@bnu:~$ gh-stats --commits --group-by=weekday
Monday                   111 commits         █████░░░░░░░░░░░░░░░░░░░░   18.78 % 
Tuesday                  116 commits         █████░░░░░░░░░░░░░░░░░░░░   19.63 % 
Wednesday                90 commits          ████░░░░░░░░░░░░░░░░░░░░░   15.23 % 
Thursday                 112 commits         █████░░░░░░░░░░░░░░░░░░░░   18.95 % 
Friday                   81 commits          ███░░░░░░░░░░░░░░░░░░░░░░   13.71 % 
Saturday                 47 commits          ██░░░░░░░░░░░░░░░░░░░░░░░   07.95 % 
Sunday                   34 commits          █░░░░░░░░░░░░░░░░░░░░░░░░   05.75 % 

marc@bnu:~$ cloc --no-web --no-notebooks ~/src
Python                   71,832 lines        █████████████████░░░░░░░░   69.34 % 
Fortran                  20,368 lines        █████░░░░░░░░░░░░░░░░░░░░   19.66 % 
Emacs Lisp               6,520 lines         ██░░░░░░░░░░░░░░░░░░░░░░░   06.29 % 
Shell                    1,935 lines         ░░░░░░░░░░░░░░░░░░░░░░░░░   01.87 % 
CMake                    1,246 lines         ░░░░░░░░░░░░░░░░░░░░░░░░░   01.20 % 
Lua                      575 lines           ░░░░░░░░░░░░░░░░░░░░░░░░░   00.56 % 
Objective-C              572 lines           ░░░░░░░░░░░░░░░░░░░░░░░░░   00.55 % 
MATLAB                   437 lines           ░░░░░░░░░░░░░░░░░░░░░░░░░   00.42 % 
make                     84 lines            ░░░░░░░░░░░░░░░░░░░░░░░░░   00.08 % 
DOS Batch                26 lines            ░░░░░░░░░░░░░░░░░░░░░░░░░   00.03 % 

marc@bnu:~$ date -u
Sun Dec 20 18:30:53 UTC 2026
```

<!--END_SECTION:waka-->

---

```console
marc@bnu:~$ ./snake --eat-contributions --loop
```

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/marc-shen/marc-shen/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/marc-shen/marc-shen/output/github-contribution-grid-snake.svg" />
  <img alt="github contribution grid snake animation" src="./game.svg" />
</picture>

</div>

---

```console
marc@bnu:~$ cat ~/.config/toolchain.txt
```

<div align="center">

![Python](https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=00FF41)
![Fortran](https://img.shields.io/badge/Fortran-0D1117?style=for-the-badge&logo=fortran&logoColor=00FF41)
![C++](https://img.shields.io/badge/C++-0D1117?style=for-the-badge&logo=cplusplus&logoColor=00FF41)
![NumPy](https://img.shields.io/badge/NumPy-0D1117?style=for-the-badge&logo=numpy&logoColor=00FF41)
![Jupyter](https://img.shields.io/badge/Jupyter-0D1117?style=for-the-badge&logo=jupyter&logoColor=00FF41)
![LaTeX](https://img.shields.io/badge/LaTeX-0D1117?style=for-the-badge&logo=latex&logoColor=00FF41)

![Linux](https://img.shields.io/badge/Linux-0D1117?style=for-the-badge&logo=linux&logoColor=00FF41)
![macOS](https://img.shields.io/badge/macOS-0D1117?style=for-the-badge&logo=apple&logoColor=00FF41)
![Git](https://img.shields.io/badge/Git-0D1117?style=for-the-badge&logo=git&logoColor=00FF41)
![Emacs](https://img.shields.io/badge/Emacs-0D1117?style=for-the-badge&logo=gnuemacs&logoColor=00FF41)
![Astro](https://img.shields.io/badge/Astro-0D1117?style=for-the-badge&logo=astro&logoColor=00FF41)
![Cloudflare](https://img.shields.io/badge/Cloudflare-0D1117?style=for-the-badge&logo=cloudflare&logoColor=00FF41)

</div>

---

<div align="center">

```console
marc@bnu:~$ exit
logout
Connection to github.com closed. Clear skies! 🔭
```

</div>
