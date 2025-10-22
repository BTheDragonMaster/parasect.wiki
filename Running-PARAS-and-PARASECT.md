## Running PARAS and PARASECT on the web page

The easiest way to run PARAS and PARASECT is from our webpage at [paras.bioinformatics.nl](paras.bioinformatics.nl). After clicking 'start predicting', the user selects one of the two available PARAS models (all substrates, trained on 278 different substrates; or common substrates, trained on 37 (PARAS) or 38 (PARASECT) validated substrates), or the PARASECT model, and then uploads their data in either .fasta or .gbk format.

### Input data

The input must be either in .fasta or .gbk format. .fasta files must contain protein sequences. The user can either upload an input file, or paste the contents of the file directly by selecting the 'Paste data' option. **Note that the software extracts A-domains from whole protein sequences, so the user does not need to extract A-domains prior to running PARAS or PARASECT.** Example input data can be found [here](https://github.com/BTheDragonMaster/parasect/tree/master/paras/data/example_data).

### Settings

The web-version of PARAS and PARASECT can be run with various options. These can be accessed by clicking on the 'settings' button. 

The most important option, relevant to both PARAS and PARASECT, is the extraction mode of the 34 amino acids of the extended active site signature. By toggling the 'use structure-guided profile alignment' option, this extraction is done using a structure alignment as guide for a profile alignment with Muscle. **Note that this option is much slower, reducing the run-time from ~3ms per A-domain to ~2s per A-domain**.

The PARASECT model can be run with user-uploaded SMILES strings representing substrates, which it will then predict the interaction score for with all A-domains in the input data. These SMILES can be uploaded in a tab-separated file (either with header of without), listing the name of the substrate in the first column and the SMILES string in the second. An example input SMILES file can be found [here](https://github.com/BTheDragonMaster/parasect/tree/master/paras/data/example_data/example_smiles.tsv). The user can additionally choose to only run PARASECT on the user-uploaded SMILES, or to additionally run PARASECT on all 34 default (and validated) substrates. **Note: if the input file contains no header, make sure to untick the 'Uploaded custom substrates file has a header line with column names' option**.

## Running PARAS and PARASECT from the command line

For finer control of the behaviour of PARAS and PARASECT, or for integrating either model into your own pipelines and software, we have also made PARAS available as a python package with a command line interface.

PARAS and PARASECT can be installed and run on Windows, MacOS, and Linux systems. A standard run takes ~3ms per A-domain to run. Note that the first run after loading the environment may be significantly slower as all libraries need to be loaded in.

### Arguments
Required arguments:

```
  -i I              Path to input fasta or gbk file.
  -o O              Path to output directory.
```


Optional arguments:

```
  -h, --help        Show help message and exit
  -v                Verbose: If given, print progress

  -n N              Number of top predictions to report. Default: 3
  -p                Use structure-guided profile alignment instead of HMM for active site extraction

  -j J              Job name (string), pasted at the start of each output file produced by PARAS. Especially important
                    if other PARAS/PARASECT runs already exist in the output folder.


  -save_extended    If given, save extended 34 amino acid signatures to file.
  -save_signatures  If given, save short 10 amino acid signatures to file ('Stachelhaus code')
  -save_domains     if given, save full a domain sequences to file ('Stachelhaus code')

  -s1 S1            If specified, use as this as a separator in the header. Default: '|'
  -s2 S2            If specified, use as this as a separator between domain text and number in the header. Default: '_'
  -s3 S3            If specified, use as this as a separator between the A-domain coordinates in the header. Default: '-'
```

PARAS-specific arguments:

```
  -all_substrates   If specified, PARAS classifier that was trained on all 252 substrates is used. 
                    Default uses classifier trained on 34 validated structures.

  -c C              Path to custom model to run. Must be trained with scikit-learn v1.2.0 on a valid protein sequence.
  -l L              Length of input sequences. Only required when custom model is run.
```

PARASECT-specific arguments:

```
  -exclude_standard_substrates
                        Don't run predictions for the default substrates included in PARASECT
  -substrate_names [SUBSTRATE_NAMES ...]
                        Additional substrate names to be considered for substrate prediction. Use full names, such as 'proline'.
  -smiles [SMILES ...]  SMILES strings of substrates to be considered for substrate prediction.
```

Note that, if substrate names are passed with the -substrate_names argument, they must be from [this list](https://github.com/BTheDragonMaster/parasect/blob/master/paras/data/compound_data/smiles.txt).

### Input data

The input file must be either in .fasta or .gbk format. .fasta files must contain protein sequences. Note that PARAS extracts the A-domains from whole protein sequences, so the user does not need to extract A-domains prior to running PARAS. Example input data can be found [here](https://github.com/BTheDragonMaster/parasect/tree/master/paras/data/example_data). These files can easily be replaced with the user's own input data.

### Output files

PARAS and PARASECT produce 1-4 output files, depending on the arguments given. A standard run includes only 1 output file, containing the predictions
and their probabilities. Optional arguments can be passed to produce additional output files, containing the 34-amino acid extended active site signatures the model was trained on (-save_extended), the 10-amino acid active site signature also known as the Stachelhaus code (-save_signatues), and the core sequence of the A-domain extracted by the pHMM (-save_domains).

For more information, refer to [[Interpreting output]].

### Example runs

Note: runs will overwrite output from previous runs, unless the -j argument is passed with a label of the user's choice to produce separate files, e.g.:

```
paras -i example_input.fasta -o example_output -j standard
```



Standard PARAS run:
```
paras -i example_input.fasta -o example_output -j standard
```

PARAS run using the model trained on 252 substrates (recommended if uncommon substrates are expected):
```
paras -i example_input.fasta -o example_output -all_substrates -j all_substrates
```

Standard PARAS run from .gbk file (e.g. MIBiG cluster gbk or antiSMASH output):
```
paras -i example_input.gbk -f gbk -o example_output -j from_gbk
```


PARAS run with structure-guided feature extraction:
```
paras -i example_input.fasta -o example_output -p -j profile_alignment
```

PARAS run reporting the top 10 predictions (instead of the standard 3):
```
paras -i example_input.fasta -o example_output -n 10 -j 10_predictions
```

PARAS run saving additional output .fasta files:
```
paras -i example_input.fasta -o example_output -save_extended -save_domains -save_signatures -j save_files
```

Standard PARASECT run:
```
parasect -i example_input.fasta -o example_output -j standard
```

PARASECT run with custom substrate names only:
```
parasect -i example_input.fasta -o example_output -exclude_standard_substrates -substrate_names kynurenine "3R-methylglutamic acid" -j custom_substrates_only
```

PARASECT run with custom SMILES and standard 34 substrates:
```
parasect -i example_input.fasta -o example_output -smiles "C1=CC(=CC=C1[C@@H](C(=O)O)N)F" -j custom_smiles
```

PARASECT run with custom SMILES only:
```
parasect -i example_input.fasta -o example_output -exclude_standard_substrates -smiles "C1=CC(=CC=C1[C@@H](C(=O)O)N)F" -j custom_smiles_only
```

Expected output can be found [here](https://github.com/BTheDragonMaster/parasect/tree/master/paras/data/example_data/example_output).



