## Developer guidelines for GSoC and Internship Students

1. When a PR involves changes to the UI, please attach screenshots or GIFs. Though each PR is deployed on netlify, it is time-consuming to actually visit the deployment as it is really slow. 

2. When a PR involves changes to features which need to be tested in order to review them while requesting the review, give the complete link of the test event or session or speaker created on the test deployment. All the PRs which are deployed on the frontend, use a common server instance, hence the data is consistent across them. This way, the reviewer can directly jump to the area of the app to which you made changes too.

3. Do not isolate yourself from the server if you started out contributing to the frontend or vice-versa. You need to work with both of them closely, in order to successfully develop new features. 

4. For pull requests on the frontend, which require something to be merged on the server before they can be tested, do not ask for reviews until the server PR is merged.

5. Never ask for a review on a piece of code if it does not work for you locally.

6. Send SCRUMS daily, and in the format mentioned in the FOSSASIA onboarding guidelines.

7. Each student should review other's PR and catch as many bugs as possible.
