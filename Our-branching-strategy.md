As features are getting implemented, very often we have various components at an immature stage on the master branch. Build using the same branch to the production site means these unfinished features will be exposed with various potential problems.

I am introducing a branching strategy here for us to implement in our daily development activities:

1. We have 4 branches that should always be there: `master`, `dev`, `uat` and `prod`.
1. Our work-in-progress should always be commit to `master` branch or our personal short-living branch then merge to the `master` one.
1. Between our working branch and `master` merging can happen bidirectionally.
1. For staging to `dev`, `uat`, `prod`, merge can only happen in one direction.

Below is an example workflow illustrates how it works.

![Branching strategy graphics](/gbif/portal16/wiki/img/branching_strategy.png)