BCMD = /Users/shimada/.python/2.7.5/site-packages/blockdiag
SCMD = /Users/shimada/.python/2.7.5/site-packages/seqdiag
OPT = -f '/Users/shimada/Library/Fonts/ipagp.ttf'

.SUFFIXES:
.SUFFIXES: .blockdiag .seqdiag .png
.blockdiag.png :
	$(BCMD) $(OPT) $< -o $@ 
.seqdiag.png :
	$(SCMD) $(OPT) $< -o $@ 

bsource=$(wildcard *.blockdiag)
bdist=$(bsource:.blockdiag=.png)

ssource=$(wildcard *.seqdiag)
sdist=$(ssource:.seqdiag=.png)

.PHONY: all
all: $(bdist) $(sdist)

