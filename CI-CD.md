# Create a release
Add a tag to a commit beginning with "v", e.g. "v1.0.0". Make sure the "version" entry in package.json matches this tag. Pushing a tagged commit will trigger a GitHub Action to create a new release. The workflow adds the packaged VSIX file to the release.  

# Publish to VSC marketplace
Any tagged commit on the master branch will trigger a GitHub Action an publish the version to the marketplace

## Releasing the extension to marketplace fails
* Problem: GitHub Action `Release extension` fails in stage `Vscode release plugin` with an error like `ERROR  Failed request: (401)`  
* Reason: Publisher Token expired
* Solution
  * Go to https://dev.azure.com/hm-riscv/ and follow this guide [here](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#get-a-personal-access-token) to get an access token. **Important hint:** Generate the token for `ALL ORGANIZATIONS`
  * update the `PUBLISHER_TOKEN`in [repository secrets](https://github.com/hm-riscv/vscode-riscv-venus/settings/secrets/actions) with the access token from step 1