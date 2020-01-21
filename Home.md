![](https://user-images.githubusercontent.com/20106786/70802103-d8fb0300-1db0-11ea-907c-66137efdd036.png)

Welcome to the CSP-Analyzer wiki!

The CSP-Analyzer is a small software package with frontend designed in C# and a powerful backend that uses Python Miniconda environment to use a machine-learning discriminator in order to fastly and efficiently identify the most interesting experiments in 2-D NMR fragment screening analysis campaigns.

This version works on _peaklist.xml_ files generated using Bruker TopSpin automatic peak-picking, meaning that the spectra are parsed and interpreted as scatter-plot fingerprints of the experiment.

The analysis is conducted using a combined SMOTE-ENN discrimination.

The XML files are parsed using [Newtonsoft JSON serializer](https://www.newtonsoft.com/json/help/html/SerializingJSON.htm) libraries and displayed using the powerful Beto Rodriguez' [LiveCharts](https://lvcharts.net/).

This version is distributed with features like export to PDF or to Excel and some useful hints on how to run peak picking.

For more technical details please refer to:
<PAPER> _(coming soon)_

The software is available for free for both commercial and academic purposes under the GPL License v3.0.