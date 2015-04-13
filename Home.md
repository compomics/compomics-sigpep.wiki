# Overview

 * [Peptide signature transition set calculation (1)](#peptide-signature-transition-set-calculation-1)
 * [Peptide signature transition set calculation (1)](#peptide-signature-transition-set-calculation-2)
 * [SigPep web application interface](#sigpep-web-application-interface)
 * [SigPep web application performance](#sigpep-web-application-performance)
 * [SigPep web graph reports (1)](#sigpep-web-graph-reports-1)
 * [SigPep web graph reports (2)](#sigpep-web-graph-reports-1)
 * [Form options](#form-options)

----

# Peptide signature transition set calculation (1)
The image below shows shows how sigpep calculates target peptides and background peptides. 

![](https://github.com/compomics/compomics-sigpep/wiki/images/ms_fig1_a.png)

[Go to top of page](#overview)

----

# Peptide signature transition set calculation (2)
Once the background and target calculations are established, it is straightforward to define unique peptide signature transition sets.

![](https://github.com/compomics/compomics-sigpep/wiki/images/ms_fig1_b.png)

[Go to top of page](#overview)

----

# SigPep web application interface
Via the tabs in the top-left side, the user can choose which *peptide* or *protein* needs to be targeted.
Next, the corresponding form must be completed by providing the information required to simulate the isobaric peptide background.(See [form options](#form_options) for details on the form.) Once the form is filled out, a new Sigpep task can be started. When the task completes, a new results table appears at the bottom of the screen, providing download links to retrieve all associated transitions, a graphical display of the targeted peptide and the isobaric peptide background, or an MS/MS ranked ion intensity prediction using PepNovo. Finally, the preferred transitions can be added to an export set that can be downloaded in the standard TraML file format, or directly converted into vendor specific input files via the TraML Converter.

![](https://github.com/compomics/compomics-sigpep/wiki/images/ms_fig2.png)

[Go to top of page](#overview)

----

# SigPep web application performance
  * SigPep calculates the peptide background on-the-fly per user request. As this is highly demanding to our servers, *a maximum of three user request are performed simultaneously*. New requests will be queued, and will be executed after other request were completed. Your request status will be displayed the notification bar in the top of the screen.
  * Calculation of a unique peptide set for a single proteins takes *60 seconds* in average.

[Go to top of page](#overview)

----

# SigPep web graph reports (1)
![](https://github.com/compomics/compomics-sigpep/wiki/images/graph_sig_bg.png)
This graph shows the signature transitions from a single targeted peptide against all possible interfering fragment ions of the background isobaric peptides with the same m/z (within a user-specified tolerance). (A) Each horizontal line of dots in the upper plot represents the set of theoretical b(blue) and y(red) ions of a single background peptide. The y-ions of the targeted peptide are overlayed with a gray dotted line. (B) The middle plot zooms in on the mass error window around each signature transition (y2 and y5 in this particular example).
All graphs are generated on-the-fly using the R package for statistical computing
([source](https://github.com/compomics/compomics-sigpep/blob/master/sigpep-webapp-vaadin/src/main/resources/r/barplot.r)).

![](https://github.com/compomics/compomics-sigpep/wiki/images/ms_fig3_a.png)

[Go to top of page](#overview)

----

# SigPep web graph reports (2)
![](https://github.com/compomics/compomics-sigpep/wiki/images/graph_sig_tg.png)
This plot shows a frequency plot of the theoretical overlap for each fragment ion. In this case for instance, there were about 400 isobaric peptides in ensembl-human that generated a fragmention of 1225.7Da.
All graphs are generated on-the-fly using the R package for statistical computing.
All graphs are generated on-the-fly using the R package for statistical computing
([source](https://github.com/compomics/compomics-sigpep/blob/master/sigpep-webapp-vaadin/src/main/resources/r/barplot.r)).

![](https://github.com/compomics/compomics-sigpep/wiki/images/ms_fig3_b.png)

[Go to top of page](#overview)

----

# Form options
  * species
	* homo
	* mouse
  * tolerance
	* da
	* ppm

[Go to top of page](#overview)