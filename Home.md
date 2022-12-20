Welcome to the FairRecKitLib wiki!

This is the documentation for the FairRecKit library, which accompanies the [FairRecKit app](https://github.com/FairRecKit/FairRecKitApp), but can also be used independently. This wiki contains the information you need to use this library yourself and expand it with your own code. If any information is missing, or you need help understanding something, please contact us!

If you use FairRecKit in published research, please cite:
> Christine Bauer, Lennard Chung, Aleksej Cornelissen, Isabelle van Dries-sel, Diede van der Hoorn, Yme de Jong, Lan Le, Sanaz Najiyan Tabriz, Ro-derick Spaans, Casper Thijsen, Robert Verbeeten, Vos Wesseling, & Fern Wieland (2023). FairRecKit: A Web-based analysis software for recommender evaluations. Proceedings of the 8th ACM SIGIR Conference on Human Information Interaction and Retrieval (CHIIR 2023), Austin, TX, USA, 19–23 March. DOI: [10.1145/3576840.3578274](https://doi.org/10.1145/3576840.3578274)

The libraries that inspired the development of FairRecKit and are integrated are teh following:
* [Implicit](https://implicit.readthedocs.io/en/latest/index.html) for recommender approaches.
* [LensKit](https://lkpy.readthedocs.io/en/stable/) for data splitting, recommender/predictor approaches, and metrics. \
Michael D. Ekstrand. 2020. LensKit for Python: Next-Generation Software for Recommender Systems Experiments. In <cite>Proceedings of the 29th ACM International Conference on Information and Knowledge Management</cite> (CIKM ‘20). DOI:[10.1145/3340531.3412778](https://dx.doi.org/10.1145/3340531.3412778). arXiv:[1809.03125](https://arxiv.org/abs/1809.03125) [cs.IR].
* [Surprise](https://surprise.readthedocs.io/en/stable/index.html) for recommender/predictor approaches.
* [Rexmex](https://rexmex.readthedocs.io/en/latest/index.html) for metrics.
* [Elliot](https://elliot.readthedocs.io/en/latest/index.html) multipurpose, (currently non-functional*) \
Vito Walter Anelli and Alejandro Bellogín and Antonio Ferrara and Daniele Malitesta and Felice Antonio Merra and Claudio Pomo and Francesco Maria Donini and Tommaso Di Noia. 2021.
Elliot: a Comprehensive and Rigorous Framework for Reproducible Recommender Systems Evaluation.
SIGIR ‘21: Proceedings of the 44rd International ACM SIGIR Conference on Research and Development in Information Retrieval.

*The goal of the FairRecKit was to run a multitude of approaches on very large datasets and make the code modular for future extensions. Since Elliot is a full package that works best with smaller datasets, we decided to use other libraries instead to accomplish our goal. For anyone who would still like to use Elliot, the code remains in the FairRecKit library.