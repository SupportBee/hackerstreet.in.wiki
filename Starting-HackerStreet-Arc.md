```
ssh -p 4444 apps@128.199.131.20
cd ~/arc
screen
```

In screen

```
mzscheme -f as.scm
```

In the arc prompt

```
> (load "news.arc")
> (nsv)
```

Detach the screen with "Ctrl+a" + "d"