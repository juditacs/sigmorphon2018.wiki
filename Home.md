# Things I should have done differently

## Choose languages for hyperparam search less randomly

I chose Breton, Latin and Lithuanian because they were in the mid-range accuracy wise in the initial experiments, suggesting there is room for improvement and that they are not completely hopeless. They also all use the Latin scripts, making manual (superficial) data analysis much easier.

Why not Hungarian? The Hungarian dataset contained about 10% errors due to the Wiktionary parser misaligning lines from nominal inflection tables. Basically all nominal cases were offset by one and received incorrect labels.

I computed general stats for all languages *after* the submission deadline and it turned out that Breton not only has very short input sequences and a small alphabet, it only has 44 lemma types thus the dataset is not especially diverse. This is not the case for Latin and Lithuanian. **I should have performed this analysis before choosing the languages.**

The choice of language families is not very diverse either, this could have easily been remedied.