FIGS := $(patsubst %.tex,%.pdf,$(filter-out figures/figstyle.tex,$(wildcard figures/*.tex)))

all: DigitalCommunications.pdf

figures: $(FIGS)

figures/%.pdf: figures/%.tex figures/figstyle.tex
	cd figures && lualatex -interaction=nonstopmode -halt-on-error $*.tex

DigitalCommunications.pdf: DigitalCommunications.tex preamble.tex $(wildcard chapters/*/*.tex) $(FIGS)
	latexmk -lualatex -interaction=nonstopmode -halt-on-error DigitalCommunications.tex

clean-aux:
	rm -f figures/*.aux figures/*.log
	latexmk -c DigitalCommunications.tex

.PHONY: all figures clean-aux
