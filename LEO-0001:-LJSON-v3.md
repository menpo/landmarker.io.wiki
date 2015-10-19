## Introduction

This enhancement proposal is a planning draft of version 3 of the LJSON file format.

LJSON v1 established a simple JSON-based format for storing landmark annotations. LJSON introduced the ability to attach semantic meaning to landmarks in two ways - by organising landmarks into labelled groups and by encoding connectivity relations between landmarks inside groups.

LJSON v2 moved the connectivity definitions to be for the while set of points instead of per-group - see [the wiki page on the migration](https://github.com/menpo/landmarker.io/wiki/API:-Moving-from-v1-to-v2)  for more details.

Looking forward, LJSON v3 is an opportunity to revisit our file format with two goals in mind:

1. reduce usability pains with landmarker.io/menpo ecosystem
2. enable new features

### Proposal: multiple landmark sets in one file

It's fairly common to require multiple annotations on a single asset (bounding box/points as an obvious example from images), but to date, each LJSON file only stores one set of landmarks. There are good reasons to keep to a one landmark set/one file system:

1. It's a simple model to understand for technical users. If a user wants to use two annotations together on an asset, they just need to get ahold of the two files, potentially from two different sources.
2. For the mass-annotation server case individual files are easier to administer. It's friendlier for version control (clearer in VCS checkins what exactly has been modified) and makes it easy to understand the data (e.g. to count the number of assets with `lmtype`: `ls -l ./**/lmtype.lson | wc -l`)
3. Merging multiple landmark files is trivial. In the case where one file has multiple landmarks, keys from two different files can collide.
4. Folders can be used to group one assets landmarks anyway (this is how our Dropbox service works).

However, as we look to make the landmarker more friendly for non-technical users, this design decision makes it harder to understand how to use landmarker. It's non-obvious how to position landmark files in Dropbox to have them appear in the landmarker (answer: for `./foo.jpg`, `./landmarks/foo/some_name.ljson`)

*work in progress*