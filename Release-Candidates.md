Every release must start as a release candidate.  It initially gets posted somewhere that users can access it for testing, but no one will find it unless they are specifically looking for it.  This typically means that downloads on simtk.org are marked as "hidden", and conda installers are kept separate from regular releases in some way (such as with a label).  If no problems are found, then after about a week we declare the release candidate to be the official release.

Here are the steps in this process:

1. We identify a git revision to build the release candidate from.

2. We build installers (both zip and conda) from that revision.

3. We do a minimal test of the installers: verify they can successfully install OpenMM and that the `testInstallation` script works.  Also check that `Platform.getOpenMMVersion()` returns the right version number, and that `simtk.openmm.version.git_revision` corresponds to the correct revision.  Testing must be done on a *different* computer from the one the installer was built on, since some types of errors only show up then,

4. Once the installers are built and tested, we post them somewhere that users can access them and send out instructions for people who want to test them.  Typically that involves a post to the discussion forum and an email to the beta testers mailing list.

5. At the same time, we add a tag to the repository indicating which revision it was built from.

6. If any serious problems are found, go back to step 1 and start the process for a new release candidate.

7. If no serious problems are found, we declare the release candidate to in fact be the release and make it public.  This should *not* involve rebuilding it.  Every new build has the possibility to create new problems, even if it is based on the same git revision.  We simply remove the "hidden" option from the release on simtk.org, and move the conda installers to the `main` label.

8. We also add a tag to the repository indicating which revision the final release was built from.  The tags for the release and for the last release candidate will both point to the same revision.