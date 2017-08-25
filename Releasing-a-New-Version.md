# Releasing a New Version
* In `ob.user.js` and `ob.meta.js`:
 * Increment `@version` and update `@date` in the UserScript header
 * Additionally, for `ob.user.js`, update `OB_VERSION` as well
* Increment version in `package.json`
* Commit your changes and push to master
* Tag the new release (`git tag -a v<new version>`)
 * Write some general changelog as a commit message for new tag
* Push the new tag (`git push origin v<new version>`)
* Create a new release (via GitHub) under the `OmertaBeyond/OBv2` project using the new tag and the changelog
* Since openuserjs.org doesn't support hooks for GitHub organisations yet, it's linked with @vBm's fork. To push the new version to openuserjs.org, either push to his fork (if you have write access) or get someone with write access to do it.