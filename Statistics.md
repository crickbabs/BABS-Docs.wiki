# Statistics

## Explanations

Some standard pieces of text that we can re-use to describe certain
approaches that we take or avoid. They should be generic, if you
replace the bold text with something specific

### PCA

We recommend against people trying to interpret principal components
(PC) as real things (it even gets its own name "fallacy of
reification" ). 

The reason it’s something I try to catch is, particularly when we’ve
hunted for a PC that reflects a particular characteristic, the PC can
entangle multiple biological signals (and also, your true signal could
be shared amongst several PCs, not just one).  It’s much better to go
for an actual test that is designed to find genes that support that
characteristic being of interest (here, __an example__ )

Going via PC has the additional problem (on top of no guarantee of
faithfully representing your question of interest) that it bakes in an
empirical estimate of e.g. the “__Treated__”-ness of your treated samples.  One
of your samples will be the ‘most __treated__ sample’, and another will be
the “most __WT__ sample”, and the top loading genes will be more driven by
those extremes than by the averages: this is not necessarily a bad
thing if this spectrum had been validated or been known before, but
implicitly estimating and building it into the gene-selection process
is dodgy.

Good news is that there are valid statistical tests that can pull out
genes supporting the hypothesised differences.  Subtly different, but
we can advise on how to pull out any of:

__another example__


### Zero Counts in bulk RNASeq

I don't think there should be an issue with the 'dropouts' from a
statistical point of view, I'd strongly suspect that they're just
vanishingly rare transcripts in those samples - I've never been
entirely convinced that even in single cell there's a distinct
'dropout' mechanism that's censoring the data.

The DESeq2 paradigm will handle it anyway: one might think it will
make the variance artificially small having one experimental group
have all it's sample report the same count, but the dispersion
regularisation mechanism in DESeq will adjust such pathologically
small variances back to a transcript-wide trend (so it will have
standard errors broadened to reflect those of other genes of similar
overall expression levels).  Also, as there is always another
experimental group involved in the comparison, and the samples in that
are presumably a little more variable, they will increase that gene's
variance to a more realistic level.

It's wise to look at the `baseMean` column of results to give some
sense of whether a gene might be hard to validate due to its being a
low-intensity artefact; `lfcShrink` can also help with this, in cases
where low-intensity genes dominate the rank-by-foldchange lists. 


### Covariates

We generally model expression as being dependent upon other factors
under experimental control, so that the purpose of testing is to find
genes whose expression would change if we were to change the
underlying experimental factor. There is usually, for a specific
sub-question at least, a primary factor of interest and then we have
the question of what to do with the other _covariates_. This is a
discussion on the various options.

#### Causal Considerations

We usually write e.g. `~ Treatment` as our model.  This has an
implicit `expression` on the right hand side. Causally this might be
shown by `Treatment ⟶ expression` meaning if we were to manipulate the
Treatment, then expression would change. If we introduce another
variable `X` we have to decide if it is connected to any or all of those
terms, and in which directions.

If it's not connected to anything, we ignore it from our models - it
is irrelevant.

If it is just connected to `Treatment` then again we ignore it, though
we may wonder why we're not testing `~X`

If it is just connected to `expression`, 


