# Releasing rocks-dir

1. Start a short-lived `release/vX.Y.Z` branch from the current `master`.
2. Run `luarocks new_version rocks-dir-dev-1.rockspec X.Y.Z --tag=vX.Y.Z`. Verify the new rockspec points at the matching tag and keep the development rockspec unpinned.
3. Move shipped items from `Unreleased` into a dated changelog entry. Check the README examples and install instructions.
4. Open a pull request to `master`. Wait for CI on the release rockspec, merge and verify the resulting commit.
5. Tag that commit with `git tag -a vX.Y.Z -m "rocks-dir X.Y.Z"` and push that tag. Confirm tag CI passes.
6. Run `luarocks pack rocks-dir-X.Y.Z-1.rockspec`. Install the resulting source rock in a clean environment, outside the checkout. Run the README examples.
7. Publish the tested pair with `luarocks upload rocks-dir-X.Y.Z-1.rockspec rocks-dir-X.Y.Z-1.src.rock`. Verify `luarocks install rocks-dir` from the default registry in another clean environment.
8. Publish the GitHub release for the existing tag with the changelog highlights. Delete the merged release branch. For packaging corrections, increment the rockspec revision and keep the same source tag.
