This page talks about the tools that were implemented to construct OfftheGlass.me

## HTML
HTML was practical to construct the skeleton for each website. As a programming language that is used to make tables, headers, headings, etc, HTML is primarily used as the front-end of the website. Using HTML allows the programmer to embed content into each page such as videos and pictures. HTML was used in collaboration with Flask, Jinja2, CSS, and Javascript.

## CSS
CSS was adopted to manipulate the HTML into a nicely looking format. It adds color and style to the website by referring to a .css file that held modifications. Each HTML page refers to this file at the top of the file. Thus, it presents each web page that refers to it with modifications such that all attributes are styled uniformly. Furthermore, each HTML page has an option of creating it's own CSS that are not listed on the .css file that it refers to before. In this way, each page could look different from each other. This was avoided in this project because we wanted to follow a uniform look. HTML is another program language that was used to develop the front end of the website because it directly modifies what the user sees and interacts with. The CSS was used to format the navigation bar, tables, borders, text and media alignment, colors, and hovering capabilities of each webpage. 

## [Namecheap](https://www.namecheap.com) 
Namecheap is a website that was used to find a domain name for this website. We used the service to obtain the name of this website, “offtheglass.me”. More information about this component can be found in the [Hosting](https://github.com/azaamjamil/cs329e-idb/wiki/Hosting) section such as how it was used to host our services and how it was connected to our GitHub repository. The website offers free domain names that end in ".me" instead of the ".com" or ".org" websites that are commonly seen. For a price, websites can be purchased from NameCheap for at least 88 cents per year and increase after. Each free website last for only a year, and will have to be purchased to continue using the selected domain name. This is part of back-end development. 

## [GitHub](https://www.github.com) and [Git](https://git-scm.com)
We used GitHub for collaborations for programming projects and to display the HTML files. GitHub was effective when our group worked away from each other or when we wanted to work on multiple things at once by designating tasks/pages for each person. GitHub allows simultaneous uploads and keeps the uploads organized. Another feature of GitHub that was utilized was the task of hosting the website onto GitHub Pages. More information on how GitHub was used to connect to Namecheap can be found in the [Hosting](https://github.com/azaamjamil/cs329e-idb/wiki/Hosting) section. GitHub usage was used to create/close issues.     

In association with GitHub, Git was used in collaboration with GitHub to upload files and supervise revisions. Branches are used to control features and are closed once the features are incorporated with the master branch (or the branch that maintains final copies). It is mainly used in Command Line (Windows) and Terminal (Mac). Anything that can be done through Git could also be done using GitHub, however using Git provides cleaner and faster responses. It also feels really cool to do everything through Command Line/Terminal. Git was also used to push, add, pull, merge files to/from the repo.
     
One case where GitHub was used over Git. If there was an issue merging branches through Git, merging through GitHub could be accomplished. Although the process takes more time to figure out. Both GitHub and Git are part of back-end development

## [Bootstrap](http://getbootstrap.com) 
Bootstrap is a popular framework for HMTL, CSS, and Javascript. We utilized the CSS for our bootstrap by integrating the file with the rest of the website. Some parts of the CSS did not look as appealing and caused problems such as alignment errors and awkward color combinations. To solve this problem, the file was edited to meet our standards. This file was referenced as the .css file (named bootstrap.css) from each of the HTML pages. The bootstrap uses a lot of CSS to edit the many features that HTML can implement, which made it difficult to traverse the file and correct the sections that were not displaying correctly. In most cases, a new CSS class was implemented in the .css file and referenced in our HTML files. The specific bootstrap theme that was used in our website was named "Yeti". As this gives access to the CSS, bootstrap is considered to be part of the front-end development

## [Slack](https://www.slack.com) 
Slack is advantageous for messaging other members of Off the Glass and can also be used to integrate GitHub. Whenever someone pushes, commits, or alters the GitHub repository (including all branches), Slack will send a message to the group chat notifying us about the changes. Conversations about project specs were discussed using this messaging service as well as conversations about debugging problems and possible solutions for how the user's visual experience for each webpage should be handled. Problems that would need to be solved later were created in GitHub as "Issues" and Slack notified the Team about the issue(s). Whenever a specific issue was debugged or implemented into the code by one of our members, he/she would close the issue. Slack notifies the team members that the issue was closed and the team member would not have to type out that the issue was fixed. This also helped in scrolling through the messages, because the issues were organized in GitHub, issues could be searched through. Further information (if needed) about how the issue was closed, could also be added when each issue was closed. Slack is not used as a development tool, but more as a project tool. Therefore, Slack is neither front-end nor back-end.

## JavaScript 
Javascript is a high level scripting language. We implemented this programming language to show a slideshow in our splash page. The slideshow automatically reels through different photos. JavaScript was used to sort the tables with the help of jQuery. jQuery is a JavaScript library that was also used to create paginations and searching for each table page. Javascript is part of the front-end development.

## Flask
Flask is a framework for python that was used to display our website as well as fix navigation issues. The file "app.py" is where the flask program is located. When the program is run, Flask is able to deploy the webpages offline. Look at [Hosting](https://github.com/azaamjamil/cs329e-idb/wiki/Hosting) for more information to how Flask was implemented to deploy the website online. Flask works with Werkzeug and Jinja2 (the next topic in this section) to run templates and work with HTML programs. Before Flask was implemented, links to other HTML files were hardcoded and the destination of each HTML page was coded to where the file was located in the project (as seen in Example1).     
      
     Example1: /folder1/fileName.html     
     
This proved troublesome when one of the HTML pages was located in another folder and it needed to navigate to a page located in another folder (as seen in Example2)     
      
     Example2: /../folder2/fileName.html   
   
However, Flask now allows the files to be referenced through app.py by calling the following line of code:
    
     {{url_for("fileName")}}    
    
This removes the need to know where each page is located related to the location of the present page. The HTML page only needs to href to the code mentioned above to navigate to the new webpage. Flask is considered to be part of the back-end development because it was primarily used for hosting.

## Jinja2
Jinja2 is a template engine created for python programming. It is the bridge between HTML navigation and Flask. As referenced in Flask, Jinja2's syntax is used here   
   
     {{url_for("fileName")}}     
     
to reference HTML pages. Furthermore, another use for Jinja2 is an added security feature. It prevents cross-site scripting (XSS) attacks. XSS attacks are when hackers inject code to change the behavior of a webpage. The main use of Jinja2 was to be used in collaboration with Flask, and we deemed the task of protecting our site as unnecessary and an unproductive use of time. Jinja2 is also considered to be part of the back-end development because it is used with Flask to host our website.

## [DigitalOcean](https://www.digitalocean.com)
DigitalOcean is used to broadcast our website online and can be considered a step up from solely using NameCheap. More information for how DigitalOcean was used to our website can be found in the [Hosting](https://github.com/azaamjamil/cs329e-idb/wiki/Hosting) section of the Wiki. DigitalOcean is a cloud service that allows the website to be accessed on multiple computers at the same time. The company accomplishes this by hybridizing two concepts: web hosting and virtual servers. DigitalOcean is a part of the back-end development.

## [PlanningPoker](https://play.planningpoker.com)
PlanningPoker was used as a back-end development and it was used to create user stories and estimate how long each would take to complete. Then you can edit the time with the actual value of how long each actually took. This tool is also part of back-end development.

## [Speaker Deck](https://speakerdeck.com)
Speaker Deck is an online presentation tool. It was used to present the website in a powerpoint format that included the features of our website, critiques of our website, and critiques of another person's website. This is a presentation tool and not a development tool, so it is neither front-end nor back-end.     
   
This is the link to our presentation on Speaker Deck: [](https://speakerdeck.com/vb5947/offtheglasspresentation)