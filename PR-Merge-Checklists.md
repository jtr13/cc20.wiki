## 1. Check branch

PR should be submitted from a **non-master** branch.

<img src="https://github.com/sallytt22/myrepo/blob/main/1.png" width="800">
<br/>

If PR was submitted from the **master** branch, you can link to this explanation of what to do to fix it: 

https://edav.info/github#fixing-mistakes.

<br/>
<img src="https://github.com/sallytt22/myrepo/blob/main/2.png" width="800">



<br/>

## 2. Check `.Rmd` file



###  2.1 Access PR's branch
<img src="https://github.com/sallytt22/myrepo/blob/main/3.png" width="800">
<br/><br/>
<img src="https://github.com/sallytt22/myrepo/blob/main/4.png" width="800">
<br/><br/>

### 2.2 Check `.Rmd` file format 
- Each group can only submit ONE `Rmd` file.
- The `.rmd` file should be put into the root directory on the branch. 
<img src="https://github.com/tracy3057/cc20_wiki/blob/master/IntroRMD_1.png" width="800">
<br/><br/>

- Project name should be the same as the root directory name of the branch, and should be words only and joined with underscores, no white space. All letters must be lowercase.
- No YAML header including the --- line.
- The second line should be blank, followed by your name(s).
- The first line starts with a **single hashtag `#`**, followed by a **single whitespace**, and then the title.
- If contributors have included a setup chunk in `.Rmd` file, please notify them to remove the label setup in the chunk.
<br/>i.e. use `{r, include=FALSE}` instead of `{r setup, include=FALSE}`.
<br/>[See sample `.Rmd`](https://github.com/jtr13/cc20/blob/master/sample_project.Rmd)


### 2.3 Check additional resources
- All the additional resources should be put in resources/<project_name>/ only.
- Remind contributors of a possibility of path change in their .rmd files when `resources/<project_name>/` is created.
<br/>i.e. the reference path should be in this format: `![Test Photo](resources/sample_project/election.jpg)`

### 2.4 Request a change if `.Rmd` file is invalid
- Instruction cited from [cc19-Wiki](https://github.com/jtr13/cc19/wiki/Tutorial-for-maintainers) **2.2.1 Request a change**

<br/> 

## 3. Update `_bookdown.yml`

### 3.1 Add files names to `_bookdown.yml` in PR's `branch`
- Go back to the pull request page in [jtr13/cc20](https://github.com/jtr13/cc20).
- Open the `_bookdown.yml` file.
- Add the names of `.rmd` file after rmd_files.
<br/>i.e. `rmd_files['file1.rmd','file2.rmd']`
<img src="https://github.com/tracy3057/cc20_wiki/blob/master/yml_1.png" width="800">
<br/><br/>

- Save the edited version.

### 3.2 Add chapter names to `.rmd` for every first article in each chapter (Chapter Organization)
For every first article of each chapter, you need to add the chapter name on the top of the `.rmd` file, then propose changes. The example is like this.
<img src="https://github.com/tracy3057/cc20_wiki/blob/master/chap_1.png" width="800">
<br/><br/>

## 4 Merge `branch` into `jtr13:master` and resolve conflicts
After you finish all the checks and get the qualified files, we can merge the `branch` to `jtr13:master`. 

There are two more things we need to do for merging the `branch`.

### 4.1 Resolve conflicts.
<br/>When there are conflicts between files in `jtr13:master` and `branch`, conflicts will occur. The conflicts look like this.
<img src="https://docs.github.com/assets/images/help/pull_requests/view-merge-conflict-with-markers.png" width="800">
<br/><br/>
<br/>Figure source: https://docs.github.com/assets/images/help/pull_requests/view-merge-conflict-with-markers.png
<br/>To resolve the conflicts, you just need to **delete** the lines with `<<<<<<< xxxx`, `=======` and `>>>>>>>> master`.

### 4.2 Merge PR and Leave comments.

Now comes the final step. We go back to the pull request page in [jtr13/cc20](https://github.com/jtr13/cc20) again.
<br/> Leave comments for congratulations 🎉 and then click on the green button for merge.
<br/> 


