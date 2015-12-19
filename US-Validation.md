User Story Validation
=====================

[Link to Trello](https://trello.com/b/DvdezcQq/8thwonderlandv5)

Trello
------

When a developer ends his tasks, he pulls the Trello card from "US in progress" to "US to validate".

The tester have then to check each acceptance test on his machine (in the absence of a release server), described below in the **Git** section.

Once the acceptance test is checked, the tester must check the associated checkbox on the Trello card.

If all the acceptance tests are checked, the tester can pull the card to "US to deploy".

Then, the developement team will deploy the code on the production server.

Git
------

To pull the code to your machine, you have to go to your local repository containing the application.

```bash
cd 8thWonderland
```

Then you have to go on the *develop* branch and pull the recently merged code :

```bash
git checkout develop
# If Git says it doesn't know this branch, perform "*git fetch*" and try again"
git pull origin develop
```

Now you have the code. If the database schema was change, you will need to erase the base and reload SQL files located in the ``./dump`` folder.

If there is new configuration values, please copy them from ``./src/8thWonderland/Application/config/config.json.dist`` to ``./src/8thWonderland/Application/config/config.json``.

The developer will tell the tester if there is new configuration or database schema updates on the Trello card.

Do not hesitate to contact the US developers if a test is broken or if you can't install the local repository.