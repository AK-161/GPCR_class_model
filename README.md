# GPCR Classifier
GPCRs are placed into classes based on homology and structural simularities, here we use BioPython to calculate
chemical properties of all human GPCRs and create a model to determine class based on these properties derived from sequence

This tool could proove useful for unclassified GPCRs that remain which don't neatly fit into any of the classes

Data set used is of all human GPCRs avaliable on GPCR database, biochemical properties calcuated from sequence utilising BioPython

Dataset taken from GPCRdb ("https://gpcrdb.org/services/receptorlist/"), code for data download in data_setup.ipynb

# Installation

Ran using [uv](https://docs.astral.sh/uv/) in a Jupyter lab (https://jupyter.org/install)

To intstall UV
windows:

    powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

mac:

    curl -Ls https://astral.sh/uv/install.sh | bash

To set up a uv virtual environment

    uv init --bare

To install packages

    uv add pandas seaborn biopython torch numpy matplotlib scikit-learn

To access Jupter lab:

    uv add jupyter lab
    uv run jupyter lab

# References
 -pandas, McKinney, W., 2010. Data structures for statistical computing in Python. scipy, 445(1), pp.51-56.
 
 -seaborn, Waskom, M.L., 2021. Seaborn: statistical data visualization. Journal of open source software, 6(60), p.3021.
 
 -biopython, Cock PJ, Antao T, Chang JT, Chapman BA, Cox CJ, Dalke A, Friedberg I, Hamelryck T, Kauff F, Wilczynski B, De Hoon MJ. Biopython: freely available Python tools for computational molecular biology and bioinformatics. Bioinformatics. 2009 Mar 20;25(11):1422.
 
 -torch, Paszke, A., Gross, S., Massa, F., Lerer, A., Bradbury, J., Chanan, G., Killeen, T., Lin, Z., Gimelshein, N., Antiga, L. and Desmaison, A., 2019. Pytorch: An imperative style, high-performance deep learning library. Advances in neural information processing systems, 32.
 
 -numpy, Harris, C.R., Millman, K.J., Van Der Walt, S.J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N.J. and Kern, R., 2020. Array programming with NumPy. nature, 585(7825), pp.357-362.
 
 -matplotlib, Hunter, J.D., 2007. Matplotlib: A 2D graphics environment. Computing in science & engineering, 9(3), pp.90-95.
 
 -scikit-learn, Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V. and Vanderplas, J., 2011. Scikit-learn: Machine learning in Python. the Journal of machine Learning research, 12, pp.2825-2830.

