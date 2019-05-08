When a PR involves changes to the UI, please attach screenshots or GIFs. Though 
Each PR is deployed on netlify, it is time-consuming to actually visit the deployment as it is really slow. 

When a PR involves changes to features which need to be tested in order to review them while requesting the review, give the complete link of the test event or session or speaker created on the test deployment. All the PRs which are deployed on the frontend, use a common server instance, hence the data is consistent across them. This way, the reviewer can directly jump to the area of the app to which you made changes too.

Do not isolate yourself from the server if you started out contributing to the frontend or vice-versa. You need to work with both of them closely, in order to successfully develop new features. 

For pull requests on the frontend, which require something to be merged on the server before they can be tested, do not ask for reviews until the server PR is merged.

Never ask for a review on a piece of code if it does not work for you locally.

