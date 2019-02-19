# Welcome to the JAMstack_AWS_Gatsby_App wiki!


## **JAMstack App with Gatsby and AWS Amplify Framework**
***



![logo](https://cdn-images-1.medium.com/max/2600/1*LjvPx1yUPiA90xr_eSjV3Q.png)[![version](https://img.shields.io/github/release-pre/GhettoGeek/JAMstack_AWS_Gatsby_App.svg?style=popout-square)](https://github.com/GhettoGeek/JAMstack_AWS_Gatsby_App/)![npm version](https://img.shields.io/npm/v/npm.svg?style=popout-square)


***

+ This is a blog application that uses JAMstack featuring tools such as Gatsby for (static site generation); GraphQL, AWS Amplify and AWS Cognito (to set up authentication); AWS AppSync (to create powerful APIs that will let you do all sorts of amazing things with your apps;  AWS Amplify Console (to build and deploy the app), and making it available to the world using AWS’s global CDN, Amazon CloudFront.

***


## 🚩Table of Contents
1. [Introduction](https://github.com/GhettoGeek/JAMstack_AWS_Gatsby_App/wiki/_Introduction)



***
**Introduction:**


JAMStack is a real paradigm shift. The website being served to the visitor becomes, more than ever, a shell in which services, whether self-hosted or third parties, are dynamically injected. It is even possible to rely on several services for the same purpose and switch to a fallback if the main service is not available.


#### JAMstack...What is it?   **JavaScript + APIs (re-usable) + Markup**
> “Modern web development architecture based on client-side JavaScript, reusable APIs, and prebuilt Markup.” – JAMstack.org

Pioneered by companies like Netlify, who specialize in hosting static sites and up selling optional services like authentication, forms, and serverless functions.

* There are no prescribed technologies aside from JavaScript.
* Defined more by what it’s NOT

* _Challenges include:_ Permissions, Real-Time Persistence, User Friendly Admin-y things...



#### The 'J' in JAMstack
##### JavaScript 
* Client-Side JS focus (though the tools you use to build will likely be different).
* Framework agnostic, even works with vanilla JavaScript.
No server side rendering, in fact no server side at all!
* Authentication is handled outside the app, like an API.

#### ...& the 'A'
##### APIs > 
* All server-side processes or persistence are abstracted into APIs.
* All APIs are accessed over HTTPS from the JS.
* Treat your own server-side components as 3p.


#### ...& then 'M'
##### Markup >
* Templated markup should be prebuilt at deploy time.
* Usually using a site generator or build tool.


#### Why is this a thing?
* Because static sites have gotten more powerful
* Progressive Web Apps (PWA)
* Better front end tools/frameworks like Babel, React, or Vue.
* More and more SAAS and Cloud components commoditizing services, such as 'Let’s Encrypt' for SSL/TLS certificates, Stripe for payments, the various OAuth services offered by companies like Google or Facebook, and webhooks.

### Why JAMStack?
-Can’t beat web performance via static files/CDN.
-Cheaper scaling and hosting because scaling and hosting equal CDNs.
-Perfect for side projects!
-Better Developer experience.
-Loose coupling.
-Targeted coding and debugging.
-Simpler, less stuff to learn and maintain.
-Security
-Compare a JAMstack security footprint to your LAMP security footprint (patches, credentials, open ports, etc.)

### **Best Practices:**
-The app should be distributed on a CDN.
-The more app/content on the edges, the better the UX.
-Modern Build Tools: Babel, WebPack, Gatsby, etc.
-Everything you need to run the app lives in a single git repository. Simple npm install to run the app.
-Focus on automated builds
-There is less emphasis on persistence, so changes generally need to be deployed.
-Atomic deploys (deploy everything at once instead of file by file).
-Instant cache invalidation.
-Use a CDN that can handle instant cache purges.
-Static doesn’t mean “no tests”.

Downsides:
-Scales great for users…but how do large projects scale for devs?
-Steep learning curve for non-devs.
-Heavily dynamic pages.

### **Tools**


### _AWS Amplify_
[Amplify](https://aws.amazon.com/amplify) = lets you create sophisticated serverless backends fast. The CLI includes support for authentication, analytics, functions, REST/GraphQL APIs, and (much more)[https://github.com/aws-amplify/amplify-cli]. It uses AWS CloudFormation and enables you to add, modify, and share configurations.





Let's go deeper!

SPEAKER NOTES:
GatsbyJS = A SSG powered by ReactJS

What is a SSG?
A static site generator (SSG) is a software executed locally or as a service that produces (and sometimes deploys) a static website using some data sources for model and configuration, and templates containing the business logic. The SSG market is booming. Most of them generate a website from a set of files, often written with a lightweight syntax. The responsibility for the conversion to HTML is assigned to both a templating engine and a converter, responsible for transforming the markup into HTML. They are mainly a playground for front-end developers who know how they tick.

Headless CMS
A headless CMS liberates the development team from the burden of maintaining a database, instead they can focus on the platform’s technical evolution and the assets pipeline while the contribution team can sharpen its content.

Editors and content writers can work on files which are easy to store and modify. Their only common language with developers becomes the metadata passed in each file. Editors can use the editing tool or service of their choosing, even one that ensures collaboration. Editors also can benefit from source code versioning whenever they want to consult the history of their files, merge several versions or branch to write content they don’t want to publish right away.

In essence this means, that we are no longer in a system where the main metric of scalability is the number of simultaneous visitors, but in a system that can adapt to the frequency of generation and deployment requested by editors and content writers.

Git based CMS

Most organizations with little or no in-house skills on web design and web development decide to put their digital content on a monolithic Content Management System. The kind of do-it-all in one software approach. Typical examples of those monolithic CMS systems popular with businesses are Wordpress, Drupal and Joomla. Beyond the do-it-all in one system approach, these systems have many flaws, are mostly too complex for the needs of the businesses and are hacked quite a bit. And if they are hacked, you could potentially loose your entire window to the world. Not a happy perspective.

In an ideal world, each company should have a custom made website with dynamically generated content backed by a CMS. It would be light-weight, deployed once per update, and updates by a tool that just does the updates, not everything. It would be rendered statically through a Content Delivery Network (CDN) just as your video streaming from Netflix or Hulu.

Having a Jam Stack website is fun and all, but how would a non-technical person edit content there? As always, there are multiple solutions available.

A better approach would be to choose one of the many available CMS systems, that are suited to go with the Jam Stack.

How does GIT work with this?
GIT > Graphical User Interface for GIT. 
You can write posts through an admin panel, and under the hood, after saving, the CMS will commit your post to the code repository, and trigger a re-deploy of your website. A Git based CMS is simpler to set-up, update and maintain and is the preferred solution for companies that have no or little in-house content management resources.

An outdated website can dramatically decrease conversions. Retro, cluttered designs distract visitors from the conversion point; lack of modern upgrades can make a client lose faith in your business. You may not need all latest trends mentioned. But what you must have is a super fast, secured, reliable and scalable website that is designed for Mobile Browsers First and that can work offline in poorly covered areas . The choice between hiring a web agencies or an individual developer comes down to budget $$$$. Again in an ideal world you would hire a web agencies for all design and marketing aspects and a talented individual developer that is up to date with the latest web development techniques. Beyond the cost will be the time you as a busy entrepreneur will have to spent on gluing the project together to a workable day-to-day solution.

Graphical User Interface for GIT. You can write posts through an admin panel, and under the hood, after saving, the CMS will commit your post to the code repository, and trigger a re-deploy of your website. A Git based CMS is simpler to set-up, update and maintain and is the preferred solution for companies that have no or little in-house content management resources.

An outdated website can dramatically decrease conversions. Retro, cluttered designs distract visitors from the conversion point; lack of modern upgrades can make a client lose faith in your business. You may not need all latest trends mentioned. But what you must have is a super fast, secured, reliable and scalable website that is designed for Mobile Browsers First and that can work offline in poorly covered areas . The choice between hiring a web agencies or an individual developer comes down to budget $$$$. Again in an ideal world you would hire a web agencies for all design and marketing aspects and a talented individual developer that is up to date with the latest web development techniques. Beyond the cost will be the time you as a busy entrepreneur will have to spent on gluing the project together to a workable day-to-day solution.


Resources We Like
> JAMstack (jamstack.org)
> JAMstack Examples (jamstack.org)
> JAMstack Resources (jamstack.org)
> What is JAM Stack (dev.to)
> The Sweetness of JAMstack: JavaScript, APIs, and Markup (thenewstack.io)
> These Shocking WordPress Stats Will Actually Make Your Head Spin. (whoishostingthis.com)
> 14 Surprising Statistics About WordPress Usage (managewp.com)


What can you build with JAMstack?