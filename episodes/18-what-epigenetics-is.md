## The question, with Part three in hand

How does a cell remember what kind of cell it is when it divides? The course opened with a version of this question. A neuron and a liver cell carry the same genome, yet they differ in shape and in function. Part three gave part of the answer. This episode starts Part five, which gives the rest.

Cells differ because they express different sets of genes. Which genes a cell expresses depends on transcription factors, the proteins that bind short DNA sequences at promoters and enhancers. A cell state can also hold itself steady through feedback. A transcription factor that switches on its own gene keeps that gene on. Two transcription factors that repress each other leave only one of the two active.

Feedback of this kind already gives a cell some memory. When a cell divides, its transcription factors are shared between the two daughter cells. In each daughter cell, those transcription factors return to their binding sites and switch the same genes on again, including their own genes. So part of a cell's identity is carried through division by the transcription factors themselves.

Transcription factors cannot be the whole answer, for two reasons. The first reason is stability. A liver cell stays a liver cell for years and through many divisions, while the amounts of its transcription factors rise and fall. The genes that a liver cell does not use are hard to switch on, even when a transcription factor that could activate them is present. The second reason is more direct. A cell has two copies of most genes, one from each parent. In some cases one copy is active and the other copy is silent. Both copies sit in the same nucleus, and both are exposed to the same transcription factors. Episode twenty-one describes those cases. Proteins that move freely through the nucleus cannot explain a difference between two copies of the same gene. The difference has to be stored on the chromosome, at the gene itself.

Part five is about that stored information. The information is held on the chromosome in addition to the DNA sequence, and it can be copied when the cell divides. To see where it is held, you first need to know how DNA is packaged.

## Chromatin and the nucleosome

DNA in the nucleus is never bare. It is wrapped around proteins, and the combination of DNA and these proteins is called chromatin. This section describes chromatin, starting from its smallest unit.

The packaging proteins are called histones. Histones are small proteins that carry a positive electrical charge. DNA carries a negative charge, because of the phosphate groups in its backbone. So histones and DNA attract each other.

The basic unit of chromatin is the nucleosome. A nucleosome has a core made of eight histone proteins. There are four types of core histone, named H2A, H2B, H3 and H4, and the core contains two of each type. The DNA double helix is wound around this core a little under two times. That winding uses about one hundred and fifty base pairs of DNA. After it comes a short stretch of DNA that is not wound around histones, called linker DNA. Linker DNA runs to the next nucleosome, and the pattern repeats. Along a chromosome there is one nucleosome roughly every two hundred base pairs, which makes tens of millions of nucleosomes in a human cell.

One more feature of histones matters for what follows. Each histone protein has an end that does not fold into the core. This end projects out from the nucleosome as a flexible strand, and it is called a histone tail. Histone tails are exposed, so enzymes can reach them and attach small chemical groups to them.

Nucleosomes do two jobs. The first job is packing. Each cell holds about two metres of DNA, and the nucleus is typically five to ten micrometres across, which is a hundredth of a millimetre at most. Winding DNA around histones is the first level of the folding that makes the DNA fit. The second job is control. DNA that is wound on a nucleosome is partly hidden, because one face of the helix lies against the histones. A transcription factor has to reach its binding motif, the short sequence it recognises. Most transcription factors bind poorly, or not at all, when the motif is wrapped in a nucleosome. So the positions of nucleosomes, and how tightly they are packed together, help to decide which parts of the genome can be read.

Chromatin is not packed equally everywhere, and there are two broad states. Euchromatin is loosely packed chromatin, and most active genes are in euchromatin. Heterochromatin is densely packed chromatin, and most of the DNA in heterochromatin is silent. Some heterochromatin is the same in every cell type. An example is the repeated sequence around the centromere, the region where sister chromatids are joined. Other heterochromatin differs between cell types. It covers genes that this cell type does not use but another cell type does.

At active promoters and active enhancers, nucleosomes have been moved aside or removed. That leaves a short stretch of exposed DNA. Episode thirteen called these stretches open chromatin, and the DNA in them is described as accessible. In any one cell type, only a small fraction of the genome is open in this sense. The method called ATAC-seq, from episode sixteen, uses an enzyme that cuts DNA only where the DNA is exposed, so it produces a map of the open sites. The map differs between cell types: a liver cell and a neuron have different sets of open enhancers.

Accessibility decides which transcription factors can bind. The same transcription factor, placed in two different cell types, will bind different sites, because different sites are open. A gene whose promoter and enhancers lie in closed chromatin does not respond, even if a transcription factor that could activate it is present. Pioneer factors, from episode thirteen, are the exception. Pioneer factors can bind their motifs on DNA that is wound on nucleosomes, and they can start the opening of a closed region.

So the state of chromatin is a result of past gene regulation, and it limits future gene regulation. A record of the past that affects the future is what a memory needs.

## What the word means

With chromatin described, the word epigenetics can be defined. Epigenetics is the study of changes in gene function that persist through cell division without a change in DNA sequence.

The definition has three parts. A change in gene function means that a gene is more active or less active than before. Persisting through cell division means that the daughter cells inherit the state after the signal that caused the change has gone. No change in DNA sequence means that the bases are the same as before. An epigenetic change is not a mutation, and in principle it can be reversed.

The prefix epi means upon or in addition to. Conrad Waddington, whose landscape appeared in episode fourteen, introduced the word in the nineteen forties. Waddington used it more broadly, for the whole process by which genes produce a body during development. The narrower meaning, based on cell division, came later.

You will also meet a looser use of the word. Many scientists now call any chemical mark on DNA or on histones an epigenetic mark, whether or not the mark is copied through cell division. Adult neurons do not divide, yet research papers describe epigenetic changes in neurons. The full set of such marks in a cell is called the epigenome. This course uses the term epigenetic mark in the loose sense, as the field does. But for each mark it asks the stricter question. Is this mark copied when the cell divides, and if so, how? Only a mark that is copied can serve as memory.

## Three layers, and the proteins that work on them

Epigenetic information is usually described as three layers. This section names the layers and then the proteins that handle them.

The first layer is DNA methylation. A small chemical group called a methyl group is attached directly to the base cytosine in the DNA. The methyl group does not change which base pairs with which, so the sequence is unchanged.

The second layer is histone modification. Chemical groups are attached to the histone tails that project from each nucleosome.

The third layer is higher-order chromatin structure. This means how the string of nucleosomes is folded, how tightly it is compacted, and where it sits in the nucleus. The loops and domains from episode thirteen belong here. Long noncoding RNAs, from episode fifteen, also contribute to this layer. Some long noncoding RNAs stay on the chromosome and help bring silencing proteins to a region. Episode twenty-one describes the best-known example. The three layers influence each other.

Three terms describe the proteins that work on these marks. A writer is an enzyme that adds a mark. An eraser is an enzyme that removes a mark. A reader is a protein that recognises one specific mark and binds to it. Most marks do little by themselves. The effect on a gene comes mainly from the readers and from the other proteins that the readers bring. Some of those proteins compact the chromatin, and others help transcription to start.

Two points about this system matter for the rest of Part five. The first point is that most writers and erasers cannot recognise a DNA sequence. They have to be brought to the right place. Usually a transcription factor brings them. Sometimes a noncoding RNA or an existing mark does. So epigenetic marks do not replace the transcription factors of Part three. Transcription factors decide where the marks go in the first place. The marks can then hold that decision after the transcription factor has gone.

The second point is about how a mark can last through cell division. Suppose a reader that binds a certain mark also carries the writer for the same mark. Then chromatin that has the mark will tend to mark its neighbours, and to renew its own mark when the mark is lost. When DNA replicates, the marks are spread between two copies of the chromosome. A complex that both reads and writes can then fill in the missing marks. This pairing of a reader with a writer is the general principle behind epigenetic memory. The next episode shows the principle working for DNA methylation, where it is well understood. The episode after that covers histone marks, where less is certain.

Now return to Waddington's landscape. Episode fourteen described it as a ball on a sloping surface with branching valleys. The ball stands for a cell, and each valley is a path to one cell type. Episode fourteen explained the valleys by feedback between transcription factors. Epigenetic marks add to that explanation. As a cell differentiates, the genes for other cell types acquire closed chromatin and silencing marks. In the terms of the picture, the ridges between the valleys get higher, so the cell is less likely to cross into another valley. The picture has limits. The surface is not a physical object. It is a summary of how the whole regulatory system behaves, and it does not say which molecules do the work. Cells can also be moved back up the slope, with difficulty, which is the subject of Part six.

## What epigenetics is not

The word epigenetics is often used loosely in public discussion, so here are five limits on what it means.

First, epigenetics is not a change to the DNA sequence. A mutation changes the sequence and is copied by DNA replication. An epigenetic mark is a separate layer. It is copied by different machinery, and it can be removed.

Second, epigenetics is not independent of the genome. Writers, readers and erasers are proteins, and genes encode them. Where the marks are placed depends on transcription factors and on the DNA sequence. Epigenetics is part of how a genome regulates itself.

Third, not every change in gene expression is epigenetic. A gene may switch on for an hour in response to a hormone and switch off when the hormone has gone. That is ordinary gene regulation. The strict sense covers only states that persist after the signal has gone.

Fourth, a mark found at a gene is not necessarily the cause of that gene's activity. Some marks are laid down as a result of transcription. Finding that a mark and gene activity go together does not show which came first.

Fifth, epigenetics is mainly about cells within one body, not about parents and children. The memory in the definition is memory through the cell divisions that build and maintain a body. Whether marks pass from a parent to a child is a separate and harder question, and episode twenty-two deals with it.

## Recap

Transcription factors and feedback explain much of cell identity, but some memory has to be stored on the chromosome itself. DNA is packaged as chromatin, whose unit is the nucleosome: DNA wound around eight histone proteins, with histone tails projecting outward. Chromatin can be open or closed, and accessibility decides which transcription factors can bind. Epigenetics, strictly defined, is the study of changes in gene function that persist through cell division without a change in DNA sequence. The three layers are DNA methylation, histone modifications, and higher-order chromatin structure. Writers add marks, erasers remove them, readers bind them, and a reader paired with a writer is the general way a mark can be copied. The next episode covers DNA methylation and shows step by step how a methylation pattern is copied when DNA replicates.
