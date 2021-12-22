Every release is preceded by one or more pre-release builds.  The goal of these builds is to gather feedback from users before new features are finalized, and to catch bugs before they are released.

Types of Versions
-----------------

There are two types of OpenMM versions.

- **Major versions** update the first or second digit of the version number.  They include new features and API changes.  A major version is always preceded by a beta release to give users a chance to try out the new features.  A major version may include changes that break source-level compatibility, although whenever possible we should try hard not to.

- **Bug fix releases** update the third digit of the version number.  They may never contain new features or API changes that break source compatibility, and except when absolutely necessary, should contain no API changes at all.  Since there are no new features, they do not need a beta release.  Because bug fix releases go through a shorter testing cycle than major versions, we need to be especially careful not to introduce new bugs in them.  Usually only high priority or extremely safe changes are included in a bug fix release.  If a fix is lower priority, or if it involves large code changes with a high risk of creating new problems, it should generally be put off until the next major version.

Beta Releases
-------------

Every major version is preceded by a beta release to give users a chance to give feedback.  The beta release must be feature complete.  Once it is posted, no further features may be added and no API changes may be made except to address user feedback about the new features.  We typically wait one month between the beta and the release candidate to give sufficient time for feedback.

Release Candidates
------------------

Every release, whether major or bug fix, is preceded by a release candidate.  This is a last chance to catch critical bugs.  We typically wait one week between the release candidate and the final release.  The release candidate is built from exactly the same version of the code as the final release.  If any code change is required, we create a second release candidate and wait another week.

Gathering Feedback
------------------

To ensure users know about the pre-release builds, we need to advertise them.  There are several methods for doing this.

- The release process is coordinated through Github, so anyone who follows the repository will know about it.
- We also post an announcement on the forum describing the new release and asking for feedback.
- We can also post to the OpenMM Twitter account.
- We can directly contact important users to ask for feedback.  This does not need to wait for the beta.  If we know a particular user will be affected by a change, we often contact them as soon as the change is merged or even while it is still being designed and ask them for feedback.
- We should encourage downstream packages that depend on OpenMM to configure their CI so it automatically uses beta and release candidate builds.  This allows problems to be caught sooner.
