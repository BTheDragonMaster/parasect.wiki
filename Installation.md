### Installing PARAS and PARASECT from source
Installation time: ~10 minutes

#### Install dependencies

```
conda create -n paras python==3.9
conda install -c bioconda muscle==3.8.1551
conda install -c bioconda hmmer2
pip install pikachu-chem
pip install joblib
pip install scikit-learn==1.2.0
pip install biopython==1.80
pip install numpy==1.25.2
```

#### Install PARAS and PARASECT

```
git clone https://github.com/BTheDragonMaster/parasect.git
```

Download models from [Zenodo](https://zenodo.org/records/13165500), and move them to parasect/paras/models/random_forest/:

```
parasect/
    paras/
        models/
            random_forest/
                __init__.py
                all_substrates_model.paras
                model.paras
                model.parasect

```

Then install the software:
```
cd parasect
pip install .
```

Testing your installation (note: the first time running PARAS or PARASECT may take a while; subsequent runs will be much faster):

Help menus:
```
paras -h
parasect -h
```

Standard PARAS run:
```
paras -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test
```

Standard PARASECT run:
```
parasect -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test
```

PARAS run with all substrates model:
```
paras -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test -j all_substrates -all_substrates 
```

PARAS run with structure-guided feature extraction:
```
paras -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test -j structure_extraction -p
```

PARASECT run with custom SMILES:
```
parasect -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test -exclude_standard_substrates -j custom_smiles -smiles "C1=CC(=CC=C1[C@@H](C(=O)O)N)F"
```

PARASECT run with structure-guided feature extraction:
```
parasect -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test -j structure_extraction -p
```

