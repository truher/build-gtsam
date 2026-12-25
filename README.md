# build-gtsam

This is the maven repository for gtsam-vendordep.

The actions pull artifacts from the gtsam-vendordep repo, by run id.

## Setup

For actions to pull artifacts from the gtsam-vendordep build,
this repo needs a personal access token that can read gtsam-vendordep.

For actions to commit and push, this actions in this repo need write
permission, see settings/actions.

To deploy externally, the repo "pages" setting should be "deploy
from a branch", specifically the "main" branch published to "/" (root).

This should result in, for example:

https://truher.github.io/build-gtsam/snapshots/org/team100/gtsam-vendordep/gtsam-vendordep-java/maven-metadata.xml

## Run

The workflows are configured with a specific gtsam-vendordep
run-id, and they're dispatch-only, so the push procedure is:

1. update the run-id
2. check in to "release.yml" or "snapshot.yml"
3. run the action manually
