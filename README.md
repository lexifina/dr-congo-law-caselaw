# RD Congo : décisions de justice (privé)

Décisions de justice relatives à la République démocratique du Congo, une par fichier :
`<juridiction>/<année>/<date>-<numéro>.md`. Un commit par décision, daté à midi (Africa/Kinshasa) du jour de la
décision ; trailers `Decided`, `Court`, `Source`, `Source-status`.

## Contenu actuel

- `ccja/` : arrêts de la Cour commune de justice et d'arbitrage (CCJA) de l'OHADA rendus sur des recours formés contre
  des décisions de juridictions de la RD Congo ;
- `tribunal-de-commerce-de-kinshasa/`, `cour-d-appel-de-lubumbashi/`, ... : décisions de juridictions congolaises en
  droit OHADA, quand le jeu de données les reproduit.
- `cour-supreme-de-justice/`, `cour-constitutionnelle/` : arrêts que Leganet (leganet.be, site associatif de l'ASBL PPDS) transcrit dans sa rubrique « Jurisprudence », marqués `Source-status: secondary copy (Leganet ...)`.

Source : le jeu de données « OHADA CCJA Court Decisions Corpus » (Maathis-com, Hugging Face, CC-BY-4.0), compilé à
partir des arrêts publiés par la CCJA et de la base OHADATA (ohada.com). Copie secondaire : seul le texte de la décision
est repris ; les résumés du jeu de données, les sommaires d'OHADATA et les observations de doctrine sont omis.
Exclues : les affaires protégées (mineurs, infractions sexuelles, statut personnel et famille). Les lignes sans date
sont écartées.
