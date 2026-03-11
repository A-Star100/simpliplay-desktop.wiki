### Draft a Release
Once any changes have been committed to master, and everyone has confirmed that the latest builds are ready, you can draft a release and publish it as pre-release or stable.

First, go into the Actions tab, then select Draft Release in the left sidebar, and then press run workflow. Don't change the branch from main.

### Publish to Snap Store
Once a release has been drafted, you can also publish to the Snap Store.

First, go into the Actions tab, then select Publish to Snap Store in the left sidebar, and then press run workflow. Don't change the branch from main. You can select a channel to upload your release to (stable, beta, edge, etc) If there are errors about "upload uniqueness" it means that build has already been published to the Snap Store.

### Run tests
To run tests in Playwright (just to check if playback and some other functionality works as expected), go into the Actions tab, select Playwright Tests in the left sidebar, and then press run workflow, and keep the branch as main.

Once done a `test-screenshots` artifact will be uploaded. If it contains the correct number of screenshots the size will be *around* ~400kb or more. If the screenshots process failed and the app failed to even launch; then no screenshots will be uploaded (or the artifact size will be miniscule; e.g ~0kb).

To make sure if everything works as intended just download the screenshots artifact and check if everything is proper (it should be ideally).
:)