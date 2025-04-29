# Introduction

To create a section to be used in the Sections CMS cloud there is a process to follow to make sure the section is created as expected and meets are needs.
The process is divided into two parts, which will be described in this document.

## Process part 1 : Section Definition and Initial Integration

**1. Define the Section**

- [ ] Define the purpose of the section (what it will be used for).
- [ ] Define the functionality required from the section.
- [ ] Identify and specify the content fields needed in the section form to support all intended functionalities.

**2. Plan and Track the Work**

- [ ] Create a Github issue detailing:

     - [ ] The purpose and expected behavior of the section.
     - [ ] All necessary specifications and content fields.
     - [ ] Acceptance criteria for testing.

**3. Implement the Section**

- [ ] Implement the section in the Sections CMS GitHub repository.
- [ ] Ensure components remain layout-agnostic and reusable across contexts.
- [ ] Avoid using any region-specific code or CSS inside components, as they should not depend on the regions they’re added to.
- [ ] Respect layout constraints: components should support a minimum region width of 240px.
- [ ] Write automated tests for the section's core functionalities.
- [ ] Integrate the section into the Sections CMS Cloud by submitting a merge request that includes the new component.

**4. Test the sections**

- [ ] Perform functional testing of the section in the cloud environment, including:

     - [ ] General functionality
     - [ ] Compatibility with different layouts
     - [ ] Rendering across various regions within a layout
     - [ ] Mobile responsiveness

**5. Handle Feedback**

- [ ] Gather feedback from the tests.
- [ ] Apply necessary fixes based on the feedback.
- [ ] Integrate the fixes into the cloud (via another merge request, if needed).
- [ ] Repeat the tests to validate the applied fixes.

**6. Final Validation**

- [ ] Once the section is approved, record a demo video.
- [ ] Share the demo video with the product owner for final validation.

## Process Part 2: Performance Testing

**1. Run Performance Tests Using PageSpeed Insights**

- [ ] Test the new section's performance under two scenarios:
* A page with the section included once
* A page with the section included five times
- [ ] Perform tests for both mobile and desktop.

**2. Analyze Results and Take Action Based on Score Ranges**

🟥 If performance is below 85% (mobile or desktop):

- [ ] Create a QA issue.
- [ ] The developer must:
* Optimize the section to improve performance within the Sections CMS GitHub repository.
* Integrate the fixes into the Sections CMS Cloud.
- [ ] Run performance tests again to validate the improvements.

🟧 If performance is between 85% and 95% (mobile or desktop):

- [ ] Create a QA issue.
- [ ] Performance is acceptable for release

🟩 If performance is above 95% (mobile and desktop):

- [ ] No QA issue is needed.
- [ ] The section is considered validated for release.

## Part 3: Final Validation and Publication

Once the section is validated (performance, functionality, and visual rendering):

1. If the Section Is Public:

- [ ] Synchronise the Sections CMS library with the new section.
- [ ] Update the Section Types documentation to include the new section and its details.
- [ ] Update the release notes to reflect the addition of the new section and any relevant changes.





