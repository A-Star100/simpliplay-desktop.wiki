### Draft a Release
Once any changes have been committed to master, and everyone has confirmed that the latest builds are ready, you can draft a release and publish it as pre-release or stable.

First, go into the Actions tab, then select Draft Release in the left sidebar, and then press run workflow. Don't change the branch from main.

### Publish to Snap Store
Once a release has been drafted, you can also publish to the Snap Store.

First, go into the Actions tab, then select Publish to Snap Store in the left sidebar, and then press run workflow. Don't change the branch from main. You can select a channel to upload your release to (stable, beta, edge, etc) If there are errors about "upload uniqueness" it means that build has already been published to the Snap Store.

### Do full release workflow
To perform an entire release (mostly automated; just requires a tiny bit of manual intervention for the drafted release), go into the Actions tab, select Release in the left sidebar, then press run workflow, and keep the branch as main.
A full release cycle will be performed, with builds (CI) and tests (Playwright) occuring simultaneously, and then a release will be drafted and the Snap will be published to the `edge` channel. To publish to `stable` this should be done manually.