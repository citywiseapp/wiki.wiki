# The tools we use at Citywise

## Github

### What we use Github for
* Code repository
* Code reviews
* Wiki
* Task management

### How we implement new features

When working on a new feature, follow this procedure:

* The first starting point is always an issue. When bugs or feature requests are identified, they are filed by any team member as an issue. Every issue has an automatically generated issue ID (IID)
* Clone the latest version of main branch locally to your machine
* Create a branch with the name IID-YourAwesomeFeature, where IID is the ID of the issue you will work on
* Write readable and maintainable code
* Check if a maturer version of main branch has become available and **locally** merge it to your feature branch. Fix any occurring issues.
* Once you have achieved code maturity to a level that you would want to merge your feature branch back into main, push your feature branch to Github and file a pull request.
* The product manager in charge, will review your pull request and merge it to the main branch, if appropriate

### More insight on how we use Github

* We use the [Shared Repository Model](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-collaborative-development-models). 
* Understand branches name convention
https://gist.github.com/digitaljhelms/4287848
* Unterstand workflow
https://guides.github.com/introduction/flow/

### Citywise Repositories
* Mobile: Dart code for the Citywise Flutter App (iOS and Android)
* Web: Dart code for the Citywise Flutter website (https://citywise.app)
* Backend: TypeScript code for Firebase node.js Cloud Functions
	
Depending on your assignment, you will have access to one or more of our repositories
	
## Code Editor
VSCode is the recommended code editor. Sophisticated tooling is available for VSCode to work with our Tech-Stack, in particular Flutter and Node.js.

Recommended extensions
* dart
* flutter
* javascript and typescript (MS)
