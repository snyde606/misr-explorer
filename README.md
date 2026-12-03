# MISR Explorer

A companion site for the paper. Each treatment effect in Figure 4B links to its paper, laid out stage by
stage: how the paper was read (extraction), every simulated participant's conversation (simulation), the
results re-computed from those conversations (analysis), and the verification audit.

The site is static: `index.html` plus `data/`. Compressed files are gzip stored as base64 text
(`*.gz.b64.txt`); the page unpacks them in the browser.

## Paper text

The pipeline's LLM calls were sent each paper's text. That text is reproduced here only for papers
published under a Creative Commons license; each paper's card names its license and links the original.
For every other paper, the paper's text is replaced by a note; the experiment materials shown to
simulated participants are kept. The papers themselves are not hosted here.

Built by `studies/companion/build_site_data.py` and `make_public_site.py` in the project repository.
