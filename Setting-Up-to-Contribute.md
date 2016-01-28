
## Overview

Contributors to _Ainneve_ collaborate on the code base using **git**, hosted on **Github** for version control.

Since you are reading this wiki hosted on Github, you are clearly aware of the _Ainneve_ and _Evennia_ Github repositories. However, for those who haven't contributed to a project on Github before, there can be a bit of a learning curve to get set up and ready to submit contributions. This document is meant as a quick-start overview to setting up to work on _Ainneve_.

1. Confirm _Evennia_ installation
2. Fork the _Ainneve_ project into your Github account
5. Work in feature branches
6. Submit your work to _Ainneve_ in a Pull Request

All contributors should read the very fine [Setting Up a Git Environment for Coding](https://github.com/evennia/evennia/wiki/Version%20Control) page in the _Evennia_ wiki. The steps outlined within apply to **Builders** and **Coders** alike, and are nearly the same for contributing to either _Ainneve_ or _Evennia_.

## Steps

Many of the steps described here are very similar to those covered in _Evennia's_ [Developer Central](https://github.com/evennia/evennia/wiki/Developer-Central) wiki pages, but using the _Ainneve_ github repository instead of _Evennia_.

### 1. Confirm _Evennia_ Installation

We assume that folks who have read this far about Ainneve have gone through the process of installing _Evennia_ as described on the [Getting Started](https://github.com/evennia/evennia/wiki/Getting%20Started) wiki page.

However, when following the instructions on that page, it is not necessary to go beyond **step 9** in the quick start section. Steps 10-14 do not apply when working with _Ainneve,_ because we will be cloning the game directory instead of creating a new one.

### 2. Fork the _Ainneve_ Project

Follow the **steps 1-3** in the [Forking Evennia](https://github.com/evennia/evennia/wiki/Version%20Control#forking-evennia) section of the version control page, but substituting the URL of the _Ainneve_ repository (`https://github.com/evennia/ainneve.git`) in place of _Evennia's_.

### 3. Work in feature branches

Contributions should always be submitted within a feature or work branch as described on the [Making A Work Branch](https://github.com/evennia/evennia/wiki/Version%20Control#making-a-work-branch) page. It is best not to create pull requests from the _master_ of your fork.

### 4. Submit Pull Requests

If your environment is set up correctly in step 2 above, Github will automatically select the _Ainneve_ master as the merge target when you create a pull request. 

A pull request is the beginning of a conversation about the change and a review of the code. Others may pull down your code to test it locally and find problems or make suggestions. You may be asked to write tests or documentation for the code you're submitting. We hope contributors take this process as an opportunity to learn and improve their knowledge and skills through feedback.
