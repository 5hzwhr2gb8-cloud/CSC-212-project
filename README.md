URL Security Screener

CSC 212 (Theory of Computing) class project, Fall 2026, by Patrick Cooney.

A small Python tool that reads a link as plain text and warns if it has one of two warning signs. The link is never opened. The checker is a nondeterministic finite automaton (NFA) built with automata-lib.

What it flags

A link is flagged if either of these is true:

The text login appears anywhere in it.
An @ appears before the first /.

Before checking, preprocess lowercases the link, removes a leading http:// or https://, and replaces every character other than l, o, g, i, n, @, / with x.

Files
File	Purpose
url_screener.py	The NFA, preprocess, is_risky, and an interactive prompt
test_screener.py	21 test cases, plus NFA and DFA state counts
run_urls.py	Runs every link in test_urls.csv and prints the totals
test_urls.csv	Labeled links (safe and malicious-style)
results_table.csv	Results of the 30-link data run
*.jff	The same NFA for JFLAP
requirements.txt	Python dependency
Setup

Requires Python 3.9 or newer.

pip install -r requirements.txt
Run
python url_screener.py     # paste a link to check it (Enter to quit)
python test_screener.py    # run the test cases
python run_urls.py         # run the labeled links

In Google Colab, upload the files, run %pip install automata-lib, then use %run before each script name.

Results

The model has 9 NFA states. Subset construction gives an 11-state DFA.

In the 30-link data run, it caught 5 malicious links, missed 12, wrongly flagged 6 safe links, and correctly passed 7. All 7 real phishing links from PhishTank were missed.

Data source

Seven live phishing links were taken from PhishTank, accessed 14 December 2026, all listed as valid phishing. They appear in results_table.csv. Do not visit them. The other links are well-known sites or made-up examples on reserved domains.

Limitations
Only matches fixed text, with no domain, hosting, or reputation checks.
Misses spelling and encoding tricks (l0gin, %6Cogin), lookalike domains, raw IP addresses, and shortened links.
Flags real login pages, since they contain the word login.
Only http:// and https:// are stripped, so other schemes can hide an @.
