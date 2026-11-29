## Acetylation of histone tails

How do chemical marks on histones help to keep a gene on or off, and are those marks copied when a cell divides? The last episode covered DNA methylation, which has a dedicated copying enzyme. This episode covers the second layer of epigenetic information, the marks on histones. There are more of these marks, they change faster, and how they are inherited is less certain.

Recall the nucleosome from episode eighteen. DNA is wound around a core of eight histone proteins, and a flexible tail projects from each histone. The tails contain many copies of the amino acid lysine. The side chain of lysine ends in a group that carries a positive charge. DNA is negatively charged. So the tails are attracted to DNA, both the DNA of their own nucleosome and the DNA of neighbouring nucleosomes. That attraction helps to hold chromatin in a compact state.

The first mark is acetylation. An acetyl group is a small chemical group containing two carbon atoms. When an acetyl group is attached to a lysine, the positive charge on that lysine is cancelled. The tail then holds DNA less strongly, and the chromatin becomes more open.

The writers of this mark are called histone acetyltransferases. Episode thirteen described co-activators, the proteins that activating transcription factors bring to an enhancer or a promoter. Some co-activators are enzymes that alter chromatin, and many of those enzymes are histone acetyltransferases. So when a transcription factor binds and brings a co-activator, one result is that the nearby histones are acetylated. The erasers are called histone deacetylases. Repressors bring histone deacetylases to genes that are being switched off. So do the readers of DNA methylation, such as MeCP2 from the last episode.

Acetylation also has readers. A protein module called a bromodomain binds acetylated lysine. Bromodomains are found in many proteins that promote transcription. So acetylation works in two ways. It loosens chromatin directly by cancelling charge, and it attracts bromodomain proteins that help transcription.

Acetyl groups are added and removed quickly, often within minutes. So acetylation reflects current activity at a gene. By itself it is too short-lived to be a long-term memory.

## Histone methylation and how marks are named

The second kind of mark is methylation, and this section also explains how histone marks are named. A methyl group is the same small group that the last episode described on cytosine. Here it is attached to a lysine in a histone tail, by a different set of enzymes.

Histone methylation differs from acetylation in two ways. A methyl group does not cancel the charge on lysine, so it does not loosen chromatin directly. And one lysine can carry one, two or three methyl groups. The effect of histone methylation depends on which lysine is methylated and on which readers bind there. Some methylated lysines go with active genes, and others go with silent genes.

Because position matters, each mark has a compact name. Take the mark written H3K27me3. H3 is the histone. K is the one-letter code for lysine. Twenty-seven is the position of that lysine, counting amino acids from the start of the protein, which is the free end of the tail. And me3 means three methyl groups. In the same way, the letters ac mean an acetyl group, so H3K27ac is an acetyl group on that same lysine.

The writers are histone methyltransferases, and each one is specific for particular lysines. The erasers are histone demethylases. The first histone demethylase was found in 2004. Before then, many researchers thought histone methylation was permanent. The readers are proteins with domains that fit a particular methylated lysine. One such domain, the chromodomain, appears again later in this episode.

These marks are mapped with ChIP-seq, the method from episode sixteen. An antibody pulls out the chromatin that carries one mark, and the attached DNA is sequenced. From such maps, four patterns are worth knowing. Each pattern identifies one state of chromatin.

The first pattern is H3K4me3, three methyl groups on lysine four of histone H3. This mark is found at the promoters of active genes.

The second pattern marks enhancers. Enhancers carry H3K4me1, a single methyl group on lysine four. When the enhancer is active, its nucleosomes also carry H3K27ac.

The third pattern is H3K27me3. This mark covers genes that are silenced by a system called Polycomb, described in the next section. These genes are silent in this cell type but may be active in another.

The fourth pattern is H3K9me3, three methyl groups on lysine nine. This mark is found on constitutive heterochromatin, which means chromatin that is compact and silent in essentially every cell type. Constitutive heterochromatin covers the repeated sequences around centromeres and many transposons.

H3K9me3 shows clearly how a silent state spreads. Its reader is a protein called HP1, short for heterochromatin protein one. HP1 binds H3K9me3 through a chromodomain. HP1 molecules also bind each other, which pulls nucleosomes together. And HP1 binds the enzyme that writes H3K9me3. So a marked nucleosome attracts HP1, HP1 brings the writer, and the writer marks the next nucleosome. This is the reader and writer pairing from episode eighteen. Heterochromatin spreads along the chromosome in this way until it reaches a boundary.

One caution applies to all four patterns. They are correlations between a mark and a state. For several marks of active genes, it is still debated how much the mark helps to cause transcription and how much it results from transcription.

## Polycomb, Trithorax and bivalent domains

Now to the best-studied case of histone marks holding a developmental decision. Episode fourteen described the Hox genes, which give cells their position along the axis from head to tail. Each Hox gene is on in some regions of the body and off in others. In the early embryo that pattern is set by transcription factors that are present only briefly. Those transcription factors then disappear, yet the pattern holds for the rest of life.

Two groups of proteins hold the pattern, and both were discovered in fruit flies. Polycomb group proteins keep silent genes silent. Trithorax group proteins keep active genes active. In a fly with a defective Polycomb gene, Hox genes switch on in the wrong regions, and body parts develop in the wrong places. Mammals have the same two systems, and they control thousands of developmental genes, not only Hox genes.

Polycomb proteins work in two main complexes. The first is called Polycomb repressive complex two, shortened to PRC2. PRC2 contains the writer of H3K27me3, an enzyme called EZH2. PRC2 also contains a reader of H3K27me3. When that reader binds an existing mark, EZH2 becomes more active. So PRC2 is a reader and a writer in one complex, and it tends to extend and renew the mark. The second complex, PRC1, binds H3K27me3 through a chromodomain. PRC1 compacts the chromatin and adds a further repressive mark.

Trithorax group proteins oppose Polycomb. They include the writers of H3K4 methylation. Their action, along with acetylation, makes it harder for PRC2 to work. One reason is that lysine twenty-seven cannot carry an acetyl group and methyl groups at the same time.

In 2006, researchers found that many developmental genes in embryonic stem cells carry both H3K4me3 and H3K27me3 at their promoters. A region with both the active mark and the repressive mark is called a bivalent domain. Genes in bivalent domains are silent or nearly silent. When the cell differentiates, most bivalent domains resolve. A gene that the new cell type needs loses H3K27me3 and switches on. A gene that is not needed loses H3K4me3 and stays off. The usual interpretation is that bivalent genes are held ready to go either way. Whether bivalency really speeds up later activation is debated. Another proposal is that bivalency protects these promoters from DNA methylation.

Marks do not move nucleosomes. That job belongs to chromatin remodellers. A chromatin remodeller is a large protein complex that uses the cell's energy carrier, ATP, to slide nucleosomes along DNA or to remove them. Transcription factors recruit remodellers, and some remodellers contain bromodomains, so acetylation recruits them too. This is how an enhancer opens. A pioneer factor binds, a remodeller is recruited, the nucleosomes are cleared, and other transcription factors can then bind. One of the main remodellers in mammals is called the BAF complex, and roughly a fifth of human cancers carry a mutation in one of its parts.

## How histone states pass through replication

Now the central question. When DNA replicates, what happens to the histone marks? Follow one silent region through replication, in four steps.

Step one. The replication machinery arrives and unwinds the DNA. The nucleosomes in its path have to come off.

Step two. The old histones are not discarded. The old H3 and H4 histones, with their marks, are handed back onto the DNA just behind the replication machinery. These old histones are divided roughly equally between the two daughter helices. In silent regions, at least, they land close to where they started.

Step three. Each daughter helix now has only half the histones it needs. The gaps are filled with newly made histones, which do not carry the old marks.

Step four. Each daughter helix now has old marked nucleosomes mixed with new unmarked ones. A complex that reads and writes can then restore the mark. PRC2 binds H3K27me3 on an old nucleosome and methylates the new nucleosomes next to it. HP1 and its partner enzyme do the same for H3K9me3. This restoration is slow. It takes hours, and it may not be complete until after the cell has divided.

That is the current model, and the evidence for it is best for these two repressive marks. But the inheritance of histone marks is less well understood than the maintenance of DNA methylation. There are three reasons.

The first reason is precision. With DNA methylation, the old strand is a template, base by base, and a specific protein recognises the half-methylated site. Histones have no such template. Old histones land only roughly in place, and the mark is copied to neighbours, not to an exact position. So the mark on a single nucleosome cannot be inherited reliably. Only a broad domain covering many nucleosomes can be.

The second reason is that the model may not apply to active marks. Acetyl groups turn over within minutes. Marks of active genes are probably put back after each replication by transcription factors and by transcription itself. So the memory of an active state may depend mostly on transcription factors, as Part three described.

The third reason is that the marks may not be enough alone. In 2017, experiments in fruit flies removed the DNA sequence that recruits Polycomb to a silenced gene. The marked histones were still passed on to daughter cells. But the mark was diluted at each division, and silencing was lost after a few divisions. In that case the mark was inherited, but it could not sustain itself without the DNA sequence that kept recruiting the writer.

In summary, histone-based memory in animals seems to depend on three things working together: recycled old histones, complexes that read and write, and DNA sequences and transcription factors that keep recruiting those complexes. How much each contributes is an active research question as of 2026.

## Cross-talk with DNA methylation, and drugs

The histone layer and the DNA methylation layer influence each other. Two connections are well established.

The first connection protects active promoters. The last episode said that DNMT3A and DNMT3B, the enzymes that set new DNA methylation, are guided by histones. These enzymes bind the tail of histone H3, but only when lysine four carries no methyl group. H3K4me3 therefore keeps them away. That is one reason why CpG islands at promoters stay unmethylated.

The second connection reinforces silencing. Readers of methylated DNA bring histone deacetylases and writers of H3K9 methylation. In the other direction, UHRF1, the protein that directs DNMT1 to newly replicated DNA, also binds H3K9me3. So heterochromatin and DNA methylation support each other. A gene that is silenced for the long term typically loses its acetyl groups, gains H3K9 methylation, and finally gains DNA methylation. To reactivate such a gene, a cell has to reverse several layers, which is one reason why reprogramming a cell, the subject of Part six, is slow and inefficient.

Several drugs target these enzymes, mostly for cancer. Inhibitors of histone deacetylases came first, and one called vorinostat was approved in 2006 for a lymphoma of the skin. An inhibitor of EZH2 called tazemetostat was approved in the United States in 2020. It was aimed at tumours that depend on EZH2, including lymphomas with mutations that make EZH2 overactive. In March 2026 its manufacturer withdrew it from sale, after a trial found new blood cancers in some of the patients taking it. Drugs that block bromodomains have been tested in trials for more than a decade. Side effects have limited them, and as of 2026 none has been approved. Like the demethylating drugs in the last episode, these drugs act across the whole genome and not at chosen genes.

## Recap

Acetylation of lysines in histone tails cancels positive charge, opens chromatin, and attracts bromodomain proteins. Histone methylation works through readers, and its meaning depends on the lysine: H3K4me3 marks active promoters, H3K27me3 marks Polycomb repression, and H3K9me3 marks constitutive heterochromatin. Polycomb and Trithorax proteins hold developmental genes such as the Hox genes off or on after the original signals have gone. During replication, old histones are shared between the daughter helices and reading and writing complexes restore the repressive marks, but this inheritance is less precise and less well understood than the copying of DNA methylation. Histone marks and DNA methylation reinforce each other, which makes long-term silencing stable. The next episode shows these mechanisms at work in three cases: X-chromosome inactivation, genomic imprinting, and the silencing of transposons.
