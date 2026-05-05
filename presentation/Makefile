# Makefile -- compile Beamer presentation to PDF
# Usage: make (from presentation/ directory)

TEX = main
PDF = $(TEX).pdf

.PHONY: all clean

all: $(PDF)

$(PDF): $(TEX).tex bibliography.bib
	pdflatex -interaction=nonstopmode $(TEX).tex
	bibtex $(TEX)
	pdflatex -interaction=nonstopmode $(TEX).tex
	pdflatex -interaction=nonstopmode $(TEX).tex

clean:
	rm -f $(TEX).pdf $(TEX).aux $(TEX).log $(TEX).toc $(TEX).out $(TEX).nav $(TEX).snm $(TEX).bbl $(TEX).blg $(TEX).vrb
