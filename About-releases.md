Here is how I am currently handling releases while in the 0.x series.

Since we have two primary repos, Framework and Hyde, I want to keep versions in sync. But since the Framework gets way more commits than Hyde,
it does not make sense to keep patch versions in sync. Instead, here is what I am doing, illustrated by a sort of pseudo-workflow/timeline

1. The start of a new release cycle. Once a new minor* release has been published for both repositories, the cycle resets to this point.
   For this example we will assume that the current release state for both repositories are v0.20.0. I try to make each minor release
   be related to one specific topic, such as configuration, metadata, refactoring, etc.

2. When new features are added to the Framework repo, they are tagged with patch releases. For example, if a new page type has been added
   it's tagged with v0.20.1 in the framework. While this is not up to the SemVer spec* it helps keep track of new features.
   Minor patches, fixes, and, changes here can be grouped together in the same patch tag. But features should have their own tag to make
   it easier to keep track of.

3. When I feel like the scope of the release is fulfilled, I update needed files in Hyde and tag a release there, incrementing the minor
   patch. Let's say that we have introduced 5 new patch tags in step 2: This means that changes made between Framework tag v0.20.0 and 
   v0.20.5 will become the v0.21.0 release in Hyde. The Framework patch release notes will then be merged into the Hyde minor release.

*I should note that while in the v0.x series range I'm treating minor releases similarly to major ones, meaning that new features do not have to
conform to backwards compatibility standards. Patch releases to Hyde/Hyde should be compatible however as I think that's good practise.

What do you think? Does this workflow make sense? Can we improve it? Let me know!

Also note that this is just until we hit v1.0. Once we do that we will adhere to the SemVer spec.


EDIT: Having second thoughts about this, since possibly unstable releases should not end up on Packagist. Better to do what I'm doing now, having a working drafts document for the release notes. Alternatively, the working releases should be tagged as pre-releases. They can also use a different non-patch tagging format, like v0.21.0-pre with additional pre-suffixes like v0.21.0-pre.2 as that adheres to semantic versioning.