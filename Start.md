Welcome to the programming-141-2020 wiki!

# Start

1. Checkout your group repository from [https://github.com/kipiek-ksu](https://github.com/kipiek-ksu) page.

1. Navigate to repository page, click `Code` button and copy URL provided.

1. URL has to end with `.git` like [https://github.com/kipiek-ksu/programming-141-2020.git](https://github.com/kipiek-ksu/programming-141-2020.git)

1. Navigate to PyCharm, go to `Git` -> `Clone...` (could be located under VCS tab in older version).

1. Paste URL on `Repository URL` tab; `Clone`.

1. Wait a few seconds. You have to retrieve the local copy of the group repository.

1. Having any issues check the PyCharm help [https://www.jetbrains.com/help/pycharm/set-up-a-git-repository.html#clone-repo](https://www.jetbrains.com/help/pycharm/set-up-a-git-repository.html#clone-repo)

# Workflow

## First run

1. Check `git` basics - `repository`, `branch`, `commit` terms; `checkout`, `fetch`, `pull`, `push`, `pull request`, `merge` operations meaning.

1. An individual `branch` for each student is already created. Click branches tab on bottom branches tab (`master` or `main` by default). Check you have `origin/dev-your name-your surname`.

1. This is your main branch. Click on it, next click `Checkout`. Check you have `Checked out new branch` notification. You switched to your branch.

1. Being in your main branch click on the branches tab again, click `New Branch`. Name it like `your name-your surname-lab-1`.

1. Check you have a new branch selected. Next changes you `commit` will be committed to this branch, not main one.

1. An individual `folder` for each student is already created. Check `labs/your name-your surname` folder exists.

1. Your folder may already contain an empty `__init__.py` file, don't pay attention for now. Just assume that it is a special kind of folder, we will use this in the future. 

1. Right click on your folder, `New` - `Python Package`; name it like `lab_1`. Chek that new folder also contains `__init__.py` file.

1. Do the same inside `lab` folder, name inner package like `task_1`.

1. Do task of your lab in these folders. Usually task suppose you will put your code in one or more `.py` files. Sometimes you have to create extra files, OR your program will create some files as a result.

1. Find `Commit` tab in PyCharm. It could be on your left side. Open tab.

1. In the `Default Changelist` check all the files you created for lab. Do not check some config, tmp files, or your program results.

1. Recheck your code. Check it fits code styles recommended, does not contain errors etc.

1. Add some `Commit message` above `Commit` and `Commit and Push...` buttons.

1. Check you configured `git` to use your name and email (click the gear `⚙` icon above commit message field).

1. In the `Author` field start to type your name, choice purposed by PyCharm. You have to be asked to configure these on first commit. Author have to look like `Name Surname <mail@example.com>`.

1. Click `Commit` button.

1. Click `Git` tab in the bottom left corner.

1. Check you have your commit on the top of commit history. It will be labeled with yellow and green flags. Hover mouse on them and check their meaning.

1. Click `Push` button. Ot may be hidden in the `Git` top menu.

1. Wait for a few seconds (you will be notified). Check your commit flags again. Now it has to be in both `your-branch` and in `origin/your-branch`.

1. After you finished whole lab or at least one task you could send a `pull request` for your changes being `merge`.

1. Navigate to the repository page (like [https://github.com/kipiek-ksu/programming-141-2020](https://github.com/kipiek-ksu/programming-141-2020))

1. Navigate to `Pull requests` tab.

1. Click `New pull request` button.

1. Choice your main branch (`base`) and your task branch (`compare`). Check you see all the code (changes) you prepared. In the case you do not see your task branch re-check that you pushed it.

1. Click `Create pull request`.

1. As soon as your pull request sent, you will see all further progress on its page.

1. Await for `approve`, questions or requests for an update. As soon as your pull request approved and merged, your task is successfully evaluated. 

## Short description

_For ones successfully done **First run** or familiar with a git._

1. Checkout `origin/dev-your name-your surname` branch.

1. Create `your name-your surname-lab-X` branch. You could suffix it with any other important keywords, like `-fix` or `-update`.

1. Do all the tasks needed in `labs/your name-your surname/lab_X/task_Y` folders.

1. Commit&Push.

1. Send pull request from `your name-your surname-lab-X` to `origin/dev-your name-your surname`.

1. React on comments on pull request page.

1. Await approve and merge.

1. **PROFIT!**
