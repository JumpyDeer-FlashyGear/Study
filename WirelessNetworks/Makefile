FIGS := $(patsubst %.tex,%.pdf,$(filter-out figures/figstyle.tex,$(wildcard figures/*.tex)))

all: WirelessNetworks.pdf

figures: $(FIGS)

figures/%.pdf: figures/%.tex figures/figstyle.tex
	cd figures && lualatex -interaction=nonstopmode -halt-on-error $*.tex

WirelessNetworks.pdf: WirelessNetworks.tex preamble.tex $(wildcard chapters/*/*.tex) $(FIGS)
	latexmk -lualatex -interaction=nonstopmode -halt-on-error WirelessNetworks.tex

clean-aux:
	rm -f figures/*.aux figures/*.log
	latexmk -c WirelessNetworks.tex

.PHONY: all figures clean-aux
