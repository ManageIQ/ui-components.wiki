Right now, we release both `bower` and `npm` versions, the repository is registered as `manageiq-ui-components` in both registries.

To release a new version with only bugfixes, please increment the `patch` version, if there is a potential for breakage, release with incremented `minor` version.

```
npm version # can be `minor` or `patch` or `major` or explicitly the new version number
npm publish --access public
bower version minor # can be `minor` or `patch` or `major` or explicitly the new version number
git push
git push --tags
```

The pushing needs to go upstream :).

The `bower version` step is roughly equivalent to:

  * update the `version` field in `bower.json`
  * commit with a nice message
  * `git tag v1.2.3` (1.2.3 being the version).

The `npm version` step OTOH simply updates `package.json`, while the `npm publish` step uploads the current state to the npm registry.

You need to `npm login` the first time you're doing `npm publish` from your machine.
