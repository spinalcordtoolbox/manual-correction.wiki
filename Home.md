# Segmentation (SC/GM seg, MS/SCI lesions, etc.) corrections

Example command:

```bash
python manual_correction.py -path-in <INPUT_PATH>/data_processed -config <CONFIG_FILE> -path-out <OUTPUT_PATH>
```

The workflow is the following:

- Loop across subjects listed in the <CONFIG_FILE> YML file.
- Correct the segmentation mask using editing tools. Tip: Toggle the lesion overlay on/off to help validate the accuracy of the label. 
- Press <kbd>Save</kbd> button to save the manually corrected segmentation mask. Note: The `manual_correction.py` will automatically save manually-corrected segmentation masks under the `derivatives/labels/` folder at the root of `OUTPUT_PATH` according to the [BIDS convention](https://bids-specification.readthedocs.io/en/stable/02-common-principles.html#storage-of-derived-datasets).

### Examples of <CONFIG_FILE> file:

Spinal cord segmentation corrections:

```yaml
FILES_SEG:
  - sub-001_T1w.nii.gz
  - sub-002_T2w.nii.gz
```

MS lesion corrections:

```yaml
FILES_LESION:
  - sub-edm005_ses-M0_PSIR.nii.gz
  - sub-edm008_ses-M0_PSIR.nii.gz
  - sub-edm010_ses-M0_PSIR.nii.gz
```

Spinal cord segmentation corrections across all subjects using the wildcard `*`:

```yaml
FILES_SEG:
  - sub-*_ses-M0_T2w.nii.gz
```

ℹ️ If your input images have been preprocessed (e.g., reoriented to RPI and resampled) and thus contain the suffix `_RPI_r`, YML file will have the following format. Also, you will have to use the `-suffix-files-in _RPI_r` flag.

```yaml
FILES_SEG:
  - sub-*_ses-M0_T2w_RPI_r.nii.gz
```

ℹ️ Once all corrections are done, you can generate a QC report by adding the flag `-qc-only` to the command above. Note that SCT is required for generating QC report.

ℹ️ Here is a video for correcting manual segmentation: [Youtube manual](https://www.youtube.com/watch?v=lB-F8WOHGeg)

ℹ️ You can load an additional contrast using `-load-other-contrast` flag.

ℹ️ You can open an [additional orthoview](https://github.com/spinalcordtoolbox/manual-correction/issues/10) in FSLeyes using the `--fsleyes-second-orthoview` flag.

# Adding corrected segmentations to git-annex

After you finish manual corrections, upload the manually-corrected segmentations to git-annex (see internal [documentation](https://intranet.neuro.polymtl.ca/data/git-datasets.html#upload)).

You can use the `copy_files_to_derivatives.py` script provided within this repository to copy manually corrected labels (segmentations, disc labels, etc.) from your local derivatives/labels folder to the already existing git-annex BIDS dataset's derivatives/labels folder.
