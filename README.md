# SafeSpecForge


## Prerequisites
1. Python3
2. [Anaconda](https://www.anaconda.com/)
3. [DoppelTest](https://github.com/Software-Aurora-Lab/DoppelTest)*


## Installation

**NOTE** Due to dataset license restrictions, we do not provide end-to-end execution. However, we provide necessary scripts to demonstrate the core logic of our method.

1. Install Souffle  
Follow the instructions [here](https://souffle-lang.github.io/install) to install Souffle. 
1. Download Argoverse 2 dataset  
Follow the instructions [here](https://argoverse.github.io/user-guide/getting_started.html#downloading-the-data) to download the Argoverse 2 motion forecasting data.
1. Environment setup  
Follow the instructions [here](https://argoverse.github.io/user-guide/getting_started.html#setup) to install Argoverse2 environment. 



## Usage

- Generate EDB files 
```bash
python3 generating_EDB.py
```

- Check quantile 
```bash
python3 checking_quantile.py
```

- Conduct online monitoring  
We used the DoppelTest fuzzer for online monitoring. Follow the instructions [here](https://github.com/Software-Aurora-Lab/DoppelTest) to install and run DoppelTest. For analyzing the refined specifications: 
```bash
python3 analyzing_spec.py
```

