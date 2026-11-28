# Status, limitations, and to-do list

## Status

The database is a work in progress and should currently be considered a proof of concept.

We plan to regularly rerun the automated assessments as new large language models (LLMs) become available, allowing the project to benefit from improvements in these models.

We plan to add the source files, JSON files, and instructions for rerunning the **Level** and **Importance** assessments to the new repository soon, so that you can use your preferred agent and your own version of the criteria.

The database originally included only theorems with proofs. It later proved useful to include results without proofs as a temporary measure.

## Current limitations

- The dependency fields at the end of each proof do not yet link to any internal or external files or resources.
  In many cases, we therefore recommend following the link to the original Wikipedia article
  to see the proof in context.
- Theorem extractions may contain errors, and some proofs may have been overlooked during the extraction phase.
  We plan to rerun proof extraction regularly as new large language models (LLMs) become available
  to address these issues.
- Potential issues include duplicate results and likely simpler proofs that were either unavailable on Wikipedia or not extracted.

## To-do list

The main planned improvements are:

1. Identify the dependency links between results and use them recursively to determine
   the “absolute level” of a proof (including, recursively, the levels needed to understand the proofs of invoked results, rather than only their application) and reveal hidden ways in which a mathematical field enters the proof.
2. Gradually extend the database through suitable additional extraction runs from Wikipedia
   or by using other online resources, such as [ProofWiki](https://proofwiki.org/).
3. Introduce more Noteworthiness categories, for example for results whose statements contain
   concepts from several mathematical fields or whose proofs
   appear in the book [Proofs from THE BOOK](https://www.amazon.de/-/en/Proofs-BOOK-Martin-Aigner/dp/3540404600) by Martin Aigner and Günter M. Ziegler.
4. Incorporate suitable formalizations using a proof assistant such as [Felix](https://github.com/felixprover/felix) (also known as Naproche-ZF), which emphasizes readability.
