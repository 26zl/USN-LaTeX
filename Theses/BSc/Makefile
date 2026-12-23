LATEXMK = latexmk -xelatex

all: BSc

BSc:
	$(LATEXMK) BScThesis

gogo:
	$(LATEXMK) -gg BScThesis

clean:
	$(LATEXMK) -c BScThesis

distclean:
	$(LATEXMK) -C BScThesis
	rm -f BScThesis.bbl
