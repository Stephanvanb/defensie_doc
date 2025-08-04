==============================
Git Flow Instructions
==============================

This document outlines a **feature-based Git workflow** using the following branch strategy:

- **master**: Always reflects production-ready code
- **develop**: Integration branch for all completed features
- **feature/**: Short-lived branches for developing specific features

Branch Overview
===============

- **master**:  
  Contains stable releases. Code in this branch is considered production-ready.

- **develop**:  
  The main integration branch where all feature branches are merged after review and testing.

- **feature/<name>**:  
  Branches created off `develop` to implement new features or improvements.

Visual Git Tree
===============

A simplified ASCII diagram to illustrate the flow:

.. code-block:: text

       o---o---o---o---o                (master)
            \     \
             \     o---o---o---o        (develop)
              \       \     \
               \       \     o---o      (feature/awesome-feature)
                \       \
                 \       o---o          (feature/another-feature)
                  \
                   o---o---o            (Initial commits)

Workflow
========

Creating a Feature Branch
-------------------------

1. Make sure your local `develop` branch is up to date:

   .. code-block:: bash

       git checkout develop
       git pull origin develop

2. Create a new feature branch:

   .. code-block:: bash

       git checkout -b feature/<feature-name>

3. Work on your feature. Commit regularly:

   .. code-block:: bash

       git add .
       git commit -m "Add initial implementation of <feature-name>"

Rebasing onto Develop (optional but recommended)
------------------------------------------------

To keep your feature branch up to date with `develop`:

.. code-block:: bash

    git checkout feature/<feature-name>
    git fetch origin
    git rebase origin/develop

Merging Feature into Develop
----------------------------

Once your feature is complete and tested:

1. Switch to `develop`:

   .. code-block:: bash

       git checkout develop
       git pull origin develop

2. Merge the feature branch:

   .. code-block:: bash

       git merge --no-ff feature/<feature-name> -m "Merge feature <feature-name>"

3. Push the updated `develop` branch:

   .. code-block:: bash

       git push origin develop

4. (Optional) Delete the local and remote feature branch:

   .. code-block:: bash

       git branch -d feature/<feature-name>
       git push origin --delete feature/<feature-name>

Releasing to Master
-------------------

1. Make sure `develop` is tested and ready for release:

   .. code-block:: bash

       git checkout develop
       git pull origin develop

2. Merge into `master`:

   .. code-block:: bash

       git checkout master
       git pull origin master
       git merge --no-ff develop -m "Release version X.Y.Z"

3. Tag the release:

   .. code-block:: bash

       git tag -a vX.Y.Z -m "Release vX.Y.Z"
       git push origin vX.Y.Z

4. Push `master`:

   .. code-block:: bash

       git push origin master

Notes
=====

- Always keep your `develop` and `master` branches clean.
- Feature branches should only live as long as the feature is under development.
- Use descriptive names for feature branches, e.g., `feature/login-page`.