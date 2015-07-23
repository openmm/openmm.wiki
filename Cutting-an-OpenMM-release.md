* Tag a new [GitHub beta release](https://github.com/pandegroup/openmm/releases)
* [Package the OpenMM installers](https://github.com/pandegroup/openmm/wiki/Packaging-OpenMM-installers)
* Test the beta release
* Build a release candidate
* Push updated docs to S3 by running this for the docs directories:
```
s3cmd put -r --no-mime-magic --guess-mime-type * s3://docs.openmm.org/<VERSION>/<PATH>/
```
* Create a new [GitHub official release](https://github.com/pandegroup/openmm/releases)
* Update [conda recipe for OpenMM](https://github.com/omnia-md/conda-recipes/tree/master/openmm)
