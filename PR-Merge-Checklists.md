## 1. Check branch

PR should be submitted from a **non-master** branch.

<img src="https://github.com/sallytt22/myrepo/blob/main/1.png" width="800">
<br/><br/>
If PR was submitted from **master** branch, you can link to this explanation of what to do to fix it: 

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
- The .rmd file should be put into the root directory on the branch. 
<img src="https://github.com/tracy3057/cc20_wiki/blob/master/IntroRMD_1.png" width="800">
<br/><br/>
- Project name should be the same as the root directory name on the branch, and should be words only and joined with underscores, no white space. All letters must be lowercase.
- No YAML header including the --- line.
- The second line should be blank, followed by your name(s).
- The first line starts with a **single hashtag `#`**, followed by a **single whitespace**, and then the title.
- If contributors have included a setup chunk in `.Rmd` file, please notify them to remove the label setup in the chunk 
<br/>i.e. use `{r, include=FALSE}` instead of `{r setup, include=FALSE}`.

<br/>[See sample `.Rmd`](https://github.com/jtr13/cc20/blob/master/sample_project.Rmd)


### 2.3 Check additional resources
- All the additional resources should be put in resources/<project_name>/ only.
- Remind contributors of a possibility of path change in their .rmd files when `resources/<project_name>/` is created.


### 2.4 Request a change if `.Rmd` file is invalid
- Instruction cited from [cc19-Wiki](https://github.com/jtr13/cc19/wiki/Tutorial-for-maintainers) **2.2.1 Request a change**



<br/> 

## 3. Update `_bookdown.yml`

### 3.1 Add chapter to `_bookdown.yml` in PR's `branch`
back to pull request in jtr13/cc20

### 3.2 Merge `jtr13:master` into `branch` (Conflicts may occur)

### 3.3 Resolve conflicts



<br/> 

## 4. Merge PR and leave a comment

