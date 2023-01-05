1. Make sure the `main` branch is green 🟢 
1. Trigger the [release workflow](https://github.com/ditto-lang/ditto/actions/workflows/release.yaml) with the next release version :shipit: 
    - Version should be a semantic version **without a leading 'v'** (`1.2.3` not `v1.2.3`)
    - Note that the current commit message will appear in the release
    - There is an option to do a _"dry-run"_ release if you're feeling diligent - this will run the flow without creating an actual release (it will just upload the artifact to the workflow run)
    - A real release (if successful) will create a draft GitHub release, which will tag the current commit with the version input
    - NB: A `git fetch` after the release has run will pull the new tag
1. Head over to the newly created [release](https://github.com/ditto-lang/ditto/releases), write some release notes, and publish :raised_hands: 
1. **Profit** 🕴️ 


