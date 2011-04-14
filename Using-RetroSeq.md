RetroSeq is a tool for discovery and genotyping of transposable element variants (TEVs) from short read alignments aligned to a reference genome. It is aimed at calling TEVs that are not present in the reference genome but present in the sample that has been sequenced (Ref-). If you want to call the absence of elements in the sample you've sequenced, then you should use a structural variation deletion caller such as Breakdancer ([[http://www.nature.com/nmeth/journal/v6/n9/abs/nmeth.1363.html]]).

RetroSeq has 2 primary modes of opeation
1. Discovery
1. Genotyping

## Discovery
In discovery mode, the goal is to find novel TEVs that are not already known.

## Genotyping
In genotyping mode, the goal is to take a set of known TEVs and determine if they are also present in the sample sequenced.