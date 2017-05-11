**Note:**
- We do not directly use this wiki as the onboarding tasks for new team members.
- This wiki is the template for us to copy & paste and adjust to create onboarding issues.
- Each section (e.g., "1. Getting started with GitHub") will be an issue to be assigned to the new team member.

# 1. Getting Started with GitHub
The interactive design team (ArcGIS Online and Location Analytics) use this private repository ([ArcGIS/interactive-design](https://github.com/ArcGIS/interactive-design)) for project management and documentation. It's important for you to understand essential workflows with GitHub, including commits, issues, wiki, and project.

Instruction: Check off the items below when you completed them. When you have completed all to-do items, close this issue.

## Learn about GitHub

- [ ] Video Tutorials: [Get Up and Running](https://www.youtube.com/playlist?list=PLg7s6cbtAD15G8lNyoaYDuKZSKyJrgwB-)
- [ ] [GitHub Guides](https://guides.github.com/)
- [ ] [Managing your work with issues](https://help.github.com/articles/managing-your-work-with-issues/)
- [ ] [GitHub Wiki help](https://help.github.com/categories/wiki/)

Note: [Employee Development and Training](https://compass.esri.com/org/HRDiv/Employee-Development-and-Training/Pages/Training-and-Development.aspx) provides [Technical Development Courses](https://compass.esri.com/org/HRDiv/Employee-Development-and-Training/Pages/Technical-Courses.aspx) which cover Git and GitHub (PDF: [2017 Technical Development Course Catalog](https://compass.esri.com/org/HRDiv/Employee-Development-and-Training/Ongoing%20Course%20Catalogs/Technical%20Ongoing%20Course%20Offerings_2017.pdf)).  

## Set up your account in [interactive-design](https://github.com/ArcGIS/interactive-design)
- [ ] Create a project in the [interactive-design](https://github.com/ArcGIS/interactive-design) repository for your tasks. Reference [Alan's Projects](https://github.com/ArcGIS/interactive-design/projects) for how you want to set up the structure of your project.
- [ ] Add the issues that have been assigned to you to your project.
- [ ] Review wikis relevant to the projects that you will be working on.

## Get familiar with Devtopia
Our team uses an enterprise GitHub account which is called Devtopia. We use this for versioning source code, tracking feature additions, discussing solutions, and bug reporting. ArcGIS Online uses the Git organization “WebGIS”. Under this org, there are a number of different repositories used for the various parts of ArcGIS Online. For example, the main web app uses “arcgis-portal-app”, the backend services project uses “arcgis-portal-services” and the web templates use “arcgis-portal-app-templates”.

Documentation on using Devtopia and how issues move through Devtopia is documented in [Issues Life Cycle](https://devtopia.esri.com/WebGIS/arcgis-portal-app/wiki/Issues-Life-Cycle).

- [ ] Verify that you have access to [Devtopia](https://devtopia.esri.com/)
- [ ] Read the [Issues Life Cycle](https://devtopia.esri.com/WebGIS/arcgis-portal-app/wiki/Issues-Life-Cycle) document.
- [ ] Star and understand the repos that you will be working with
  - [arcgis-portal-app](https://devtopia.esri.com/WebGIS/arcgis-portal-app)
  - [arcgis-js-api](https://devtopia.esri.com/WebGIS/arcgis-js-api)
- [ ] Review recent design, usability, and accessibility issues in the repos you have started.


# 2. Understand the Development Environment
## ArcGIS Online
ArcGIS Online has three development environments and one production environment. Each environment is configured a bit differently and has a specific purpose. Each also has its own database. This means that if you create content in one environment, it will not automatically get transferred to another. You must re-create content items in each environment.

- dev.arcgis.com – This is the initial home of the development version of ArcGIS Online. The nightly build is placed on dev and then copied over to devext. This environment does not have the ArcGIS services publishing software (Azure) and it isn’t used much by team members. However, it does serve a purpose in other regards, like for Esri owned items included with ArcGIS Online.


- **https://devext.arcgis.com** - This is our main development environment. During the software development cycle, you will do most of your testing on devext (or on your local machine).


- **https://qaext.arcgis.com** – This is our QA environment. It is used for (you guessed it) QA-ing ArcGIS Online builds. This environment most closely mimics the production environment. We mostly use qaext in the last few weeks leading up to a release. Builds are regular and frequent and contain fixes for reported bugs.

**NOTE**: Both qaext and devext require a special username and password to get passed the “shield page” for use. You only need to enter it once. However if you delete your browser cookies, then you will be required to re-enter it. Do NOT distributor this username and password to anyone!

Username: sharing  
Password: ago.test


- **www.arcgis.com** – This is our production environment used by the public. We only update production on the scheduled release night or with an approved patch.

The team has a number of ArcGIS Online Organizations on each environment available for use. Either Michelle or Chris will send you an invite to join. Public accounts for your testing can be created in each environment from the Create Accounts page, for example to create a public account on devext, go to https://devext.arcgis.com/home/createaccount.html.


To-do items:
- [ ] Work with your team leader to set up your accounts in [Devext](https://devext.arcgis.com/home/index.html) and [QA](https://qaext.arcgis.com/home/index.html).
- [ ] Verify that you can log in to those accounts.
- [ ] Create a public account in each environment.

## Other Esri Software
Setups of Esri products (released and daily builds) are available from the file server ‘metro’, located at `\\metro`. The setups you will be installing very frequently are:

- Portal forArcGIS: `\\metro\Portal_for_ArcGIS10.3`
- ArcGISServer: `\\metro\ArcGIS_Server10.3`
- IIS WebAdaptor: `\\metro\ArcGIS_WebAdaptorIIS10.3`
- ArcGIS Desktop: `\\metro\ArcGIS10.3`
- ArcGISPro: `\\metro\ArcGISPro`
- ArcGIS DataStore: `\\metro\ArcGIS_DataStore10.3`

The setups from the above locations have gone through some degree of sanity testing by the Release team to insure that the most basic features minimally work.

Before the Release Team performs sanity testing, the software is staged on ‘archive’, located at `\\archive\10.3NonDevSetups`. Often, you will install software from archive in order to move forward with your work, knowing that it has not been sanity tested.



# 3. Set Up Box
- [ ] Verify that you have access to Box and the following folders:
  - [ ] ArcGIS_Online
  - [ ] Creative Lab - Interactive team


# 4. New Employee Orientation Session
You should be receiving an invitation from HR to a New Employee Orientation Session. Accept the invitation and attend the orientation session. Close this issue after you have completed the orientation session.

Relevant links:
- [Onboarding information]( https://compass.esri.com/org/HRDiv/Employee-Development-and-Training/Pages/New-Employee-Onboarding.aspx) from Esri HR Employee Development & Training team
- [Esri Core Competencies]( https://compass.esri.com/org/HRDiv/Employee-Development-and-Training/Pages/Esri-Core-Competencies.aspx)


# 5. Meet & Greets
Below is a list of individual team members to meet with and have them introduce to you topics about what the team is currently working on. Reach out to each person and schedule a 30-minute meeting. Be prepared to talk about yourself and what you plan to bring to the team. Be prepared to ask questions.

## ArcGIS Online UX/UI
- [ ] Heath Meyette
- [ ] Alan Sangma
- [ ] Tao Zhang

## Location Analytics UX/UI
- [ ] Whitney Kotlewski
- [ ] Mitch Cox
- [ ] Meaghan Long

## Usability Research
- [ ] Neal Dinoff (Discuss usability research process and recent usability studies)

## Icon
- [ ] Steve Frizzell (Discuss icon request process)

## ArcGIS Online Development Team
- Product Engineers
  - [ ] Chris Whitmore
- Product Designers
  - [ ] Mike Minami
- Management
  - [ ] Paul Ross: Product Owner & Kelly Gerrow: Paul's Assistant
  - [ ] Sentha Sivabalan: Program Manager


# 6. Review Creative Lab Interactive On-Boarding Guide
Instruction: Check off the item when you have reviewed the page.

- [ ] [Overview](http://clidev.esri.com/onboard/)
- [ ] [Team Objectives](http://clidev.esri.com/onboard/objectives/)
- [ ] [Introduction to Esri & ArcGIS](http://clidev.esri.com/onboard/introduction/) (**Update Needed**)
- [ ] [Introduction to Our Team](http://clidev.esri.com/onboard/ourteam/) (**Update Needed**)
- [ ] [Getting Started](http://clidev.esri.com/onboard/gettingstarted/) (**Update Needed**)
- [ ] [Professional Development & Training](http://clidev.esri.com/onboard/training/) (**Update Needed**)
- [ ] [If/Then](http://clidev.esri.com/onboard/if-then/)
- [ ] [Aesthetics & Branding](http://clidev.esri.com/onboard/branding/)

Note: Content in this Interactive On-Boarding Guide may be outdated or not applicable to your team. Discuss with your team lead if you have any questions.

# 7. Understand Out of Office Calendar Process
Instruction: Save this information for future reference and follow the process if you need to be out of office.

The Software UX/UI team have created an Outlook calendar to know when people are on Vacation, off-site training/conferences/workshops, maternity / paternity leave… anything that is scheduled out of the office.

The process is simple:
1. email your Lead a OoO request (same as before)
  - Your Lead will send a response and include Zola
2. Add a calendar item to your Outlook calendar. When creating an invite be sure to…
  - Add UXUI Software Calendar to the invite (the same as adding a conference room to a meeting)
  - In the Invite include:
		- Subject = Name, Type (i.e. Shari L – vacation)
		- Location = Type of OoO (i.e. Vacation, Conference, paternity leave)
		- Show As = Out of Office (instead of Busy)
		- Start and End Date and time
3. Zola Accepts the invite and it will show up on the UXUI Software Calendar.
 
That’s it.
 
To view the calendar, follow the steps below.  
In the Calendar View
1. Click on Open Shared Calendar (on the Calendar ribbon)
2. Search for: UXUI Software Calendar
3. Click Open
 
UXUI Software Calendar will show up at the end of the Calendar section of Outlook. To see the calendar, you’ll need to “check” it on.

**Do’s and Don’ts**  
Do Include UXUI Software Calendar when you are out of the office for:
- Vacation (one or more days)
- Training (offsite or multi-day on campus)
- Illness (single or Multi-day)
- Maternity/paternity leave
- Multi-day Leave (i.e. FMLA or short term disability)  

Don’t Include UXUI Software Calendar when you are:
- Officing in a different building on campus (use Where in the world is..)
- Late in or early out, running errands



# 8. Read the ArcGIS Book
Source: [Introduction to Esri & ArcGIS](http://clidev.esri.com/onboard/introduction/)

The ArcGIS Book: 10 Big Ideas about Applying Geography to Your World
  - [PDF file on Box](http://downloads.esri.com/LearnArcGIS/pdf/The-ArcGIS-Book.pdf).
  - Web-based interactive version of the book: [www.TheArcGISBook.com](www.TheArcGISBook.com).

The goals of this book are to open our users' eyes (and also our own eyes) to the possibilities of Web GIS, and then to spur everyone into action by putting ArcGIS to use across their organizations.

At Esri, we recognize that the web, cloud computing, smart phones, and tablets have transformed forever how GIS is applied. In response, ArcGIS has undergone significant change in the past few years. We wanted to publish a book that not only describes how these trends have transformed GIS, but one that also teaches how to use the system. Collectively, these trends are changing the game. This book illustrates what this means in a practical sense using live examples and hands-on lessons.

The ArcGIS Book is organized as a series of big ideas that utilize key emerging concepts and capabilities of Web GIS, ideas that promise to reshape our view of where we are headed as a community, including:

- An overview of Web GIS
- The online mapping revolution and its role in GIS
- Storytelling with maps
- The rapidly evolving world of spatial data and its importance for GIS practitioners
- How 3D GIS provides a new perspective
- Solving problems with spatial analysis
- How apps help you deliver GIS throughout your organizations and beyond
- The social implications of Web GIS

This book has been designed with several audiences in mind. The first is the professional mapping community - the people who create or work with geospatial data as a dedicated activity - in particular those GIS professionals who are just beginning to leverage online mapping. The exercises and examples in this book provide a way for all users including you to experience many of these new GIS capabilities first-hand, so that everyone can gain a deeper appreciation for applying ArcGIS in a comprehensive manner.

The second audience is the broader world of web technologists, information workers, web designers, and Internet-savvy professionals in every related field. ArcGIS technology has become so ubiquitous and easy to use that a third audience is any individual with an interest in maps and an idea for how to apply it. The only prerequisite is a desire to better understand online mapping and a roll-up-your-sleeves attitude.

Why is the interactive edition of this book so important?  
In GIS there is no better way to learn than by doing. We are providing a companion website (scheduled to go live the weekend of the UC) and an interactive PDF version of this book, in which all of the content comes to life. The electronic edition is in a sense even more important than the print version of the book because it is hands-on and applied. Each chapter also includes useful hyperlinks throughout along with Quickstart guides and Learn ArcGIS Lessons that enable everyone to immediately put these big GIS ideas to work and to begin to transform their organization’s use of GIS. Click on most of the graphics and something interesting will open – most often live ArcGIS content.

Why is this book important to you and your work at Esri?  
First and foremost, you all have built and continue to evolve an awesomely great system – unparalleled really. Work that we can all definitely be proud of. But so many of us are only focused on specific aspects of the system and rarely see the system in use. This book can help all of us see the larger whole and to appreciate how significant our work actually is. And we believe it is worth understanding ArcGIS in this broader context.



# 9. Draft Your Yearly Objectives
 - [ ] Review [Team Objectives](http://clidev.esri.com/onboard/objectives/)
 - [ ] Learn about [Employee User Guide](https://compass.esri.com/org/HRDiv/Employee-Development-and-Training/EDT%20Performance%20%20Development/SuccessFactors%20Employee%20User%20Guide.pdf?Web=1) of SuccessFactors
 - [ ] Enter the goals you have developed for this year to SuccessFactors


# 10. Develop Your Training Plan
Discuss and develop your training plan with your team lead.

## Professional Development
- [ ] Project Management Essentials
- [ ] Scrum Team Member
- [ ] EQ - Mastering Emotional Intelligence
- [ ] 5 Choices to Extraordinary Productivity

## Technical Development
- [ ] ArcGIS 1: Introduction to GIS
- [ ] JavaScript Essentials
- [ ] Introduction to Web Development Using ArcGIS API for JavaScript
- [ ] Esri Training: [Courses for ArcGIS Online](https://www.esri.com/training/arcgis-online-training/)
- [ ] Lynda.com Tutorials (list specific tutorials below)

## GIS Training
Find training relating to GIS in order to become an expert in one specific portion of GIS that can benefit your work within your product team. On top of doing this look into doing the following:
- [ ] MOOC: http://www.esri.com/mooc
- [ ] Build a Monthly Thematic Map

## GIS Expertise
Based on discussions with Jeremy he would like to see our team members become experts within the following topics (displayed in order of importance):

- Configurable Apps (Ways to Share Information)
- Mapping Data Exploration/Smart Mapping (Filtering, Adding Data, Map Making)
- Analysis (Traditional GIS)
- Data Collection

## Accessibility
- [ ] Accessibility Presentations
  - [ ] [Getting Started with Web Accessibility](https://esri.box.com/s/3zpjcbhc0s8xd9aou0aw5rrq75lk6dg7)
  - [ ] [Accessibility for Developers](https://esri.box.com/s/fash9shb0jbuirhjxx7sfo4i44kq6v7x)
- [ ] egghead.io: [Start Building Accessible Web Applications Today](https://egghead.io/courses/start-building-accessible-web-applications-today)
- [ ] Udacity: [Web Accessibility by Google](https://www.udacity.com/course/web-accessibility--ud891)
- [ ] [Google Developers: Web Fundamentals](https://developers.google.com/web/fundamentals/)


## Conference
After your first year with Esri, identify a conference that you would like to attend for professional development. Discuss the conference with your team lead and be prepared to give a presentation to the Software UX/UI team about your learnings from the conference.

# 11. Review with Alan Sangma
## Websites
- ArcGIS API for Javascript  
https://developers.arcgis.com/javascript/
- Calcite Web  
http://esri.github.io/calcite-web/
- Patterns site  
http://patterns.esri.com/

## Software release
The team is currently working on the 5.2 release. The release date for this product is currently planned for June, 2017. The official release plan and schedule is available in [Release Plans - 5.2 - June 2017](http://mediawikidev.esri.com/index.php/ArcGIS.com/ReleasePlans_52)

A planned release date actually means that we will be finishing up development work about 3 weeks in advance of this date.

The [team wiki](http://mediawikidev.esri.com/index.php/ArcGIS.com/home) is a valuable resource with useful information on the different Online project areas, testing info, user scenarios, web map specs, etc.

- [ ] Discuss general process of releasing software (requirements, planning, implementation, testing, certification and release).
- [ ] Discuss how the ArcGIS platform pieces release on various cycles
- [ ] Discuss the ArcGIS Online schedule for the next release and how your work contributes to it.


# 12. GeoNet and Esri Early Adopters Community
- [ ] Join GeoNet through Okta
- [ ] Review Esri Early Adopters Community with Tao Zhang or Kelly Gerrow.


# 13. Design Tools and Workflows
- Verify that you have access to the list of design tools below. If not, talk to your team lead about getting access.
  - [ ] Sketch
  - [ ] Adobe Creative Cloud
  - [ ] InVision
  - [ ] Abstract

- Discuss best practices of using the design tools with your team lead.
- Discuss typical design workflows with your team lead.


# 14. Review Product Team Organization
Schedule a meeting with Heath and/or Steven to review the product team organization.

# 15. Review ETC & Charge Code
Set up a meeting with your team lead or Steven to review time keeping in [ETC](http://www.selfservice/etc/cfdocs/login.cfm).

Frequently used charge codes:
- ArcGIS Online - C96032I1000
- Creative Lab: 4855
- Department Meetings: SP0020 (Team meetings, 1-on-1 meetings w/Lead)
- Training & Professional Development: SP0021

When in doubt which charge code to use, just ask your team lead.
