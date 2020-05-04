## Current Tools
* Github for code hosting
* Microsoft Azure for deployment
* Travis CI for continuous integration

Initially, we planned to use Google Cloud Platform, but ran into issues integrating it with our MERN-based application. We were able to find success by using Microsoft Azure in place of Google Cloud Platform, mostly because there was very clear documentation and it integrates well with MongoDB, which we didn't have luck with in GCP.

We use TravisCI as our continuous integration tool. Both of our protected branches in GitHub require TravisCI build checks to pass before anything can be merged into either the beta or production environments.