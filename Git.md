# Git

1. [Introduction](#introduction)
   1. [What is Version Control?](#what-is-version-control)
   1. [What is Git?](#what-is-git)
1. [Setup](#setup)
   1. [Installation](#installation)
   1. [Verification](#verification)
   1. [Configuring](#configuring)
1. [Terminology](#terminology)
2. [Architecture](#architecture)

## Introduction

### What is Version Control?
> Version control, also known as source control, is the practice of tracking and managing changes to software code.
### What is Git?
> Git is a free and open-source distributed version control system. It is designed to handle everything from small to very large projects with speed and efficiency.

## Setup
### Installation
> Different software can be installed on different operating systems.  
 * On Mac, Linux, and centOs operating systems we can use their [package managers](#package-managers) to install software.  We need to use [`sudo`](#sudo) to execute these commands 
   * Mac : `sudo brew install git`
   * Linux: `sudo apt install git`
   * centOS: `sudo yum install git`
 * Windows: On widows download git from <https://git-scm.com/downloads> and click on installer and follow instructions to finish the installation.
> Note: Follow [Installations](#) to get more details about installations in general for different operating systems
### Verification
> To verify whether the installation run below command and check the output:
   `git --version`

### Configuring
> To track who made the change git identifies the users by their identity.  A user is identified by his __name__ and __email__.
Run the below commands to configure the identity:   

   * Syntax:   


      ` git configure user.name "<Name>"`  


      ` git configure user.email "<Email>"`  


  * Example:   


    ` git configure user.name "Deepak Reddy Sama"`    


    ` git configure user.email "deepak.sama26@gmail.com"`  


  **Note:** To configure for all the projects, use `--global` in the above command.  Ex. `git configure --global user.name "Deepak"`

 ## Terminology
* Commit : 
* Head
## Architecture
![Architecture](https://github.com/swapnanimmala/knowledge/blob/main/git_architecture.png)
