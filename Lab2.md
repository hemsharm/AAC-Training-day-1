# Lab 2 - Git Branches

Git supports the concept of branching. A branch is an isolated line of development. Branches allow to work on multiple developments or changes in parallel, and to test and review changes before they are integrated in the main branch and applied.

In AAC, the main branch reflects the current configuration. A feature branch may reflect a configuration change due to a service request.

This lab is based on Lab 1. You will use the same project you have created in Lab 1.

## Step 1 - Create Feature Branch

### 1.1

Identify the your current branch:

````
git branch
````

As you can see, you have been working on the main so far.

### 1.2 

Create a new branch for a configuration change. Please note, "feature1" is just a name. You could also name it for example "service-request-2024-9876" according to your naming conventions.

````
git branch feature1
````

### 1.3

Switch to the new branch using the `git checkout` command:

````
git checkout feature1
````

Verify your current branch again.

````
git branch
````

## Step 2 - Update Content

### 2.1

Create a second file, for example named "file2.txt" with some text.

### 2.2 

Add file 2 to the staging area.

### 2.3

Commit your change with a meaningful commit message.

## Step 3 - Upload Changes

So far you have created a new branch locally. This new branch does not exist yet for your remote repository on GitLab. 

### 3.1

Create the feature branch on the remote repository, set it as upstream, and push your change:

````
git push --set-upstream origin feature1
````

### 3.2

In your browser, navigate to the Control VM GitLab: `https://<CONTROL_VM_IP>`. If you have your project open already, you may need to refresh the page. By default, GitLab displays the main branch. Notice that you do not see file 2 yet, because it is not in the main branch.

### 3.3

From the branch drop down menu currently showing `main`, select your feature branch. Notice that you now see both file 1 and file 2.

## Step 4 - Create Merge Request

So far, your latest change resides in the feature branch only. This allows for testing and review before finally applying it to your infrastructure. Integrating changes from a branch into another branch is called merging.

### 4.1

In the GitLab GUI, select `Merge requests`, `New merge request`, with your feature branch as the source branch. The target branch should be `main`. Click on `Compare branches and continue`.

### 4.2

Add a meaningful title like "Add feature 1". Click on `Changes` at the bottom and review the changes that will be merged. Click on `Create merge requst`.

You have now created a merge request (MR).

## Step 5 - Merge Feature Branch

In an AAC workflow with CI/CD integration, a merge request will typically trigger a MR pipeline with some validations. Once the MR pipeline has passed, the MR will be reviewed and approved by one of the maintainers of the repository.

### 5.1

In this lab, you will merge your MR yourself. Click on `Merge`.

### 5.2

Navigate back to the `Repository`. Verify that file 2 is now included in the main branch. Click on the branch drop down menu. Notice that your feature branch has been deleted.

## Step 6 - Update Local Main Branch

So far the merge has happened on the remote repository on GitLab only. In the local copy of your project, the main branch does not have the merge yet.

### 6.1

Switch to the main branch.

````
git checkout main
````

### 6.2

Download the change to your local main branch, so that the remote repository and your local repository are in sync again.

````
git pull
````
