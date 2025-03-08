## Running PARAS and PARASECT on the web page

The easiest way to run PARAS and PARASECT is from our webpage at [paras.bioinformatics.nl](paras.bioinformatics.nl). After clicking 'start predicting', the user selects one of the two available PARAS models (all substrates, trained on 252 different substrates; or common substrates, trained on 34 validated substrates), or the PARASECT model, and then uploads their data in either .fasta or .gbk format.

### Input data

The input must be either in .fasta or .gbk format. .fasta files must contain protein sequences. The user can either upload an input file, or paste the contents of the file directly by selecting the 'Paste data' option. **Note that PARAS extracts A-domains from whole protein sequences, so the user does not need to extract A-domains prior to running PARAS.** Example input data can be found [here](https://github.com/BTheDragonMaster/parasect/tree/master/paras/data/example_data).

### Options

The web-version of PARAS and PARASECT can be run in different modes.

### Advanced options

## Running PARAS from the command line

For finer control of the behaviour of PARAS, or for integrating PARAS into your own pipelines and software, we have also made PARAS available as a python package with a command line interface.

After installing, PARAS can be run on Windows, MacOS, and Linux systems. A standard run takes ~3ms per A-domain to run. Note that the first run after loading the environment may be significantly slower as all libraries need to be loaded in.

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
  -all_substrates   If specified, PARAS classifier that was trained on all 252 substrates is used. 
                    Default uses classifier trained on 34 validated structures.

  -j J              Job name (string), pasted at the start of each output file produced by PARAS. Especially important
                    if other PARAS/PARASECT runs already exist in the output folder.


  -save_extended    If given, save extended 34 amino acid signatures to file.
  -save_signatures  If given, save short 10 amino acid signatures to file ('Stachelhaus code')
  -save_domains     if given, save full a domain sequences to file ('Stachelhaus code')

  -s1 S1            If specified, use as this as a separator in the header. Default: '|'
  -s2 S2            If specified, use as this as a separator between domain text and number in the header. Default: '_'
  -s3 S3            If specified, use as this as a separator between the A-domain coordinates in the header. Default: '-'

  -c C              Path to custom model to run. Must be trained with scikit-learn v1.2.0 on a valid protein sequence.
  -l L              Length of input sequences. Only required when custom model is run.


```

### Input data

The input file must be either in .fasta or .gbk format. .fasta files must contain protein sequences. Note that PARAS extracts the A-domains from whole protein sequences, so the user does not need to extract A-domains prior to running PARAS. Example input data can be found [here](https://github.com/BTheDragonMaster/parasect/tree/master/paras/data/example_data).

### Output files

PARAS produces 1-4 output files, depending on the arguments given. A standard run includes only 1 output file, containing the predictions
and their probabilities. Optional arguments can be passed to produce additional output files, containing the 34-amino acid extended active site signatures the model was trained on (-save_extended), the 10-amino acid active site signature also known as the Stachelhaus code (-save_signatues), and the core sequence of the A-domain extracted by the pHMM (-save_domains).

### Example runs

Standard PARAS run:
```
paras -i example_input.fasta -o example_output
```

PARAS run using the model trained on 252 substrates (recommended if uncommon substrates are expected):

```
paras -i example_input.fasta -o example_output -all_substrates
```

Standard PARAS run from .gbk file (e.g. MIBiG cluster gbk or antiSMASH output):

```
paras -i example_input.gbk -f gbk -o example_output
```



PARAS run with structure-guided feature extraction:
```
paras -i example_input.fasta -o example_output -p
```

PARAS run reporting the top 10 predictions (instead of the standard 3):
```
paras -i example_input.fasta -o example_output -n 10
```


Note: these runs will overwrite output from each previous step. Pass the -j argument with a label of your choice to produce separate files, e.g.:

```
paras -i example_input.fasta -o example_output -j standard
```



