Episode twenty-four showed that cell identity is held in the epigenome and can be forced back to an earlier state. That raises an obvious question about ageing. If the epigenome can be reset, and if ageing involves changes to the epigenome, does resetting the epigenome reset ageing?

Before that question can be asked properly, two things have to be in place: what actually changes in the epigenome as a body gets older, and how the measuring instrument everybody now uses, the epigenetic clock, works. This episode covers both, then the hypothesis that ties them together and the criticisms of it.

## What changes with age

Four kinds of change are reasonably well established, mostly from studies of human blood and of mouse tissues.

The first is drift in DNA methylation, the methyl group on cytosine from episode nineteen. The drift goes in two directions at once. Across the bulk of the genome, especially the repeat-rich regions packed into heterochromatin, methylation is slowly lost. At the same time, methylation is gained at specific CpG islands, the clusters of CpG sites sitting at gene promoters which are normally kept clear of methylation. The promoters that gain methylation are not random. They are enriched for developmental control genes, the ones held off by Polycomb and carrying the H3K27me3 mark from episode twenty. So methylation is lost where it was abundant and gained where it was absent.

The second change is loss of heterochromatin. Older cells have less tightly packed chromatin, less of the H3K9me3 mark that defines constitutive heterochromatin, and in some studies fewer histone proteins overall. This is clearest in the premature ageing syndromes, where disruption of the structures that anchor heterochromatin to the edge of the nucleus is the primary defect. One consequence reported in aged mouse tissues and in cultured cells is that transposons, the mobile elements silenced in episode twenty-one, become partly active again. The evidence for that in ageing human tissue is thinner than in mice.

The third change is that gene expression becomes noisier. Single-cell measurements show that cells of the same type in an old animal differ from each other more than cells of the same type in a young animal. Averaged over a whole tissue that difference can be invisible. Cell by cell it is there.

The fourth is divergence between individuals who started the same. Identical twins, as episode twenty-two described, have nearly identical methylation patterns as children and measurably different ones in later life.

One warning applies to all human work here, and it is the warning from episode twenty-two. Most of these measurements come from blood, and the mixture of cell types in blood changes with age. A methylation change that looks like ageing inside a cell can instead be a change in which cells are in the sample. Careful studies correct for the cell mixture, and not all studies do.

## What an epigenetic clock is

Now the instrument. An epigenetic clock is a statistical model. It is not a mechanism, and it is not a measurement of a substance. Understanding what kind of object it is prevents most of the confusion in this area.

Start with the data. A standard array measures, at each of several hundred thousand CpG sites in the genome, what fraction of the DNA molecules in the sample carry a methyl group at that site. Collect such measurements from a few thousand people whose ages you know, and you have a table: hundreds of thousands of numbers per person, plus one known age per person.

Now fit a model. The method used is a penalised regression, which means a procedure that finds a weighted sum of some of the inputs that best predicts the output, while being charged a penalty for every input it uses. The penalty forces it to be sparse. Out of hundreds of thousands of candidate sites it keeps a few dozen or a few hundred, each with a weight. To estimate someone's age you measure methylation at those sites, multiply each value by its weight and add them up. The output is a number in years.

In 2013 Steve Horvath published the best known of these, trained on thousands of samples from many different tissues, using about three hundred and fifty CpG sites. The same year Gregory Hannum published one trained on blood. They predict chronological age to within a few years, which is better than any other molecular measurement of age.

Two points about this construction are essential. First, the sites were chosen because they predict age, not because anyone showed they do anything. A site that drifts reliably with age earns a place in the model whether it affects a gene or not. Second, a model can only be as good as the quantity it was trained to predict. Train on chronological age and you reward the model for predicting the calendar, so a perfect model would tell you nothing you did not already know.

That second point drove the next generation of clocks. If you want a measure of health rather than of the calendar, train on something else. One clock published in 2018 was trained on a composite of clinical measurements rather than on age alone. A clock published in 2019 was built to predict time to death. A clock published in 2022, built from a New Zealand birth cohort followed from childhood with repeated physical examinations, was trained on each person's measured rate of decline, and so estimates a pace of ageing rather than an age. Clocks have also been built for other mammals, including one that works across many species using CpG sites conserved between them, which suggests that whatever drives the drift is shared across mammals.

The quantity usually reported is not the clock output itself but the difference between the clock output and the person's actual age. A positive difference is called epigenetic age acceleration. Across large populations, people with higher age acceleration have somewhat higher rates of death and of several age-related diseases. That association is replicated in many cohorts and is one of the stronger findings in the field. The association is strongest for the clocks trained on mortality and weaker for the clocks trained on chronological age.

## What the clocks do not tell you

The limits are as important as the result, and they divide into technical and conceptual.

Technically, these measurements are noisier than their output implies. Run the same sample twice and some clocks return answers differing by a year or more. Different laboratories and different array batches shift results, and clocks trained on one tissue often do badly on another. The cell-mixture problem from earlier in this episode also applies directly. A clock run on blood is partly reading which cells are present.

Conceptually, three things do not follow from a clock reading. It does not follow that the methylation changes the clock measures cause anything, because a correlation that predicts age is not a mechanism, and nobody has shown that altering the particular sites in a clock changes how an animal ages. It does not follow that two clocks measure the same thing, because clocks trained to predict different quantities agree with each other only moderately. And it does not follow that an intervention which moves a clock has improved health, because a prediction model can be fooled by an input it was never trained to handle.

That last point is why consumer tests selling a biological age should be read with care. As of 2026 these tests are not validated for telling an individual person anything actionable. The population-level associations are real, but the individual number carries uncertainty of several years that is rarely reported alongside it.

One result from the clocks is worth stating on its own, because it connects this episode to the last one. When adult cells are reprogrammed to induced pluripotent stem cells, their epigenetic age falls to near zero. Whatever the clocks measure, reprogramming resets it. This is consistent with the finding from episode twenty-three that epigenetic age reaches a minimum early in the embryo.

## What the clocks might be measuring

There are three serious candidates, and the honest answer is that this is not settled.

The first candidate is a programme. The sites that drift are enriched near the developmental genes controlled by Polycomb, which is the machinery that maintains decisions made in the embryo. On this view, the drift is the continued running of a developmental process that has no stopping point. The same maintenance systems that build and hold cell identity keep adjusting after they are no longer needed, and the clock reads that continued adjustment.

The second candidate is accumulated damage. Every round of DNA replication gives DNMT1 a chance to copy the methylation pattern imperfectly. Every repaired break, every inflammatory episode, every stress response leaves chromatin somewhat rearranged. On this view the clock counts past disturbances, and the sites in it are simply the ones that change most reliably.

The third candidate is cell division history. Some sites accumulate methylation changes roughly in proportion to how many times a cell has divided. For a tissue maintained by stem cells, that would make the clock partly a record of turnover rather than of time.

These are not exclusive. Damage can drive drift in a programme, and a programme can determine which damage persists.

## The information theory of ageing

One hypothesis takes the strong position. It is called the information theory of ageing, and it was argued most prominently by David Sinclair and colleagues in a review published in 2023. It holds that the primary cause of ageing is the loss of epigenetic information. The DNA sequence, on this account, stays largely usable. What degrades is the cell's record of which genes it should be expressing. Cells drift from their proper identity, tissues work less well, and the visible signs of ageing follow.

Three kinds of evidence are offered. The first is reprogramming itself. An old cell can be reset to a young-looking state without changing its DNA sequence, which the hypothesis reads as proof that the youthful information was still recoverable, and therefore that its loss rather than sequence damage was the problem. The second is the drift described earlier in this episode, and the clocks that track it across tissues and species. The third is a mouse experiment from the same laboratory, published in 2023, in which repeated DNA double-strand breaks were made at sites that do not affect genes and were repaired without changing the sequence. Those mice showed accelerated clock readings and several features of ageing, offered as evidence that disturbing chromatin alone is enough to drive ageing.

The criticisms are substantial and should be given equal weight. The mouse experiment is from one laboratory and has not been independently replicated. Its system involves continuously expressing a nuclease and other engineered proteins, and making many breaks, so critics argue that the mice are stressed and damaged in ways that could cause the ageing features directly, and that structural changes to chromosomes cannot be fully excluded. More generally, the fact that reprogramming restores function does not establish that lost information caused the decline, because an intervention can act downstream of whatever the cause was. There is also a logical tension. If the information can be recovered, it was not destroyed, which makes the word information a strange choice. And the premise that sequence stays intact has weakened, because single-cell sequencing of aged human tissues finds thousands of mutations per cell and large clones of cells carrying driver mutations.

Set against this hypothesis are the other explanations, which most of the field treats as a list rather than a contest. Ageing has been described in terms of a dozen or so processes: genome instability and mutation, shortening telomeres, epigenetic change, failure of protein folding and disposal, disrupted nutrient sensing, mitochondrial decline, accumulation of senescent cells, exhaustion of stem cells, and chronic inflammation. Epigenetic change is one entry on that list, and the arguments are about which entries are upstream of which.

Underneath all of these sits the evolutionary account, which answers a different question. Natural selection acts weakly on what happens late in life, because fewer individuals survive to be affected. So variants that cause harm only in old age are poorly weeded out, and variants that help early while costing later can be positively favoured. On this account ageing is not a programme with a reset switch but the accumulated consequence of weak selection late in life. That does not rule out an epigenetic contribution, and it does set expectations. A single intervention should not be expected to reverse everything.

## Recap

The epigenome changes with age in several ways: methylation is lost across bulk heterochromatin and gained at the promoters of developmental genes, heterochromatin becomes less tightly packed, gene expression becomes noisier cell by cell, and individuals who started identical diverge. An epigenetic clock is a statistical model trained to predict age, or mortality, or rate of decline, from methylation values at a selected set of CpG sites, and those sites were chosen for predicting that quantity rather than for doing anything. Clock readings above a person's real age are associated with higher mortality across populations, but the clocks are noisy, partly reflect the mixture of cells in the sample, and do not establish cause. What they measure could be a continuing developmental programme, accumulated damage, cell division history, or some combination. Reprogramming to induced pluripotent stem cells resets the clocks to near zero. The information theory of ageing claims that loss of epigenetic information is the primary cause of ageing, but its central mouse experiment comes from one laboratory and is disputed, and epigenetic change remains one of a dozen proposed processes. The next episode takes up the attempt to use partial reprogramming as an intervention, and what has and has not been shown.
