## Table of Contents
- [Introduction](#introduction)
- [Skills Covered](#skills-covered)
- [Scenario](#scenario)
- [Procedure](#procedure)
  - [Stage 1: Figure out the root cause of the issue and which files are affected](#stage-1-figure-out-the-root-cause-of-the-issue-and-which-files-are-affected)
  - [Stage 2: Make the changes](#stage-2-make-the-changes)
  - [Stage 3: Verify that your changes are correct](#stage-3-verify-that-your-changes-are-correct)
- [Conclusion](#conclusion)
  - [We Value Your Feedback](#we-value-your-feedback)

## Introduction

This tutorial guides you through making a simple UI change on the Oppia website. Specifically, we'll update the text on the top of the About page from "Empowering learners around the globe" to "Learning for everyone, everywhere".

## Skills Covered

1. Figuring out which file(s) in the codebase to modify.
2. Understanding how to work with internationalization (i18n) keys.
3. Manually testing changes in both English and another language.

## Scenario

The UX writing team has filed a request on GitHub asking to update the text on the top of the About page. Let's proceed step by step.

## Procedure

*The following steps illustrate how a developer might tackle this issue. Try following this tutorial step-by-step on your local machine! This will give you a better sense of how to tackle other similar issues in the codebase.*

**Important:**
*When you see a “question box”, stop and try to figure out the answer on your own before reading ahead. You will learn more if you try to figure out your own answer to the question first!*

### Stage 1: Figure out the root cause of the issue and which files are affected.

**Setup:**
Start your local Oppia server. If you haven’t installed Oppia on your local machine, please follow the steps in [this wiki page](https://github.com/oppia/oppia/wiki/Installing-Oppia).

**Identify the Element:**
When the server is started, it navigates to the home page by default. Since the changes have to be done in the About page, let’s head to the About page at localhost:8181/about.

<img src="images/tutorial-1/HomePage.png" alt="Practice 1 Image">

> [!IMPORTANT]
> Practice 1:
> Load the /about page on your machine following the instructions above. It should look different from the screenshot above.
>
> Can you find the "Empowering learners around the globe" text that needs to be changed? Take a moment to locate it before moving forward.

The About page opens up. Now, you need to figure out which section needs to be changed. If you look carefully, you can find the text to be modified ("Empowering learners around the globe") as the main heading of the first banner at the top of the About page. 


You have now successfully identified the section that needs to be modified. Next, let’s figure out what part of the codebase needs to be altered, to achieve our target. To do so, you will be using [browser developer tools](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Tools_and_setup/What_are_browser_developer_tools), preferably Chrome.

> [!IMPORTANT]
> Practice 2:
> On the About page, right-click on the "Empowering learners around the globe" text on the About page and select "Inspect." This action will open the Developer Tools and highlight the relevant HTML section.
>
> Can you find the HTML code that corresponds to this text? Look for "Empowering learners around the globe" in the HTML code (you might need to expand some elements).
> <img src="images/tutorial-1/devConsole.png" alt="Practice 4 Image">

You’ll see a highlighted code that looks like `<h2 class="oppia-about-hero-title e2e-test-about-us-title">Empowering learners around the globe</h2>`. This code represents the text you want to change.

<img src="images/tutorial-1/devConsoleCropped.png" alt="Practice 4 Image">

Now, let’s find the file on your computer so that you can make the necessary changes.

> [!IMPORTANT]
> Practice 3:
> Open your code editor (such as VS Code). Search for the file that contains the class name "oppia-about-hero-title". Can you identify the specific file where this text is stored?
>
> Hint: To streamline your search, focus on HTML files as they commonly contain HTML classes. Use the editor's search functionality to narrow down the files containing this class. (Refer to the documentation for your editor if you don’t know how to do this – being able to use your tools efficiently is important!)

You’ll likely find it in a file named about-page.component.html.

<img src="images/tutorial-1/searchVsCode.png" alt="Practice 4 Image">

### Stage 2: Make the changes

**Understanding i18n Keys:**
In the code file you found, look for a line similar to `<h2 class="oppia-about-hero-title e2e-test-about-us-title">{{ 'I18N_ABOUT_PAGE_HERO_SECTION_TITLE' | translate }}</h2>`. This line indicates that the text is fetched from an [internationalization (i18n)](https://angular.io/guide/i18n-overview) key named I18N_ABOUT_PAGE_HERO_SECTION_TITLE. These keys help Oppia manage translations for different languages – the key is substituted with the relevant language’s text at runtime.

**Making Changes:**
To change the text, locate the i18n file or section that contains `I18N_ABOUT_PAGE_HERO_SECTION_TITLE`. This is where you’ll find the text "Empowering learners around the globe".

<img src="images/tutorial-1/searchI18nKey.png" alt="Practice 6 Image">

> [!IMPORTANT]
> Practice 4:
> Search for the I18N_ABOUT_PAGE_HERO_SECTION_TITLE key. You’ll get a lot of results for this. Can you find the file which contains the english translations?

When you search for the I18N_ABOUT_PAGE_HERO_SECTION_TITLE key, you'll find several files in different languages. In general, when making PRs we update the English strings and let translators handle the other languages through translatewiki (which we will discuss later). So, we should focus on the en.json file, which contains the translations for Oppia in English.

Open the en.json file. Inside, you’ll see multiple i18n keys and their respective translated strings. Look for the key I18N_ABOUT_PAGE_HERO_SECTION_TITLE. Currently, it should be assigned to the text "Empowering learners around the globe".

> [!IMPORTANT]
> Practice 5:
> Now that you know which key-value pair needs to be altered to get the result, can you change the text from "Empowering learners around the globe" to "Learning for everyone, everywhere"?

Change the value of the key I18N_ABOUT_PAGE_HERO_SECTION_TITLE from "Empowering learners around the globe" to "Learning for everyone, everywhere". Ensure that the syntax and formatting in the file remain intact while making this change. 

<img src="images/tutorial-1/finalChangesInVsCode.png" alt="Practice 6 Image">

> **Note**: When you change en.json and check in the changes, Translatewiki (the service we use for translating) pulls the changes and automatically handles retranslation of the content. This all happens behind the scenes, and you don’t need to do anything besides submitting the PR with the English-language changes. If a language doesn’t have translations yet, then the text shown will default to the English version. See the following Oppia Wiki pages to understand I18N development at Oppia.
> - [Adding new translations for i18n](https://github.com/oppia/oppia/wiki/Adding-new-translations-for-i18n#contributing-translations-to-oppia)
> - [How to develop for i18n](https://github.com/oppia/oppia/wiki/How-to-develop-for-i18n)

### Stage 3: Verify that your changes are correct

**Testing:**
Open your local Oppia instance and go to the About page. Check that the text now displays as "Learning for everyone, everywhere" instead of the original text, when the selected language is English.

<img src="images/tutorial-1/finalChangesAboutPage.png" alt="Practice 6 Image">

If you’d like to see I18N in action, then change I18N keys in a different language too.

> [!IMPORTANT]
> Practice 6:
> Try changing the value for the key ` I18N_ABOUT_PAGE_HERO_SECTION_TITLE` in some other language file, say Hindi.
> Change the value to anything, for instance `Getting Started in Hindi`.
>
> Now, navigate to the ‘/about’ page in your local server. Change the language of the website from English to 
> Hindi.  Do you see the text `Getting Started in Hindi` ?

## Conclusion

Congratulations on completing this tutorial!

You’ve successfully made a UI change, covering essential steps for contributing to Oppia’s frontend. Through this process, you’ve learned how to navigate the codebase, work with i18n keys, and test your changes effectively to ensure quality.

The skills you’ve practiced—like identifying the right files to modify and understanding internationalization—form a strong foundation for handling more complex tasks in the future. Keep building on these skills, exploring the codebase, and contributing to Oppia!

### We Value Your Feedback

Did you find this tutorial useful? Or, did you encounter any issues or find things hard to grasp? Let us know by opening a discussion on [GitHub Discussions](https://github.com/oppia/oppia/discussions/new?category=tutorial-feedback). We would be happy to help you and make improvements as needed!
