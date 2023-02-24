
This library collects together examples from diverse independent contributors. To accomplish this: 

* Each example artifact (original or derivative) is located in its own folder with its own license file
* Each example artifact (original or derivative) has a named owner (organization/lab/individual)

To submit an example artifact, example authors should submit a [**GitHub pull request**](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests) adding a new folder to the repository contents & following the guidelines below. 

Before submitting, example authors should carefully consider whether their example original will be: 
* **Native to library** (the library acts as the host for the example original), or 
* **External to library** (the library acts as a 'repeater' for the example original hosted elsewhere)

Guidelines are provided for both cases below. 

Library admins will review the pull request to ensure the example fits the library & the guidelines below are followed. 

# Native Example Guidelines
## Folder Location
`<dandiset id>/<org/lab/individual- first commit year>/<mnemonic>/<code>`

## Example Licensing 
Natively hosted examples should use a permissive license option from [ChooseALicense.com](https://choosealicense.com/), e.g. MIT or BSD.

# External Example Guidelines
## Folder Location
`<dandiset id>/<external repository org>/<external repository name>/<code>`

## Example Duplication Options 
Examples can be either *cloned* (easier) or *mirrored* (more flexible), as described below. 

### Cloned Examples
IF the external example repository uses:
1. a [permissive license option](https://choosealicense.com/)
1. [GitHub releases](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)

THEN the external example owner has the option to simply copy (clone) specifiic release contents into the DANDI example repository. This is (for some) a simpler option than the Mirrored Example option below (which uses git submodule).

This simplicity comes with one author responsibility: the cloned example README should be minimally modified to include a header that 1) points to source repository & 2) identifies the release copied. If the copied release is  later updated (e.g., for new releases), this header should be updated accordingly in the example library. 

### Mirrored Examples
Besides the convenient case of Cloned Examples outlined above, [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) is the expected workflow to mirror the example from the source repository to the example library.
