<h2>Overview</h2>
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/c-overview.png" alt="competitor overview" />
<p>The lighthouse audit revealed that the <i>competitor web app</i> has a relatively low score in most of the specs. The lowest score falls in the performance.</p>

<h2>Performance</h2>
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/c-performance.png" alt="competitor performance" /><br />
<p>The performance score revealed a particularly long time to interact.<br />
This result is a very concerning as the entire app is based on user interaction. The web app loads advertisements in iframes which is not the best method as it creates extra calls to the server that can slow page loading times. Other of the issues are images that currently used in .png format, this also slows down the speed. However, this can be solved by using a compressed images such as JPEG 2000, JPEG XR, and WebP. Other improvement that can be done is improve your page load speed by inlining links and scripts that are necessary to be render first. </p>

<h2> Accessibility</h2>
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/c-accessibility.png" alt="competitor accessibility" /><br />
<p>The accessibility for this webpage results in a poor score. 
Some of the main issues are Low contrast test which make users having difficulty to read the text. There are also conflict between duplicate IDs which can lead to functionality issues, missing attributes on elements,  labels and titles for iframe tags.</p>

<h2>Best Practices</h2>
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/c-bestpractices.png" alt="competitor best practices" /><br />
<p>The website did not use any HTTPS and is very vulnerable to attacks by hacker and data will be easily stolen.
Using document.write() is not recommended as it could delay the contents or causes the pages fail to load resulting a poor experience for users.
JavaScript libraries with known vulnerabilities are used.
Overall, a better security action is needed to secure this website.</p>

<h2>SEO</h2>
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/c-seo.png" alt="competitor SEO" /><br />
<p>Meta tag should be added in order to improve SEO. without this, it would drastically decrease SEO. Aside from this, adding the viewport will also help.</p>

<h2>Progressive Web App</h2>
<img src="https://cathrinecath.github.io/Enhance-an-existing-project/todo-list-app/images/c-pwa.png" alt="competitor PWA" /><br />
<p>In order to pass the Progressive Web App audit , the points below has to bring up to attention and taken into action :
Use HTTPS, service worker for offline app, use theme-color meta tag and viewport.</p>