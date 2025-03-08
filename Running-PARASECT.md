## Running PARASECT from the command line

Help menus:
```
parasect -h
```

Standard PARASECT run:
```
parasect -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test
```

PARASECT run with custom SMILES:
```
parasect -i paras/data/sequence_data/sequences/reference_sequence.fasta -o ../test -exclude_standard_substrates -j custom_smiles -smiles "C1=CC(=CC=C1[C@@H](C(=O)O)N)F"
```


## Running PARASECT from the webpage

### Options

### Advanced options