LATEXMK = latexmk -xelatex

all: Master

Master:
	$(LATEXMK) MasterThesis

gogo:
	$(LATEXMK) -gg MasterThesis

clean:
	$(LATEXMK) -c MasterThesis

distclean:
	$(LATEXMK) -C MasterThesis
	rm -f MasterThesis.bbl
