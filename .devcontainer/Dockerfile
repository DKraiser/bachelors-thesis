FROM mcr.microsoft.com/devcontainers/base:bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        biber \
        inkscape \
        latexmk \
        lmodern \
        texlive-bibtex-extra \
        texlive-latex-extra \
    && rm -rf /var/lib/apt/lists/*
