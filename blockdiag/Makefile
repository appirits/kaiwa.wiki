CMD = /Users/shimada/.python/2.7.5/site-packages/blockdiag
OPT = -f '/Users/shimada/Library/Fonts/ipagp.ttf'

.blockdiag.png:
	$(CMD) $(OPT) $< -o $@ 

sourcefiles=$(wildcard *.blockdiag)
distfiles=$(sourcefiles:.blockdiag=.png)

.PHONY: all
	all: $(distfiles)

db-design.png: db-design.blockdiag
	$(CMD) $(OPT) db-design.blockdiag -o $@ 
