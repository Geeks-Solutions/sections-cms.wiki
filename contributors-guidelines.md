You want to provide a new section type that will become publicly available to all users ?

You are in the right place, read on to see how to get started.

### Start with a discussion

You have an idea ? go ahead in the idea categories and create a new discussion to present your idea.
If you have a preview of what you are thinking of provide it, as an image or an animated webp image (if there are some animations/effects).
To produce a webp, an easy approach is to shoot a screencast video and use a converter like https://ezgif.com/video-to-webp

It will be an opportunity to discuss if your idea is something that requires a new development or if it can be implemented by enhancing an existing section.
Sometimes you would even uncover a way of using existing sections to get to what you want

### Create an issue

If we identify your idea as something that do require a new development, you'll [create an issue](Create-a-section-to-be-used-in-the-Sections-CMS-Cloud) to describe how the view will behave and how the form for data updates will work. What are the fields required, what's the type for each field and what are validation functions that should be implemented etc...

During this phase, it's important to properly match the requirements to existing components. This will avoid you to reinvent the wheel and it will also keep the performance of your section optimal.

### Fork and develop

The issue is properly groomed and everything is clear, you can go ahead and develop your section. To do so, you'll fork this repo and work on it. Once you are done, you have to make sure your work is performant, you can assess this by producing two section pages, one which will contain one instance of your new section and another one which will contain 5 instances of it, then test the performance of these pages in lighthouse (Google Pagespeed). If the performance is above 95% you can submit a PR.

When submitting the PR it's important that you add a description for the future users of this section and attach a 10s animated webp file to showcase the essentials of your section. This will be added to the release notes we produce.
To put the relevant information when attributing this new feature to you, kindly add your name and contact information as a comment at the top of your section view component