^^^^^^^^^
Changelog
^^^^^^^^^

2.13.0 (2026-12-28)
-------------------
* feat(orchestrator): take a scheduled input for externally started nightly runs (#104)

2.12.1 (2026-12-18)
-------------------
* fix(ci): push the status badges from a clone in the repository's object format (#102)

2.12.0 (2026-12-11)
-------------------
* feat(ci): bound the build step through repository or organization variables (#100)

2.11.1 (2026-11-30)
-------------------
* fix(release): fail the tag run when a package does not build (#98)

2.11.0 (2026-11-27)
-------------------
* feat(release): keep chosen commit types in a changelog release (#95)
* docs: deprecate the edge build, builds of main go to nightly (#93)
* ci(release): build with duatic_devtools v2 (#94)

2.10.0 (2026-11-20)
-------------------
* fix(ci): pull the ci image through the in-cluster ghcr cache (#89)

2.9.1 (2026-11-19)
------------------
* fix(ci): build and release on jazzy only while the runners are overloaded (#90)

2.9.0 (2026-11-18)
------------------
* fix(ci): build on image factory v2 (#87)

2.8.1 (2026-11-17)
------------------
* fix(badges): tolerate a failed badge upload (#85)

2.8.0 (2026-11-16)
------------------
* feat(edge): skip the edge build when a push only releases a package (#83)

2.7.2 (2026-11-12)
------------------
* fix(release): keep built packages for 7 days instead of 90 (#81)

2.7.1 (2026-11-11)
------------------
* fix(release): fetch git-lfs when the runner lacks it (#79)

2.7.0 (2026-11-11)
------------------
* feat(edge): skip the edge build when a push changes only CI files (#77)

2.6.0 (2026-11-10)
------------------
* feat(ci): skip building a change to nothing but changelogs and package versions (#50)
* feat(ci): skip building a pushed tree that already passed in the last day (#49)
* fix(release): give a package's new changelog its title (#74)

2.5.0 (2026-11-10)
------------------
* feat(ci): prune ci images on scheduled runs (#72)
* feat(nightly): run every distro ungated in the nightly orchestrator (#70)

2.4.0 (2026-11-07)
------------------
* feat(release): build system packages once per Ubuntu release (#68)

2.3.0 (2026-11-06)
------------------
* feat(nightly): accept extra_distros in the nightly orchestrator (#66)

2.2.2 (2026-11-06)
------------------
* feat(nightly): accept an architectures input in the nightly orchestrator (#64)

2.2.1 (2026-11-06)
------------------
* feat(nightly): accept runner inputs in the nightly orchestrator (#62)

2.2.0 (2026-11-06)
------------------
* feat(ci): run CI before the nightly images and always publish badges (#60)
* feat(release): read private archive roots with a client certificate (#59)
* fix(orchestrator): gate secondary distros per architecture (#58)

2.1.1 (2026-11-05)
------------------
* fix: update build-image action version (#56)

2.1.0 (2026-11-05)
------------------
* feat(ci): build the ci image and test on it in one job per leg (#54)

2.0.0 (2026-11-05)
------------------
* feat(ci)!: build and test on the image factory's ci image (#48)

1.18.1 (2026-11-02)
-------------------
* fix(ici): pin pip numpy to the apt version ROS is built against (#46)
* fix(release): fetch Git LFS content for the package being built (#45)

1.18.0 (2026-10-29)
-------------------
* feat(title-check): add 'revert' to the list of allowed commit types (#42)

1.17.0 (2026-10-27)
-------------------
* feat(release): build against packages already published in the archive (#41)
* feat(release): publish builds of main into the edge channel (#36)
* feat(release): hand what the release built to a publisher repository (#34)
* feat(release): open release pull requests with the release GitHub App (#35)
* feat(release): build released packages for every distro after tagging them (#32)
* feat(release): changelog releases for repositories without ROS packages (#30)
* fix(release): take a changelog section for a tagged version as history (#38)

1.16.1 (2026-10-22)
-------------------
* fix(release): name what an override downgrades in the release summary (#31)

1.16.0 (2026-10-21)
-------------------
* feat(release): carry a package's source tarball to the archive (#27)
* feat(release)!: build the .deb for amd64 and arm64 on native runners (#26)

1.15.0 (2026-10-21)
-------------------
* feat(ci)!: evaluate also repos.list of every dependency (#29)
* fix(release): detect packages whose package.xml is at the repository root (#25)

1.14.0 (2026-10-19)
-------------------
* fix(ici): send CI_PAT as an auth header and disable git prompts (#24)
* feat(ici): install every requirements.txt in the repository (#23)

1.13.0 (2026-10-14)
-------------------
* No changes.

1.12.0 (2026-10-14)
-------------------
* fix: title check for new packages with previously empty version (#21)

1.11.0 (2026-10-14)
-------------------
* feat(orchestrator): add extra_distros input (#22)

1.10.0 (2026-10-12)
-------------------
* feat(ci): publish status badges to a badges branch (#20)

1.9.0 (2026-10-05)
------------------
* feat: publish a built package into a signed archive root (#19)

1.8.0 (2026-09-14)
------------------
* fix: make workflows composite actions and expand allowed title types (#18)

1.7.3 (2026-09-10)
------------------
* chore: add gh all workflows that require it (#16)

1.7.2 (2026-09-10)
------------------
* chore: add gh to runner scratch environment (#15)

1.7.1 (2026-09-09)
------------------
* fix: release regex coverage and runner inputs to workflows (#14)

1.7.0 (2026-09-09)
------------------
* feat(release): generate release pull requests, per package or per repo (#13)
* ci: update CI orchestrator workflow to use duatic_devtools (#12)
* ci: add reusable title check workflow (#11)

1.6.1 (2026-09-03)
------------------
* ci: pin the shared pre-commit config to devtools v1 (#10)

1.6.0 (2026-09-03)
------------------
* feat: add release helpers (#9)
* ci: add reusable release check workflow (#8)

1.5.1 (2026-08-26)
------------------
* fix: increase job timeout from 30 to 60 minutes (#7)

1.5.0 (2026-08-25)
------------------
* feat(ci): test with cyclonedds (#6)

1.4.1 (2026-08-05)
------------------
* fix: stop @claude review from cancelling itself (#5)

1.4.0 (2026-08-05)
------------------
* feat: add  @claude review on PRs (#4)

1.3.2 (2026-07-22)
------------------
* feat(ci): run all orchestrator jobs on the configured runner

1.3.1 (2026-07-16)
------------------
* fix: update badges for skipped or cancelled runs

1.3.0 (2026-07-14)
------------------
* feat(ci): add opt-in gist-backed status badges (#3)

1.2.0 (2026-07-04)
------------------
* feat(ci): auto-detect requirements.txt and Aptfile in reusable_ici.yml
* feat(ci): add Release workflow (#2)

1.1.0 (2026-07-03)
------------------
* feat(ci): add orchestrator entry point, centralize matrix and policy

1.0.0 (2026-07-03)
------------------
* feat(ci): add reusable ROS industrial_ci and pre-commit workflows
