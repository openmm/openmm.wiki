Creating a new release of OpenMM involves the following steps.

- Create the [release on GitHub](https://github.com/openmm/openmm/releases).
- Create conda packages following the instructions in [CONDA_FORGE_RELEASES.md](https://github.com/openmm/openmm/blob/master/devtools/CONDA_FORGE_RELEASES.md).
- Perform a minimal test:
  - Install one version of the conda package.
  - Run `python -m openmm.testInstallation`.
    - Check that the version number and git revision are correct
    - Check that all platforms are present and all differences in forces are within tolerance
- [[Update the documentation|Uploading documentation]] on the website.  Usually this just requires copying the contents of the `development` folder over to the `latest` folder and to a new folder with the new version number.
- Post an announcement on the forum.
- Update benchmarks on the website.
- If necessary, create new versions of downstream packages such as PDBFixer, OpenMM-Setup, OpenMM-Torch, etc.
- Update the version number in the [conda recipe for nightly builds](https://github.com/omnia-md/conda-dev-recipes/blob/master/recipes/openmm/meta.yaml).
