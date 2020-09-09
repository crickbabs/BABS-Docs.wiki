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
I can advise Harshil on how to pull out any of:

__another example__
