There are mainly two ways how publications can be added.
1. Using Bibsonomy
2. Manually

## Using Bibsonomy

1. You provide us with your bibsonomy user name and a tag for the KnowGraphs project. We add this information to our [papers.json](https://github.com/KnowGraphs/knowgraphs-website/blob/develop/papers.json) file. Please note that we _do not need any password_. We only use the publicly accessible list of paper references on bibsonomy.
2. Add the tag to publications on bibsonomy that have KnowGraphs in their acknowledgements.
3. Next time the website is updated (is done at least once a week) a program will download the bibtex for all papers that have the provided account name and tag. These papers will be added to the papers page.

## Manually

A publication is represented by an `.nt` file in the [`data/papers`](https://github.com/KnowGraphs/knowgraphs-website/tree/develop/data/papers) directory. The files are RDF files and have a common scheme. In the following, we will assume the following example publication:

Max Power, Barney Gumble and Apu Nahasapeemapetilon: "Our great paper". In Proceedings of the 2nd International Beer Conference (IBC), 2022.

We start with the head of the file which defines some general prefixes:
```
@prefix kg: <https://dice-research.org/> .
@prefix kgpapers: <https://dice-research.org/papers/> .
@prefix schema: <https://schema.dice-research.org/> .

```

For our paper, we need an IRI. This IRI is a unique identifier. Hence, we need a new IRI for each paper. It makes sense to use the `kgpapers:` prefix. For our example, we use `kgpapers:BeerPaper`. After that, we add the following line, which defines our paper as a publication:
```
kgpapers:BeerPaper a schema:Publication ;
  schema:type "Publication" ;
  schema:publicationType "article" ;
```
Next, we define the title, the year and the source of the publication.
```
  schema:title "Our great paper" ;
  schema:year "2022" ;
  schema:source "Proceedings of the 2nd International Beer Conference (IBC)" ;
```
We define the authors. This is done first by listing the authors as RDF entities before listing their names as literals. Please ensure to stick to the order of the paper's authors.
```
  schema:author kg:MaxPower, kg:BarneyGumble, kg:ApuNahasapeemapetilon;
  schema:authorName "Max Power", "Barney Gumble", "Apu Nahasapeemapetilon" ;
```
We should add links to our paper. We take two arxiv links for this example. Note that the first link is a more "general" link to the paper while the second link should point to the PDF. Please make sure to put the links into angular brackets.
```
  schema:url <https://arxiv.org/abs/2003.02320> ;
  schema:pdfUrl <https://arxiv.org/pdf/2003.02320.pdf> ;
```
Finally, we should add a link to bibsonomy. Since this manual work is typically only done if there is no bibsonomy entry for this paper, we use an empty literal as value.
```
  schema:bibsonomyId "" .
```
Note that the last line ends with a full stop instead of a semicolon. The order of the lines above does not play a major role as long as 1) the first line starts with the paper IRI, 2) the last line ends with a full stop and 3) all other lines end with a semicolon.

The full example as a single block would look as follows:
```
@prefix kg: <https://dice-research.org/> .
@prefix kgpapers: <https://dice-research.org/papers/> .
@prefix schema: <https://schema.dice-research.org/> .

```

For our paper, we need an IRI. This IRI is a unique identifier. Hence, we need a new IRI for each paper. It makes sense to use the `kgpapers:` prefix. For our example, we use `kgpapers:BeerPaper`. After that, we add the following line, which defines our paper as a publication:
```
kgpapers:BeerPaper a schema:Publication ;
  schema:type "Publication" ;
  schema:publicationType "article" ;
  schema:title "Our great paper" ;
  schema:year "2022" ;
  schema:source "Proceedings of the 2nd International Beer Conference (IBC)" ;
  schema:author kg:MaxPower, kg:BarneyGumble, kg:ApuNahasapeemapetilon;
  schema:authorName "Max Power", "Barney Gumble", "Apu Nahasapeemapetilon" ;
  schema:url <https://arxiv.org/abs/2003.02320> ;
  schema:pdfUrl <https://arxiv.org/pdf/2003.02320.pdf> ;
  schema:bibsonomyId "" .
```