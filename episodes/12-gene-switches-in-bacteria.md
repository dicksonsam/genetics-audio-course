## Why cells control their genes

How does a cell decide which of its genes to use? That question is the subject of Part three, and it leads back to the question that opened the course. Every cell in your body carries the same genome, yet a neuron and a liver cell look different and do different work. Parts one and two explained what genes are, how they are read, and how they vary between people. None of that explains how one genome produces different cells. The explanation starts with gene regulation.

A gene that is being read, and whose product is being made, is said to be expressed. Gene regulation is the control of gene expression: which genes are expressed, when, and how strongly.

A cell does not express all of its genes at once. Making RNA and protein costs energy and raw material, so a cell that made every protein all the time would waste most of its effort. Many proteins are also useful only in certain conditions, and some would do harm at the wrong time. So cells switch genes on when the products are needed and off when they are not.

One of the first gene switches to be understood in detail was not in a human cell. It was in a bacterium that lives in the gut, called Escherichia coli, usually shortened to E. coli. A bacterium is a single cell with no nucleus and a small genome. E. coli has roughly four thousand genes on one circular chromosome. Gene regulation in bacteria is simpler than in our cells, and that is why it was worked out first. The core of the model described here was proposed in 1961. The principles it established apply to every living thing, including you.

This episode works through that one bacterial switch. It then draws out the general principles, and ends with what is different in human cells.

## The lac operon and its repressor

The switch controls how E. coli uses a sugar called lactose. Lactose is the main sugar in milk. A molecule of lactose is two smaller sugars joined together, glucose and galactose. E. coli can live on lactose, but only after splitting it into those two parts.

Using lactose takes two proteins. The first is a transporter, a protein in the cell membrane that brings lactose into the cell. The second is an enzyme called beta-galactosidase, which splits lactose into glucose and galactose.

Most of the time there is no lactose around, and a cell without lactose contains only a few molecules of each protein. Within minutes of lactose appearing, the cell is making beta-galactosidase about a thousand times faster. When the lactose runs out, production stops again. The question is how a single cell achieves that.

Start with the layout of the DNA. The gene for beta-galactosidase and the gene for the transporter sit next to each other on the chromosome. A third gene, whose role is minor, sits beside them. All three genes share one promoter. Recall from episode four that a promoter is the stretch of DNA where RNA polymerase attaches to begin transcription. RNA polymerase is the enzyme that copies a gene into RNA. In this case RNA polymerase starts at the one promoter and transcribes all three genes into a single long messenger RNA. Ribosomes then make the three proteins from that one mRNA.

A group of genes transcribed together from one promoter is called an operon. This one is the lac operon. The name lac is short for lactose. The advantage of an operon is that one switch controls several genes whose products are needed together.

Now the switch itself. Close to the operon is a separate gene that is always expressed at a low level. That gene encodes a protein called the lac repressor. A repressor is a protein that binds to DNA and blocks transcription of a gene. The lac repressor recognises one particular DNA sequence, about twenty base pairs long, and binds tightly to it. That sequence is called the operator. An operator is the stretch of DNA where a repressor binds.

In the lac operon, the operator overlaps the promoter. So when the repressor is bound to the operator, RNA polymerase cannot begin transcription. That is the off state. There is no lactose, the repressor is on the operator, and the operon is silent.

Now add lactose. Inside the cell, a small share of the lactose is converted into a closely related sugar called allolactose. Allolactose fits into a pocket on the repressor protein. When allolactose binds, the repressor changes shape. In the new shape, the repressor can no longer hold on to the operator, and the repressor comes off the DNA. RNA polymerase can now begin, and the operon is transcribed.

A small molecule that switches a gene on in this way is called an inducer. Allolactose is the inducer of the lac operon.

There is an apparent circularity here. Lactose has to enter the cell and be converted to allolactose before the operon switches on. Yet the transporter and beta-galactosidase, which do those two jobs, come from the operon. The answer is that the off state is not perfectly off. The repressor occasionally comes off the operator by chance, so every cell holds a few molecules of each protein. Those few are enough to bring in the first lactose and make the first allolactose.

The switch also reverses. When the lactose is used up, the allolactose goes too. The repressor returns to its original shape and binds the operator again. Bacterial mRNA lasts only a few minutes before it is broken down, so production of the proteins stops soon afterwards.

To restate the mechanism: a repressor sits on the operator and keeps the operon off, and an inducer made from lactose removes the repressor. Control by a protein that blocks transcription is called negative control.

## A second input: glucose

The repressor is only half of the switch. The lac operon also responds to a second sugar, glucose, through a second protein.

Glucose is the sugar E. coli uses most efficiently. If glucose and lactose are both available, E. coli uses the glucose first and leaves the lactose until the glucose is gone. So the operon needs to respond to two facts. Is lactose present? And is glucose absent?

The second input depends on a weakness in the lac promoter. RNA polymerase binds the lac promoter poorly. Even with the repressor gone, RNA polymerase starts transcription only occasionally unless something helps.

The help comes from a protein called the catabolite activator protein. An activator is a protein that binds to DNA and increases transcription of a gene. This activator binds a short DNA sequence right beside the promoter, on the side away from the genes. From there the activator touches RNA polymerase directly and helps RNA polymerase attach to the promoter. With the activator in place, transcription starts often. Control by a protein that helps transcription is called positive control.

The activator can bind DNA only when it is carrying a small molecule called cyclic AMP. Cyclic AMP is a signalling molecule made inside the cell, and the amount of cyclic AMP rises when glucose is scarce. So when glucose is plentiful, there is little cyclic AMP, the activator is not on the DNA, and the operon is transcribed weakly. When glucose runs out, cyclic AMP rises and binds the activator. The activator changes shape, binds its DNA site, and helps RNA polymerase begin.

Now combine the two inputs. If there is no lactose, the repressor is on the operator, and the operon is off whatever the glucose level. If lactose and glucose are both present, the repressor is off but the activator is absent, so there is only a trickle of transcription. If lactose is present and glucose is absent, the repressor is off and the activator is on, and the operon is transcribed at full rate.

Engineers call this arrangement a logical AND. The output is on only when both conditions are met: lactose present, and glucose absent. A stretch of DNA about a hundred base pairs long, with two proteins binding to it, combines two pieces of information into one decision.

One correction to this textbook account should be stated. Glucose also acts in a second way, by reducing the transport of lactose into the cell. Later work suggests that this second route accounts for much of the effect of glucose. The logic of the switch is the same either way.

## Principles that carry over

The lac operon matters less for what it says about lactose than for three principles, which hold in every organism.

The first principle is that proteins recognise short DNA sequences. The repressor and the activator each find one sequence of about twenty base pairs among the four and a half million base pairs of the E. coli genome. They do this without separating the two strands. The double helix has grooves running along its outside. The edges of the base pairs are exposed in those grooves, and each base pair shows a different pattern of chemical groups there. A DNA-binding protein has a surface that fits the pattern of its target sequence. The protein reads the sequence from the outside of the helix. Every gene switch in the rest of this course depends on proteins doing this.

The second principle is that control is mostly at the start of transcription. A cell could control a gene at many steps. Blocking the first step wastes nothing, because no RNA and no protein are made. Both the repressor and the activator work by deciding whether RNA polymerase begins.

The third principle is that small molecules change a protein's shape, and the shape decides whether the protein binds DNA. Allolactose makes the repressor let go of DNA. Cyclic AMP makes the activator bind DNA. In each case the small molecule binds at one place on the protein and alters another part of the protein. This is how information about conditions reaches the genes. Your cells do the same. Steroid hormones such as oestrogen and cortisol bind to receptor proteins inside the cell, and the receptor with its hormone then binds DNA and changes the transcription of genes.

One more point carries forward. The operator and the repressor are different kinds of thing. The operator is a DNA sequence, and it affects only the genes next to it on the same DNA molecule. The repressor is a protein. It is made elsewhere, moves freely through the cell, and acts wherever it finds its sequence. Gene regulation always has these two components: regulatory DNA sequences, and regulatory proteins that bind them.

## What is different in our cells

Human cells use all of these principles, but three things are different.

The first difference is that our cells have almost no operons. Nearly every human gene has its own promoter and produces its own mRNA. Genes that are needed together are often scattered across different chromosomes. They are coordinated because they respond to the same regulatory proteins, not because they share a promoter.

The second difference is the packaging of the DNA. In a bacterium, the DNA is fairly accessible to RNA polymerase. In our cells, the DNA is wrapped around proteins. The combination of DNA and its packaging proteins is called chromatin. The packaging makes much of the DNA hard for other proteins to reach. So many human genes are off unless something actively opens them up. The structure of chromatin is covered in Part five. For now, you need only the name, and the fact that packaging restricts access to DNA.

The third difference is the amount of regulatory DNA. The lac operon is controlled by about a hundred base pairs right next to its genes. The control sequences of a human gene can be spread over hundreds of thousands of base pairs, and some lie far from the gene. A human gene may also respond to dozens of regulatory proteins, where the lac operon responds to two. Episode ten noted that most hits from genome-wide association studies fall in noncoding DNA. Much of that noncoding DNA is this regulatory DNA.

There is also a difference in what the regulation is for. The lac switch follows current conditions. Take the lactose away and the operon soon shuts down. Our cells respond to current conditions too. But a liver cell must also remain a liver cell for years, and so must the cells it divides into. That requires gene expression states that last. How such lasting states are set up and remembered is what the rest of the course works towards.

## Recap

Cells regulate genes so that each product is made only when it is needed. In E. coli, the lac operon is a group of genes transcribed from one promoter, and it is kept off by a repressor protein bound to a DNA sequence called the operator. An inducer made from lactose changes the shape of the repressor and releases it from the DNA. A second protein, an activator that senses low glucose through cyclic AMP, helps RNA polymerase begin, so the operon is fully on only when lactose is present and glucose is absent. Three principles carry over to all cells: proteins recognise short DNA sequences, control is mostly at the start of transcription, and small molecules change the shape of proteins and so their binding to DNA. Human cells differ in having no operons, DNA packaged as chromatin, and far more regulatory DNA. The next episode covers how human genes are controlled, through transcription factors and through regulatory sequences called enhancers.
