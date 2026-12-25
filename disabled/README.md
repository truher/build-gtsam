workflow ideas that i might revive someday

For the thirdparty-gtsam and gtsam-vendordep workflows
to work with workflow_call triggers, you have to add
repository and ref to the checkout:

```
      - uses: actions/checkout@v7
        with:
          repository: ${{ job.workflow_repository }}
          ref: ${{ job.workflow_sha }}

```

since i'm not triggering them with workflow_call, I took this
out.