Right now, we only release `bower` versions, the repository is registered as `manageiq-ui-components` in the bower registry.

To release a new version with only bugfixes, please increment the `patch` version, if there is a potential for breakage, release with incremented `minor` version.

```
bower version minor # can be `minor` or `patch` or `major` or explicitly the new version number
git push
git push --tags
```

The pushing needs to go upstream :).

The `bower version` step is roughly equivalent to:

  * update the `version` field in `bower.json`
  * commit with a nice message
  * `git tag v1.2.3` (1.2.3 being the version).
