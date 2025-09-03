# Lab 1 - Basic Git Operations

In this lab you will explore the basics of Git and GitLab. Git is a version control system. GitLab is a Git-based repository platform where you can store your projects.

## Step 1 - Create your GitLab Project

### 1.1

In your web browser, navigate to the Control VM GitLab: `https://<CONTROL_VM_IP>`. Log in with the credentials provided on the training page.

### 1.2

Click on the `+` icon, select `New project/repository`, `Create blank project`.

### 1.3 

As a project name, use "AAC Lab <YOUR_NAME>". Select the user ID `lab` as the namespace. Please note, the URL of your project will be `https://<CONTROL_VM_IP>/lab/aac-lab-<YOUR_NAME>`.

### 1.4

Click on `Create project`. You have now successfully created your GitLab project.

## Step 2 - Download your Project

In this step you will download or copy your project from GitLab to your automation host.

### 2.1

In your browser, from the `Code` drop down menu, click on `Copy URL` next to `Clone with HTTPS`.

### 2.2

On your automation host, configure Git to store your credentials, and disable SSL certificate verification:

````
git config --global credential.helper store
git config --global http.sslverify false
````

### 2.3

Use the `git clone` command, and paste the URL copied in step 2.1. Example:

````
git clone https://10.50.202.88/lab/aac-lab-<YOUR_NAME>.git
````

You now have a local copy of your Git project.

### 2.4

Move to the directory of your project:

````
cd aac-lab-<YOUR_NAME>
````

## Step 3 - Update Content

### 3.1

Create a new file named for example "file1.txt".

````
touch file1.txt
````

### 3.2

Using your preferred editor, for example VIM or Visual Studio Code, open the file and add some sample text. Once your are done, save your file.

### 3.3

Verify the status of your file:

````
git status
````

As you can see, your new file is in your working directory, but it is not yet tracked by Git. Add it to the Git staging area. The `git add` command promotes pending changes from the working directory to the git staging area. The staging area is an intermediate buffer between the working directory and the repository.

````
git add file1.txt
````

Review the status again. You will see your file is now tracked by Git, and has been added to the changes to be committed.

## Step 4 - Commit Changes

### 4.1

Commit the new file to the repository using the `git commit` command. Add a meaningful commit message using the `-m "commit message"` option.

````
git commit -m "Add file 1"
````

### 4.2

Verify the status again.

````
git status
````

## Step 5 - Upload Changes

You have added the new file to your local repository. However, it's still local to your automation host. It's not visible in the remote repository on GitLab yet.

### 5.1

Upload your change to the remote repository. The `git push` command is used to upload local repository content to a remote repository. Pushing is how you transfer commits from your local to a remote repository.

````
git push
````

### 5.2

On GitLab, validate the new file appears in the remote repository on GitLab. You may need to refresh the browser. 
