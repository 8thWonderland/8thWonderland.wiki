US Developement
===============

Create your repository
----------------------

Unless you're already a part of our development team, you will have to fork the repository to work on.

When your work is done, you will be able to make a Merge Request from your fork to the develop branch of this repository.

Develop a feature
-----------------

Issues are created for each User Story ready to be produced on Trello

When you want to develop a feature, you will have to assign yourself to the associated issue.

Then, with Git, update your develop branch with the latest distant version of the code :

```shell
git checkout develop
git pull origin develop
```

You are now able to create your own branch.

In a matter of efficiency, please name your branch in the following way : 

``feature/{ISSUE-ID}/{name of your branch}``

It will be easier to recognize your work with this workflow.

When your work is done, push it to your repository :

```shell
git push origin HEAD
```

When its done, create a merge request from your repository branch to the ``develop`` branch of the 8thWonderland repository.

Automatic checks will be done, and then a member of the development team will validate your work with Trello, checking that it corresponds to what was specified.

Join the team
-------------

If you are interested in joining the developement team, you will be able to ask to join after a Merge Request.

You can work on the project whenever you want, no one will annoy you if you don't code on it regularly.